# **Double Fault Handler with IST Support** (2025/10/24 05:40(UTC+8))

## **Critical Error Handling Mechanism**

Boruix OS now implements proper double fault handling using x86_64 Interrupt Stack Table (IST), providing a safety net when the first level of error interception fails.

**Key Features**
- Independent stack (IST1) for safe double fault handling
- Custom GDT with TSS descriptor for IST configuration
- Comprehensive register dump (GPRs + extended R8-R15)
- Professional kernel panic screen with diagnostic information

**Technical Implementation**
- TSS structure with 4KB dedicated double fault stack
- IDT entry 8 configured with IST index 1
- Object file naming convention fixed: `{folder}-{file}-{lang}.o`

**Status**: Operational. Triple fault converted to catchable double fault.

---

# **Lazy Buddy Allocator Implementation Complete** (2025/10/24 02:05(UTC+8))

## **Major Memory Management Upgrade**

Boruix OS has successfully implemented a **Lazy Buddy Allocator** for physical memory management, replacing the previous bitmap-based allocator. The system now supports nearly **1GB of usable memory** (992MB) with industrial-grade memory management capabilities.

**Key Achievements**
- Lazy initialization: 0 physical memory writes during startup
- Support for 1008MB memory region (16MB-1024MB)
- O(log n) allocation performance with automatic buddy merging
- Successfully allocated and freed test pages at 0x3F0000-0x3F1000

**Technical Highlights**
- Combined buddy system algorithms with lazy loading strategy
- Metadata-based management avoids direct physical memory access
- Gradual evolution from simple allocation to full buddy system
- All old modules (physical.rs, physical_simple.rs, paging.rs, heap.rs, allocator.rs) cleaned up and backed up

**Status**: Operational and stable. Phase 2B memory management complete.

---

# **Migration to Limine Bootloader and Framebuffer Graphics** (2025/10/20 01:45(UTC+8))

## **Major System Update**

Boruix OS has successfully migrated from GRUB to **Limine bootloader** and replaced VGA text mode with **framebuffer graphics rendering**. The system now supports modern graphical output with 8x8 ASCII font rendering.

**Current Status**
- Limine bootloader integration complete
- Framebuffer display system operational
- System information display (resolution, time) working
- Interrupt system initialized (IDT + PIC)
- Loading animation restored

**Known Issues**
- Timer interrupt (IRQ0) causes system crash when enabled
- Keyboard interrupt (IRQ1) causes system crash when enabled
- Shell functionality temporarily disabled pending interrupt fixes

**Technical Details**
The migration involved creating a framebuffer adapter layer that maintains compatibility with existing VGA-based display functions while rendering to modern graphics framebuffer. All display calls now transparently use framebuffer rendering instead of VGA text mode.

---

# **Discontinuation of i386 Architecture Support Notice** (2025/10/19 08:16(UTC+8))

## **Important Change**

Boruix OS **has officially ended support for the i386 (32-bit) architecture** and will now focus development exclusively on the **x86_64 (64-bit) architecture**.

**Updated Build Command**
```bash
make
```