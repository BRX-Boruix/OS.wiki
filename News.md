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