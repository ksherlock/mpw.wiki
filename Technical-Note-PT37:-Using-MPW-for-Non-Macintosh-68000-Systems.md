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

<code>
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
</code>