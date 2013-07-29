This Technical Note discusses using MPW 3.0 for creating software intended to run on 68000-based systems that do not implement the Macintosh run-time architecture. These systems include NuBus(TM) cards, peripheral devices, and proprietary 68000 systems.

[Jun 01 1989]

# Introduction

Occasionally there is a need to create routines or programs for non-Macintosh systems. Such situations can occur if you are writing a driver for a NuBus board, developing a peripheral that uses a 68xxx microprocessor, or perhaps targeting a proprietary 68xxx machine (Apple uses MPW for all of its ROM and NuBus development.)

For tasks such as this, MPW 3.0 can provide the solution. This Note discusses the problems and issues that arise when doing using MPW 3.0 for this type of development, and it gives some hints and solutions.

To aid you in your efforts, there are several tools available on AppleLink in the Developer Services bulletin board (Developer Techical Support:Macintosh:Tools:Card Dev Tools:) and on Phil & Dave's Excellent CD. These tools include utilities to generate checksum data and to prepare your program for downloading.

The following is a brief summary of problem areas you may encounter:

* A5-Relative Globals 
* Segmenting and the Jump Table 
* ToolBox and OS Routines 
* Setting up Your Run-Time Environment

# A5-Relative Globals

## The Problem

In traditional machine environments, the compiler allocates a certain range of memory in which to store global variables. This memory is established by the machine's memory architecture, and it can usually be referenced by using absolute addressing modes.

Because the Macintosh has a very dynamic run-time environment, programs cannot be written with specific memory locations in mind. Programs are not given a fixed place in memory in which to store their data that will be the same between program invocations. To solve this problem, all Macintosh programs are designed to store global variables in a 32K area pointed to by the 68000 register A5. This could be a problem if your needs require you to reference or store your variables in specific memory locations.

## The Solution

This problem can be solved if you are willing to use some macros. A set of macros to do this could look something like the following:

    #include    <sysEqu.h>    
    
    #define pShort        *(short *)
    #define pLong            *(long *)
    #define lmSFSaveDisk        pShort SFSaveDisk
    #define lmCurDirStore    pLong CurDirStore    
    
    main()
    {
        short foo;
        long bar;    
    
        foo = lmSFSaveDisk;
        lmCurDirStore = bar;    
    
    /* or */    
    
        foo = pShort SFSaveDisk;
        pLong CurDirStore = bar;


# Segmenting and the Jump Table

## The Problem

When the Macintosh was first developed, memory space was tight. For this reason, a run-time architecture was designed that allowed programs to be divided into segments that could be dynamically loaded and unloaded. Because of this, a program cannot rely on any specific memory locations into which it can be loaded, and hence it has to be freely relocatable. This means that any intra-segment calls (i.e., calls from one routine to another within the same code segment) have to use the PC-relative addressing modes of the 68000. Since these instructions use only signed 16-bit offsets, these branches are limited to a range of 32K bytes. This, in turn, leads us to the historical 32K limit on `'CODE'` resource segments. While the restriction in the linker limiting `'CODE'` resources to 32K has been lifted with MPW 3.0, it does not resolve the issues with long distance branching.

In order to be larger than 32K, a program should be divided into multiple 'CODE' resource segments. Calls from a procedure in one segment to a procedure in another segment are called inter-segment calls. These calls are performed through a jump table referenced with positive offsets from A5 (Refer to Inside Macintosh, Volume II-53, The Segment Loader, for more information on the jump table). The problems that arise from this mechanism are that ROMable code does not get loaded into memory by a Segment Loader, and supporting an A5 jump table may not be desirable.

## The Solution

Programs compiled with Pascal or C currently always use the 16-bit PC-relative address mode when generating branch instructions. There is no way to change that. However, there are several ways you can get around it:

* Implement your own A5 world Use islands for long jumps Use assembly language
* Implement an A5 world in your device that mimics the Macintosh's as closely as possible. This is probably the easiest solution. First, you will be able to program in a normal Macintosh style and not have to take into account considerations that are presented in solutions #2 and #3. It will also allow you to compile and link your program without having to specify any special options.

After this has been done, and you are ready to download your program to its destination, you can run your program through a filter that: a) determines the final locations of all of the `'CODE'` resource segments in the file, and b) creates a jump table with the addresses correctly resolved. In essence, this would be the same as a Macintosh program with all of its segments loaded in memory at the same time.

Let's take a look at an example. Assume that you have developed a program that is about 40K long, and you would like to have it loaded at location $1000. Because of its length, it is divided into two segments. You have one routine in `'CODE' = 1` that is referenced from `'CODE' = 2` and three routines in `'CODE' = 2` that are referenced from `'CODE' = 1.` All of these routines will generate jump table entries. In addition, a jump table entry is generated for the main entry point of your program, as per the Segment Loader chapter of Inside Macintosh. This gives us a total of five jump table entries in our program. The file created with MPW would look something like the following:


`'CODE' = 1`

    00000000:        main()
    ...        ...
    000038B4:        importantRoutine1()
    ...        ...

 `'CODE' = 2`

    00000000:        importantRoutine2()
    ...        ...
    00003D0F:        importantRoutine3()
    ...        ...
    00004969:        importantRoutine4()
    ...        ...

`'CODE' = 0` (the jump table)

    00000000:
    00000008:    $20 bytes of overhead
    00000010:
    00000018:
    00000020:    00 00 3F 3C 00 01 A9 F0    ; dc.w $0000 / MOVE.W #1,-(A7) / _LoadSeg
    00000028:    38 B4 3F 3C 00 01 A9 F0
    00000030:    00 00 3F 3C 00 02 A9 F0
    00000038:    3D 0F 3F 3C 00 02 A9 F0