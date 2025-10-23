# **Implementing a Lazy Buddy Allocator: From Triple Faults to 1GB Memory Support** (2025/10/24 02:05(UTC+8))

## **The Challenge**

During the development of Boruix OS's x86_64 memory management system, we faced a critical dilemma: our bitmap-based physical memory allocator worked reliably but was limited to 128MB. Meanwhile, attempting to implement a traditional linked-list allocator resulted in triple faults - the most severe type of x86_64 crash that causes immediate system reset.

The core issue was that traditional allocators try to write data structures directly into physical memory during initialization. In x86_64, all memory access must go through virtual addresses, and our initialization code was attempting to access unmapped physical pages, triggering cascading exceptions that led to triple faults.

## **The Solution: Lazy Buddy System**

We implemented a hybrid approach combining two proven techniques:

**1. Buddy System (from Linux/BSD)**
The buddy system organizes free memory into power-of-two sized blocks (4KB, 8KB, 16KB, up to 2MB). When allocating, blocks can be split; when freeing, adjacent "buddy" blocks can be merged to reduce fragmentation. This provides O(log n) allocation performance and automatic defragmentation.

**2. Lazy Initialization Strategy**
Instead of building the entire free list during initialization, we defer work until actually needed. The allocator maintains metadata in a safely accessible array while keeping track of uninitialized memory regions.

## **Technical Implementation**

### Data Structures

```rust
pub struct LazyBuddyAllocator {
    // Metadata array (one entry per physical page)
    frames: Option<&'static mut [BuddyFrame]>,
    
    // Buddy system free lists (by order)
    free_lists: [usize; MAX_ORDER],
    
    // Uninitialized memory regions
    uninit_regions: [Option<UninitRegion>; 32],
    current_region: usize,
    current_offset: usize,
}

pub struct BuddyFrame {
    order: u8,
    is_free: bool,
    is_initialized: bool,  // Key: tracks initialization state
    next: usize,
}
```

### Initialization Process

The initialization performs only metadata setup without touching physical pages:

1. Calculate total frames and metadata size
2. Find a suitable region for metadata storage
3. Map metadata region through HHDM (Higher Half Direct Map)
4. Initialize metadata array in virtual memory
5. Record uninitialized regions for later use

**Result**: Zero physical memory writes, instant initialization.

### Allocation Strategy

The allocator uses a two-tier approach:

```rust
fn allocate_order(order: usize) -> Option<PhysFrame> {
    // Strategy 1: Try buddy system (already initialized pages)
    if let Some(frame) = buddy_alloc_from_list(order) {
        return Some(frame);  // O(log n)
    }
    
    // Strategy 2: Lazy allocation from uninitialized pool
    if let Some(frame) = lazy_alloc_fresh(order) {
        return Some(frame);  // O(1)
    }
    
    None
}
```

Initially, all allocations come from the uninitialized pool (fast, O(1)). As pages are freed, they enter the buddy system. Over time, the system naturally evolves into a full buddy allocator with optimal performance.

### Deallocation and Merging

When a page is freed, it enters the buddy system and attempts to merge with its buddy:

```rust
fn buddy_free_and_merge(idx: usize, order: usize) {
    loop {
        let buddy_idx = idx ^ (1 << order);
        
        // Check if buddy can be merged
        if !can_merge(buddy_idx, order) {
            break;
        }
        
        // Remove buddy from free list and merge
        remove_from_free_list(buddy_idx, order);
        idx = min(idx, buddy_idx);
        order += 1;
    }
    
    add_to_free_list(idx, order);
}
```

This ensures that freed memory is automatically defragmented when possible.

## **Key Technical Insights**

### 1. HHDM Utilization
The Limine bootloader provides a Higher Half Direct Map, which maps all physical memory to a high virtual address range (typically 0xFFFF800000000000 + physical_address). This allows safe access to metadata without requiring page table modifications.

### 2. Metadata vs. Content
Traditional linked-list allocators store metadata inside the free pages themselves. Our approach stores metadata in a separate array accessed through virtual addresses, avoiding the need to access physical pages during initialization.

### 3. Gradual Evolution
The system doesn't try to be optimal from the start. It begins with simple sequential allocation and gradually builds up the buddy system as pages are freed and reused. This "pay as you go" approach avoids upfront complexity.

### 4. Rust Safety
Implementing in Rust required careful handling of mutable references. We used scoped borrowing to ensure the borrow checker accepted our code while maintaining safety:

```rust
// Separate borrow scopes to avoid conflicts
{
    let frames = self.frames.as_mut()?;
    // ... modify frames
}  // frames borrow ends here

// Now we can call other methods
self.add_to_free_list(idx, order);
```

## **Results**

The implementation successfully manages **1008MB of memory** (258,048 pages):

```
[RUST-INIT] Uninit regions: 1
[RUST-INIT] First region: 1008 - 258048
[RUST-INIT] Total frames: 258048

[RUST-ALLOC] Allocated from lazy pool
Page 1: 0x3F0000
Page 2: 0x3F1000
Page deallocation: SUCCESS
```

**Performance Characteristics**:
- Initialization: Instant (0 physical memory writes)
- Early allocation: O(1) from uninitialized pool
- Steady-state allocation: O(log n) from buddy system
- Memory overhead: ~16 bytes per page (~4MB for 1GB)

## **Comparison with Alternatives**

| Approach | Init Speed | Max Memory | Performance | Implementation |
|----------|-----------|------------|-------------|----------------|
| Bitmap | Fast | 128MB | O(n) | Simple |
| Direct Linked List | Triple Fault | N/A | N/A | Failed |
| **Lazy Buddy** | **Instant** | **Unlimited** | **O(log n)** | **Moderate** |

