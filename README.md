# Porting Nautilus to the Arm Cortex-M33

[Read our research paper (PDF)](Porting_Nautilus_to_32_bit_ARM.pdf) · [Explore our code changes](https://github.com/AnantPoddar1004/nautilus-cortex-m33/compare/dc735423c4f401da38fe55863afeb643bdfd68c9...9e9e0216cdc104c363a1daefd93462fe7eec6502) · [Original Nautilus documentation](UPSTREAM.md)

We investigated what it takes to bring the [Nautilus AeroKernel](https://github.com/HExSA-Lab/nautilus) to a 32-bit microcontroller. Our target was the Cortex-M33 on the MPS2-AN505 platform. We started with Kevin Hayes’s [ARM32 skeleton](https://github.com/VihaanShah26/nautilus/commit/dc735423c) and worked on the path from compiling the kernel to starting it after reset.

**Project status** — We produced a Cortex-M33 kernel image, as documented in the paper. Boot remains incomplete. We have no end-to-end demonstration of Nautilus initializing or scheduling threads on this target.

## What we changed

| Problem | Our work |
| --- | --- |
| Building without a host operating system | We configured a bare-metal GCC toolchain for Thumb-2 and adapted the [build settings](scripts/arch/arm/config.mk) and [QEMU configuration](scripts/extra/qemu.mk). |
| Moving from 64-bit to 32-bit code | We revised [kernel types](include/nautilus/naut_types.h), pointer handling and architecture-dependent code. Some interfaces still use placeholders. |
| Accessing processor features | We adapted [atomic operations](include/nautilus/atomic.h) and added [system register definitions](include/arch/arm/sys_reg.h). Runtime correctness remains to be tested. |
| Starting from reset | We drafted a [linker script](link/nautilus.ld.arm) and [startup assembly](src/arch/arm/asm/start.S) for the vector table, stack and initialization of static data. |

## Where execution stops

The linker decides where code and data belong. The processor still needs startup code to prepare memory before the kernel can use it. In this snapshot, the first instruction at `reset_handler` branches back to itself. The processor stays there, so the later stack and memory setup never runs. The kernel entry also contains a loop.

The next useful experiment is a reproducible QEMU boot trace. Check the board memory map and initial stack pointer, verify initialized and zero-filled data in a debugger, then record the first call into Nautilus initialization. That would establish a concrete runtime milestone before testing interrupts or scheduling.

## Research and credits

We carried out this research at Northwestern University under Professor Peter Dinda’s supervision.

* **Paper** — Vihaan Shah, Anant Poddar, Aanand Patel and Rachana Aluri, [*Porting the Nautilus Kernel to the ARM Cortex-M33 Architecture*](Porting_Nautilus_to_32_bit_ARM.pdf).
* **Port implementation** — Anant Poddar, Vihaan Shah and Aanand Patel. We developed the port together. This fork lists Anant as the Git author for the team’s work. For the original author records, see our [26 original commits](https://github.com/VihaanShah26/nautilus/commits/b6d7c29e034381b77cc9ea3a70be83ef8c5caebe/).
* **Underlying kernel** — Credit for Nautilus belongs to its creators, including Kyle C. Hale and Peter A. Dinda, the HExSA Lab and the wider Nautilus contributor community. We thank Kevin Hayes for the ARM32 starting point.

See the [upstream documentation and acknowledgments](UPSTREAM.md) and [original license](LICENSE.txt). The upstream build instructions cover other platforms and predate this port.
