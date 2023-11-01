Arm7 patching is similar to normal Arm9 patching, but there are important differences to keep in mind. I've collected some of the differences here; if a patch isn't working, it might be because of one of these.

1. Usually we would have this at the top of patches, which indicates to armips that we're patching arm-v5t assembly:
   ```asm
   .nds
   ```
   But arm7 uses the arm-v4t ISA, which is the same ISA used by the original gba, so that needs to be changed to the following:
   ```asm
   .gba
   .arm
   ```
   The `.arm` at the end is to switch to ARM mode, since armips will default to THUMB mode which isn't what we want here.
   Although many operations are backwards compatible so `.nds` will work sometimes, there are subtle cases where it's not obvious at first glance if the instruction is supported or not, which can make debugging hard, so it's good practice to do this.

2. The arm7.bin binary is split in 3 chunks and mapped into memory in different places, and there are two ways to deal with this.
   1. Get armips to do the mappings for you by carefully setting the header size in 3 parts to get the three mapped areas (the three addresses should be `0x02380000`, `0x037F7E18` (0x37F8000-0x1E8), and `0x027D0810` (0x27E0000-0xF7F0) respectively). Beware that afterwards, all patch addresses need to be the final mapped address and placed in the corresponding block, so a nice way to keep track of everything is to do a memory map in Ghidra. (This approach is untested but should be a nice and clean way to go about this)
      <img width="679" alt="Screenshot 2023-10-31 191517" src="https://github.com/adakite1/Asm-patches/assets/88466388/1a62a0d2-c865-43a2-946a-f45f6e9e5cbf">

   2. Patch all PC-relative branching instructions manually with care! Reference the following table for how different chunks of arm7.bin are mapped:
      ```
      0x2380000-0x23801E8 => not copied
      0x23801E8-0x238F7F0 => mapped to 0x37F8000
      0x238F7F0-0x23A7068 => mapped to 0x27E0000
      In addition, 0x23A7068 is where the table that defines these regions starts, and following the table is arm7.bin's eof.
      ```
      Take note of where you are branching from, where you want to branch to, and then use this assembler I made to create a branch instruction manually: https://adakite1.github.io/Asm-patches/tools/manual-branching.html
      This approach has the benefit that patches are largely independent of the memory map that happens in the _entry_arm7 function, since patch addresses are tied to the file, and not the dynamic memory mapping.

3. IPC

   IPC can be accomplished by following these notes by Nov: https://github.com/UsernameFodder/pmdsky-debug/issues/20<br/>
   There's also the [FifoHooks](https://github.com/adakite1/Asm-patches/tree/master/FifoHooks) patch, which patches both arm7 and arm9 for you, providing a simple callback system via channel 0x12.<br/>

   Note: if two patches ever patch the same IPC channel number, they can no longer be compatible, and the hooks used to register the event listeners for these channels also need to be unique between the two patches as well since callbacks need to be registered at runtime. This is why `FifoHooks` exists, providing a way for multiple patches to utilize one channel in an easy way.

   There are also some important things to take into consideration when using the IPC:

   1. IPC has overhead, and also blocks the arm7.

      IPC is implemented through Irq, and from what I've seen, any code inside of IPC handlers block any other arm7 code, so trying to do heavy computations inside the event listener created massive lag spikes, where the game would freeze on a clock. To avoid this, it's a good idea to utilize IPC for communication between arm7 and arm9 only, delegating much of the computation to non-Irq arm7 code; this way, other important IPC users will not be blocked for an extended period of time. IPC takes priority over normal code, and so heavy computations can be paused to handle game events by the CPU.

   2. ROM/File reads do not work inside IPC handlers.

      Since IPC handlers utilize Irq, the handlers run in the Irq processor mode. However, it appears that `FileRead` crashes the game when run from this context. It is possible to manually switch the mode via directly modifying the cpsr register, and it will work for a few seconds, but it's not ideal since this can mess up a lot of the arm9's normal operations: each processor mode has its own set of core registers and states that can get messed up through running code in them inside an Irq handler. A neat pattern to avoid this is to set flags inside the handlers only, which can then be polled somewhere in the main binary and processed there instead.