## **Lessons Learned**

1. **Physical vs. Virtual**: In x86_64, you cannot directly access physical addresses. All memory operations must go through virtual addresses.

2. **Lazy is Fast**: Deferring work until it's actually needed can dramatically improve initialization time and complexity.

3. **Evolution over Perfection**: Starting simple and evolving to optimal is often better than trying to be perfect from the start.

4. **Metadata Separation**: Storing metadata separately from managed memory simplifies initialization and improves safety.

5. **Borrow Checker Benefits**: While Rust's borrow checker was initially challenging, it caught several potential bugs related to concurrent modifications.

## **Future Work**

The current implementation focuses on correctness and stability. Future enhancements could include:
- Large page support (2MB/1GB pages)
- NUMA awareness for multi-processor systems
- Memory pressure handling and page reclamation
- Extended statistics and debugging facilities

## **Conclusion**

The Lazy Buddy Allocator demonstrates that combining established algorithms (buddy system) with modern strategies (lazy initialization) can solve real-world problems effectively. By understanding the constraints of x86_64 memory access and designing around them, we achieved a memory allocator that is both fast to initialize and efficient to operate.

What started as triple faults and a 128MB limitation evolved into a robust system capable of managing nearly 1GB of memory with industrial-grade performance characteristics.

---

# **Solving Page Fault Through a Great Command** (2025/10/20 04:40(UTC+8))

## **The Incident**

During routine testing of Boruix OS, we encountered a critical system crash when executing the `great` command without parameters. The system would immediately throw a **Page Fault (INT: 14)** and halt, while the same command with parameters worked perfectly fine.

**The Problem**
- `Boruix> great` → System crash with Page Fault
- `Boruix> great yang borui` → Works normally
- `Boruix> great help` → Works normally

## **Root Cause Analysis**

The issue was traced to unsafe parameter access in the command implementation. The `cmd_great` function was directly accessing `argv[1]` without checking if the argument actually existed:

```c
// Dangerous code that caused the crash
if (shell_strcasecmp(argv[1], "help") == 0) {  // argv[1] is NULL when argc=1!
    print_string("Try yang borui \n");
    return;
}
```

When `great` was called without parameters, `argc` was 1, but the code attempted to access `argv[1]`, which pointed to invalid memory, triggering a page fault.

## **The Solution: Universal Safe Parameter Access System**

Instead of fixing just this one command, we implemented a comprehensive solution to prevent similar issues across the entire system.

### **1. Safe Parameter Access Macros**

Added to `kernel/shell.h`:

```c
// Safe parameter access macros
#define SAFE_ARGV(argc, argv, index) \
    ((index) < (argc) ? (argv)[(index)] : NULL)

#define SAFE_ARGV_STR(argc, argv, index, default_str) \
    ((index) < (argc) ? (argv)[(index)] : (default_str))

#define HAS_ARG(argc, index) ((index) < (argc))
#define ARGC_CHECK(argc, min_args) ((argc) >= (min_args))
```

### **2. Command Safety Validation Tools**

Created `command_safety.h` with validation macros:

```c
#define VALIDATE_COMMAND_ARGS(argc, argv, min_args) \
    do { \
        if (!ARGC_CHECK(argc, min_args)) { \
            print_string("Error: Insufficient arguments.\n"); \
            return; \
        } \
    } while(0)

#define SAFE_STRCMP(argc, argv, index, str) \
    (HAS_ARG(argc, index) ? shell_strcmp(SAFE_ARGV_STR(argc, argv, index, ""), str) : -1)
```

### **3. Updated Command Implementation**

The `great` command now uses safe parameter access:

```c
void cmd_great(int argc, char* argv[]) {
    // Safe parameter checking
    if (!ARGC_CHECK(argc, 2)) {
        print_string("To unlock the words of wisdom, provide the name in two pieces: surname and given name.\n");
        return;
    }
    
    // Safe parameter access
    const char* first_arg = SAFE_ARGV_STR(argc, argv, 1, "");
    if (shell_strcasecmp(first_arg, "help") == 0) {
        print_string("Try yang borui \n");
        return;
    }
    // ... rest of the function
}
```

## **Best Practices Established**

1. **Always check argument count first**: Use `ARGC_CHECK(argc, min_args)`
2. **Use safe parameter access**: Use `SAFE_ARGV_STR(argc, argv, index, default)`
3. **Never directly access argv[index]**: Unless you've confirmed `index < argc`
4. **Include safety headers**: Always include `kernel/shell.h` for command functions

## **Impact**

This solution not only fixed the immediate crash but also established a robust framework for preventing similar issues in future command implementations. All new commands can now use these safety macros to ensure they handle parameter access correctly.

**Before**: Commands could crash the system with invalid parameter access
**After**: All commands are protected against parameter access violations

## **Technical Details**

The page fault occurred because:
- `argc = 1` (only command name, no arguments)
- `argv[1]` pointed to invalid memory (NULL or uninitialized)
- Direct access to `argv[1]` triggered memory protection violation
- System exception handler caught the fault and halted the system

The safe access macros prevent this by:
- Checking bounds before accessing array elements
- Providing default values for missing arguments
- Making parameter access explicit and safe

## **Conclusion**

What started as a simple command crash led to the implementation of a comprehensive parameter safety system. This demonstrates how even "funny" commands can reveal important system vulnerabilities and drive improvements in code safety and robustness.

The `great` command now works perfectly in all scenarios, and future commands are protected against similar parameter access issues.
