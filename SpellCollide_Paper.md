# Exact Historical Binary Reconstruction Through Compiler Instrumentation, Machine Learning and GPU-Accelerated Combinatorial Search: The SpellCollide Case Study

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Technical report, version 1, 22 December 2026, public edition. Not peer reviewed.

*Direction of the work:* the owner of the project (human). *Investigation, programs and text:* instances of the language model Claude Opus 5.6, called "lead" and "solver" here. *Earlier work on the same function:* another AI agent. Details in [PROVENANCE.md, section 2](PROVENANCE.md#2-who-did-what).

---

## Abstract

*Matching decompilation* rebuilds source code that an original compiler translates to exactly the bytes of an existing program. We describe the reconstruction of one large function, `SpellCollide_` (12,269 bytes, 3,225 instructions) from the PC game Wizards & Warriors
(2000), with the historical compiler Watcom C 10.6a and full optimization. After every statement and every register was right, 182 instructions still had a wrong stack offset. The cause was the order of 20 equal objects of 12 bytes, which the compiler decides by three runs of an unstable Shell sort over lists of 1,296 to 1,370 intermediate results.
One additional intermediate result anywhere in the function displaces 14 to 22 of the 22 large objects. Trial and error does not work under these conditions, and complete enumeration of small families of texts (5.3 x 10^13 comparisons) found nothing.

The problem was solved in one day by (1) running the unmodified compiler with logging hooks and replaying its sorts exactly, (2) a table of the effects of single source changes, measured with 11,093 real compiles, (3) a bit-parallel model that evaluates a text without compiling it, (4) population annealing on a graphics card with a score that averages over
neighbouring declaration orders, and (5) neural networks, trained only on artificial data, that estimated from the wanted order how long the list of the original text must be. In control runs, fixing the values named by the networks raised the share of successful search groups from 1 of 896 to 31 of 720. Eighteen different source texts now give the
original bytes; two of them were checked in full with the original compiler under Wine. This plurality is itself a result: equal bytes prove equal behaviour, but they do not identify the original source text. We report all unsuccessful attempts, wrong models and wrong conclusions, and archive programs, data, weights, logs and a verification script (this archive is private; the public edition contains the documents, example programs and a synthetic test function).

---

**Contents**

* [1. Introduction](#1-introduction)
* [2. Background](#2-background)
* [3. The problem, formally](#3-the-problem-formally)
* [4. The function](#4-the-function)
* [5. From the first text to the last obstacle](#5-from-the-first-text-to-the-last-obstacle)
* [6. How the compiler decides](#6-how-the-compiler-decides)
* [7. Observing the compiler](#7-observing-the-compiler)
* [8. Mathematics of the last step](#8-mathematics-of-the-last-step)
* [9. The search](#9-the-search)
* [10. What failed](#10-what-failed)
* [11. Findings from other functions](#11-findings-from-other-functions)
* [12. The solution](#12-the-solution)
* [13. The neural networks](#13-the-neural-networks)
* [14. Verification](#14-verification)
* [15. The two texts](#15-the-two-texts)
* [16. Equal bytes are not the original source](#16-equal-bytes-are-not-the-original-source)
* [17. Limits](#17-limits)
* [18. Reproducibility](#18-reproducibility)
* [19. Use for other projects](#19-use-for-other-projects)
* [20. Conclusions](#20-conclusions)
* [Credits](#credits)
* [References](#references)
* [Appendix A. Words used here](#appendix-a-words-used-here)
* [Appendix B. Timeline](#appendix-b-timeline)
* [Appendix C. Files](#appendix-c-files)

---

## 1. Introduction

A program that survives only as machine code can be rebuilt as source code at different levels. The weakest goal is code that behaves similarly. The strongest goal that can be checked without the original source is **byte equality**: the historical compiler, with the historical options, must produce exactly the bytes of the original from the new text. The check is objective and
complete. If it succeeds, the new text behaves like the original in every situation that this executable can meet, including its errors.

For small functions this is routine work in several communities. The difficulty grows in a way that is easy to underestimate. A compiler has to order thousands of intermediate results. Where its rules say "equal", some accident decides: the order in which things were created, their number, their address. The source text controls these accidents, but in an indirect and
unstable way. In a function of 12 kilobytes one cannot see from the text what they will be.

This report is about one such function. It is a complete case study: what the obstacle was, which knowledge about the compiler was needed, how it was obtained, which searches failed and why, and what finally worked. It is written so that another engineer can check the result, repeat the search and use the method for another function.

**What is claimed.**

1. Two independently formulated C texts of `SpellCollide_` (and sixteen variants) are translated by Watcom C 10.6a to the 12,269 bytes of the original [M].
2. The order of the stack objects is fully explained by three sorts whose rules are given here; an independent program reproduces every row of the compiler's lists for all 18 texts [M].
3. One of the successful searches can be repeated in 72 seconds on a graphics card of the year 2021. It gives the same 40 solutions, and three of the 120 texts made from them are byte-exact [M].

**What is not claimed.** The texts are not the original source. No statement is made that any single method is new; section 2.4 lists related work, and the literature search behind it was limited. We do not know whether a simpler way would have led to the goal.

**Labels.** Numbers and statements carry their status:

| label | meaning |
|---|---|
| [M] | measured; log or output is in the private archive, or the check was repeated for this report |
| [T] | measured at the time; the number survives only in working notes |
| [S] | from source code or a publication |
| [E] | estimate, with named assumptions |
| [H] | hypothesis, not verified |
| [R] | retrospective interpretation, made with the solution known |

---

## 2. Background

### 2.1 The game

*Wizards & Warriors* is a role-playing game for Windows, developed by Heuristic Park under David W. Bradley, who had designed the fifth, sixth and seventh part of the *Wizardry* series, and published by Activision in autumn 2000 [S: 1, 2]. Development took from 1996 to 2000 [S: 1]. Release dates differ between sources: 4 October 2000 in North America [S: 1], 26 or 27 September in
two databases (seen in search results only). The game was announced in 1997 under the title *Deep Six*, planned for Virgin, and was called *Swords & Sorcery* before it got its final name with Activision [S: 2].

This explains two names in the evidence: the executable is called `deep6.exe`, and the debug information inside it names source files such as `d6\work\combat.c` (drive letter omitted here) [M]. The link between the working title and these names is obvious but is our reading [R].

### 2.2 The executable

The reference is `deep6.exe` from the publisher's update archive "v1.0" (2,304,147 bytes, SHA-256 `0bd07696...`). It contains the debug trailer of the Watcom linker (format version 3.0) with the paths of the modules and the names and addresses of functions and global variables, including those declared `static` [M]. The parts for local variables, types and line numbers are empty in every module
[M]. So the *boundaries* and *names* of functions are historical facts, but nothing is known directly about the inside of a function.

A version that is sold today differs in 365 bytes in 15 functions, which were edited by hand [M]. `SpellCollide_` is identical in both.

The project as a whole reconstructs 4,435 functions (1,661,461 bytes) of this executable. In the last sealed build round before this report 4,362 functions (98.4 %) and 1,598,064 bytes (96.2 %) were byte-exact; `SpellCollide_` is not counted in it yet [M]. `combat.c` has 135 functions; 132 of the other 134 were exact before this work began with the same compiler and the same options [M]. There was therefore no doubt about the compiler.

### 2.3 Watcom C 10.6a

Watcom C/C++ was a compiler family for DOS, Windows and OS/2, known for its optimization and widely used for games of the 1990s. Version 10.0 dates from 1994, 10.6 from 1996, 11.0 from 1997; the sale ended in 2000, and Open Watcom 1.0 was published as open source on 28 January 2003 [S: 3]. A game of 2000 built with a compiler of 1996 is plausible, because the development began in 1996 [R].

The version was identified in the earlier phase of the project by comparing the linked C library: 135 of 135 library modules agree with 10.6a, 112 of 135 with 10.5, 44 of 123 with 11.0 [M]. The options for `combat.c` are

```
wcc386 -zq -bt=nt -mf -5r -ox -fp5 -fpi87 -s -zp4 -ot -oe=20 -oa
```

Important here: `-ox -ot` full optimization for speed, `-5r` arguments in registers, `-oe=20` expansion of small functions at the place of the call, `-oa` assumption that pointers do not overlap.

### 2.4 Related work

**Community projects.** Byte-exact reconstruction is practised for console games with their original compilers. Common tools are `decomp-permuter`, which changes a C text at random and compiles every candidate [S: 4], the collaborative site decomp.me [S: 5], a debugger that prints the register allocator's state of the Metrowerks compiler [S: 6], a tool collection that contains an offline simulation of that allocator [S: 7],
and the unfinished reconstruction of the IDO compiler, with an interactive view of its global optimizer [S: 8, 9].

**Watcom.** The Daggerfall decompilation reports that all 2,297 functions of the game's own code (580,076 bytes) are matched with Watcom C32 10.0a [S: 10]. This code was compiled *without* optimization (`-od`), so the problems of this report, register choice and the order of thousands of temporaries, do not arise in the same form; its tool `w10_frame.py` predicts the stack
layout from the declarations. `gamesrc-ver-recreation` restores historical executables from *published* source code with the original Watcom and Borland versions [S: 11]. An early search of ours had missed both; a later one found them.

**Research.** Schulte and others evolved C texts towards byte equality by evolutionary search [S: 12]. Recent work combines language models with compiler feedback and search [S: 13, 14, 15]. Stochastic search over programs is older: Massalin's superoptimizer [S: 16] and STOKE [S: 17] search instruction sequences. Register allocation by priority was described by Chow and Hennessy [S: 18]; the
better known alternative is graph colouring [S: 19, 20].

**Methods.** The compiler uses Shell's sort [S: 21] with a gap rule that resembles the one of Frank and Lazarus [S: 22]. Simulated annealing goes back to Kirkpatrick, Gelatt and Vecchi [S: 23], population annealing to Hukushima and Iba [S: 24] and Machta [S: 25], and its use on graphics cards was described by Barash and others [S: 26]. Training a network on simulated data to invert a simulator is known as
simulation-based inference [S: 27]; DeepCoder used networks to guide program search [S: 28].

We found no description of the combination used here, but this is a statement about a search of a few hours, not a claim of novelty.

---

## 3. The problem, formally

Let `S` be the set of C texts of one function with the rest of the file fixed, `C` the compiler with fixed version and options, and `R` the linking step that fills every field referring to a symbol with the address of this symbol in the original executable. Let `b` be the `n` bytes of the original function.

> **Matching problem.** Find `s` in `S` with `R(C(s)) = b`.

`SpellCollide_` contains 431 link fields of four bytes, 291 relative and 140 absolute [M]. Because the debug trailer gives the original addresses, these fields are *compared*, not masked. A comparison with masks would accept a call to a wrong function.

Two texts are equivalent, `s ~ t`, if `R(C(s)) = R(C(t))`. A solution belongs to the equivalence class of the original text. It need not be the original text. Sections 8.4 and 16 discuss how large this class is.

It is useful to split the result of a compile into three parts: the sequence of instructions `I(s)` without registers and stack offsets, the registers `r(s)`, and the stack slots `z(s)`. A change of the text is called **neutral** if `I` stays the same. The work had three stages:

```
stage 1   find s1 with I(s1) = I(b)                                   statements
stage 2   among neutral changes of s1:  r(s2) = r(b)                  registers
stage 3   among neutral changes of s2:  r(s3) = r(b), z(s3) = z(b)    stack slots
```

Stages 2 and 3 look like details. In fact they are where almost all of the time went: about 75 minutes for stage 1, six hours for stage 2, ten hours for stage 3 [M].

---

## 4. The function

`SpellCollide_` is called when a spell reaches its target. It is one large `switch` over the number of the spell.

| property | value |
|---|---|
| address, size | 0x004b7bc0, 12,269 bytes, plus 3 bytes of padding [M] |
| SHA-256 of the bytes | `e4fc55bb0dc1b6afd6f1c7837dcef39623708933962591ba6349d2cea5fe6805` |
| instructions | 3,225, of them 1,151 `mov`, 427 `push`, 291 `call`, 229 `cmp`, 193 `jmp`, 144 `shl` [M] |
| jumps | 532, and three jump tables with 19 entries [M] |
| parameters | number of the spell, caster, target, strength of the impact (all in registers) |
| stack frame | 760 bytes: 8 bytes of temporaries, 20 records of 12 bytes, two texts of 256 bytes [M] |
| length of the reconstructed text | 1,003 lines (text A) or 981 lines (text B), 150 `case` labels [M] |

**19 copies of a dice record.** The game describes a dice roll "2d6+3" by a record

```c
typedef struct { int count, sides, bonus; } Dice;
```

and a small function that fills one and passes it on:

```c
int DamageDice(int count, int sides, int bonus) { Dice dice; dice.count = count; ... return DiceRoll(dice); }
```

With `-oe=20` the compiler expands this function at 19 of its 20 calls (the rule behind this number is in [COMPILER_MODEL.md, section 5.3](COMPILER_MODEL.md#53-other-rules-that-matter-for-the-list)). Each expansion brings its own copy of `dice`. Together with a variable `dice` of the function itself there are 20 objects of 12 bytes [M]. Nothing in their use distinguishes them for the compiler.

**About 1,300 names.** The compiler gives a *name* to every intermediate result that another operation needs. The text at the end of stage 1 has 1,279 names, the final texts have 1,296 in the first list and 1,370 in the last one [M]. The task that led to this report speaks of "approximately 1,280"; this is the number at stage 1.

---

## 5. From the first text to the last obstacle

The function had been worked on before by another AI agent between 13 and 20 December. The text that stood in the project on 22 December had 12,263 bytes; its behaviour had been compared with the original in 5,514 emulated cases without a difference [T]. Private attempts of the same campaign had come down to 207 differing bytes.

| text | time, 22 Dec | size | instructions equal | only stack offset wrong | register or constant wrong | other instruction | different bytes |
|---|---|---:|---:|---:|---:|---:|---:|
| start | 00:28 | 12,263 | 3,025 | 35 | 146 | 37 | - |
| statements right | 01:30 | 12,277 | 2,956 | 133 | 125 | 24 | - |
| registers right | 07:58 | 12,269 | 3,043 | **182** | 0 | 0 | 182 |
| first complete slot order | 17:38 | 12,265 | 3,197 | 0 | 25 | 3 | - |
| the same, better wording | 18:19:00 | 12,269 | 3,211 | 0 | 14 | 0 | 29 |
| **first exact text** | 18:19:42 | 12,269 | **3,225** | 0 | 0 | 0 | **0** |
| second exact text | 18:34:24 | 12,269 | **3,225** | 0 | 0 | 0 | **0** |

[M; all texts were measured again for this report with an independent program, `verify/milestones/` [private].]

![Milestones](figures/milestones.svg)

**A correct step can look like a step back.** After stage 1 more registers and slots were wrong than before. The statements were right, but their number of temporaries was not. How can one know that the statements are right? By removing the accident: the solver changed the compiler *in memory* so that it served the names in the order of the original. Then all 119 parts of the function
became equal and only slots remained [T, 01:45]. This test, *force the order and see what is left*, separated "wrong statement" from "wrong order" and was one of the most useful ideas of the work [R]. Forced orders were never used for a proof.

**After stage 2** the text had the right size and every instruction and register, and exactly 182 instructions differed in the stack offset. All of them address the 19 copies of the dice record [M]. In the original they lie in one order, in our text in another:

```
original (from the top of the frame):  1022b 96 2 90 1016 1001a 1015 1005 1029 1022a 20 42b 53 72 59 1001b 42a 7 dice 1018
```

(Numbers are the spells whose case contains the call; a and b are first and second use in one case.)

`20! = 2.4 x 10^18` orders are possible, 61 bits. The whole remaining problem was to write the same program in such a way that the compiler produces this one.

---

## 6. How the compiler decides

### 6.1 Two sources of knowledge

| question | Open Watcom source (published 2003 and later) [S] | the historical program [M] |
|---|---|---|
| Which passes exist, in which order? | names and purpose of the passes | the calls were located in the image, e.g. first sort 0x10062cc3, last sort 0x1005ead5 |
| Which sort is used? | `ShellSort` in `cgsrtlst.c`, with its gap rule | replay equal in all rows for 18 texts |
| What is compared? | `AllocBefore`, `TempAllocBefore`, conflict sort | the same keys predict every row |
| What happens to equal entries? | nothing in the comments; follows from the code | confirmed |
| Which register is taken? | `GiveBestReg`, `CountRegMoves` | rule confirmed with hooks in the allocator |
| **How many names does a wording create, and where?** | not in the source in any usable form | measured, one compile per change |
| How many names are made after register allocation? | - | measured: 38 in the final texts |
| Which changes are neutral? | - | measured |

The published source is a later version of the same family. It was used to know where to look. A statement about 10.6a was accepted only when the historical program behaved that way. The most important numbers for this function are in no source at all.

### 6.2 From text to slots

```
C text
  |   front end: one NAME for each intermediate result, in the order of the text
  v
name list 1  ----  MakeConflicts: which names wait for a register?  ----  FIRST SORT  (1,296 rows)
  |
  |   SplitVars: a variable with separate live ranges is cut into PIECES;
  |   the new pieces are put in front                                     (+38 -2)
  v
name list 2  ----  SECOND SORT  (1,332 rows)
  |
  |   register allocation, in the order of a THIRD SORT (list of conflicts)
  |   instruction scheduling; late names are put in front                 (+38)
  v
name list 3  ----  LAST SORT  (1,370 rows)  ----  slots, from the top of the frame downwards
```

### 6.3 The sort

All lists are sorted by one routine [S; behaviour M]:

```
gap = length;  adjust = 1
repeat
    adjust = not adjust
    gap = gap / 2 + adjust
    repeat
        swapped = false
        for i = 0 .. length - gap - 1
            if  a[i + gap]  is strictly before  a[i]:   exchange them;  swapped = true
    until not swapped
until gap == 1
```

For the final texts the gaps are

```
1,296 rows:   648 325 162 82 41 21 10 6 3 2 1
1,332 rows:   666 334 167 84 42 22 11 6 3 2 1
1,370 rows:   685 343 171 86 43 22 11 6 3 2 1
```

Each pass of one gap is *stable*, the sequence of all gaps is *not*. A small example with nine entries, `x` smaller than the others, `A` to `H` equal; gaps 4, 3, 1:

```
start   A B C D E F G H x
gap 4   x B C D A F G H E          the chain A E x has become x A E
gap 1   x B C D A F G H E          A stands behind B C D, E behind F G H
```

One entry with another key has changed the order of equal ones. In `SpellCollide_` this happens in lists of 1,300 rows with some 40 "other" rows, three times in a row.

### 6.4 Keys and weights

**First and second sort** (`AllocBefore`): (1) constants that got a name go to the end; (2) names that wait for a register before those that do not; (3) among the waiting ones, larger *savings* first; (4) among the others, higher number first.

The *savings* of a name are the number of its uses, each multiplied by a weight for the depth of the loop in which it stands [S, M]. In list 1 of text A 114 names wait for a register: 16 with savings above 4, 18 below, and **80 with exactly 4. Of these 80, 76 belong to the 19 dice records**: one row for the whole record and one for each member [M]. For the
compiler they are equal, so only their places decide.

**Last sort** (`TempAllocBefore`): names that held an 8-byte floating point value first, then *smaller size first*. The list has 1,348 names of 1 to 8 bytes, 20 of 12 bytes and 2 of 256 bytes [M].

**Slots** (`AssignOtherLocals`): the list is visited from front to end. Each name that needs memory gets the next place downwards. Large objects are at the end of the list, so they lie at the bottom of the frame, in the order of the list.

### 6.5 A trace

Log of the compiler for text A [M, `verify/model/recorded/trace_A_landed.txt.xz` [private]]. First list, before the sort (beginning, one dice record, end):

```
NM t1652:u4          size 4   ... id 1652 ... conf -1
NM t1651:u4          size 4   ... id 1651 ... conf -1
...
NM t1321{dice}+8:u4  size 4   ... id 1321 ... conf 4
NM t1321{dice}+4:u4  size 4   ... id 1321 ... conf 4
NM t1321{dice}:u4    size 4   ... id 1321 ... conf 4
NM t1321{dice}:xx    size 12  ... id 1321 ... conf 4
...
NM t13{i}:u4         size 4   ... id 13   ... conf 290
NM t12{amount}:u4    size 4   ... id 12   ... conf 29
NM t11{level}:u4     size 4   ... id 11   ... conf 285
NM t10{skill}:u4     size 4   ... id 10   ... conf 23
NM t9{dice}:xx       size 12  ... id 9    ... conf -1
NM t8{value}:u4      size 4   ... id 8    ... conf 35
NM t7{result}:xx     size 256 ... id 7    ... conf -1
NM t6{n}:u4          size 4   ... id 6    ... conf 294
NM t5{message}:xx    size 256 ... id 5    ... conf -1
NM t4{impact}:u4     size 4   ... id 4    ... conf 49
...
```

`conf` is the savings (-1: does not wait). Newest temporaries stand first; the declared variables follow in the order of their declaration (text A declares `i, amount, level, skill, dice, value, result, n, message`); the parameters are last. The end of the last list, after the sort, with the final addresses:

```
NM t1321{dice}:xx    size 12  ... loc -20
NM t892{dice}:xx     size 12  ... loc -32
NM t44{dice}:xx      size 12  ... loc -44
...
NM t104{dice}:xx     size 12  ... loc -224
NM t9{dice}:xx       size 12  ... loc -236
NM t1196{dice}:xx    size 12  ... loc -248
NM t7{result}:xx     size 256 ... loc -504
NM t5{message}:xx    size 256 ... loc -760
```

### 6.6 Pieces of variables

A variable whose uses fall into separate ranges is cut. In a large `switch` this is normal: `amount` in case 7 has nothing to do with `amount` in case 20. Measured rules [M]:

* the range in the highest block keeps the name and its place;
* every other range becomes a new row in front of list 2; first all pieces of the variable declared first, then those of the next one;
* a piece has its own savings.

Therefore **the machine code of a case does not change when its value is moved from one variable to another, but rows move between the lists.** Sharing a variable between two jobs removes a name from list 1 and adds a piece to list 2. This is the main lever of the whole reconstruction.

### 6.7 Registers

```
for each live range, in the order of the third sort (larger savings first):
    for reg in eax, edx, ebx, ecx, esi, edi, ebp:
        skip if taken by an overlapping range that was served before, or forbidden
        saves = number of moves "mov reg, reg" that would disappear
        take the largest saves;  if equal, prefer a register that this function already uses
```

Two consequences matter. Ranges with equal savings are served in the order of the sort, so *the same accident that orders the slots also exchanges registers*. And the preference for registers that are already in use makes each choice depend on all earlier ones.

A second mechanism, a **ring**, supplies registers for constants and memory operands of single instructions: edx, ebx, ecx, esi, edi, ebp, eax in turn. Every instruction that takes part moves the ring on, even if the split instruction is joined again later. So a constant in a wrong register can point to an operation that left no visible instruction [M]. In the final texts two equal
branches are written twice for such reasons: the compiler joins them, but the names exist while the lists are sorted.

---

## 7. Observing the compiler

The compiler is a 32-bit program for a DOS extender (567,698 bytes). `host.c` [private] (7,945 bytes) loads the unmodified image into a Linux process and answers its DOS calls. `hooks.c` [private] (17,491 bytes) replaces single `call` instructions in memory by a detour that writes a log before and after the original routine runs:

```
          original                                   with hook
0x10062cc3  call ShellSort        ->        0x10062cc3  call detour
                                                         detour:  write all names
                                                                  call ShellSort        (original code)
                                                                  write all names
                                                                  return
```

| hook | writes |
|---|---|
| first, second and last sort of the names | the whole list before and after |
| sort of the conflicts | order of service for the registers |
| register allocator | which range is served, what is free, what it takes |
| ring | each step |
| between the passes | the instruction list |

This gave two things. The first is speed: 0.17 s for a file with only this function, without a Windows environment, and several processes at the same time. Tens of thousands of real compiles became possible. The second is *sight*: a wrong slot could be followed back to the row that caused it.

**Test of the understanding.** A program of about 200 lines, written for this report without use of the earlier tools, takes the first list from the log, repeats all sorts and compares. For all 18 exact texts every row of all three sorts and every slot address is equal [M, `verify/model/replay.py` [private]]. A short public version with a test is in [COMPILER_MODEL.md, section 13](COMPILER_MODEL.md#13-reference-implementation), and [section 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) there describes how to write such a host and its hooks.

Limits: the hooks see lists, not reasons. *Why* a wording creates a name at a certain place was learned by compiling the wording and looking at the difference.

---

## 8. Mathematics of the last step

Full derivations are in [MATHEMATICS.md](MATHEMATICS.md). This section gives the results that the search is built on.

### 8.1 Three facts about the sort

**Lemma 1 (chains).** For a fixed gap `g` the passes sort each chain `a[r], a[r+g], a[r+2g], ...` and keep the order of equal entries within a chain.

*Proof.* An exchange concerns two neighbours of one chain that are in the wrong order. It reduces the number of inverted pairs of the chain by exactly one, so the process ends, and at the end no neighbours are inverted. A pair of equal entries is never inverted, and an exchange changes the order of no pair but its own. QED

**Lemma 2 (projection).** Let some entries be marked, and let every unmarked entry be before every marked one, or every marked before every unmarked. Then the final places of the marked entries depend only on the length of the list, their places before the sort and their keys.

*Proof.* In one chain with `L` places and `k` marked entries, these end in the last (or first) `k` places, in the stable order of their keys. `L` depends on length, gap and chain only. Induction over the gaps. QED

This is what makes the search fast. Instead of 1,370 rows only 22 have to be followed in the last sort, and 114 and 129 in the first two, and those can be kept as bits: "a row with savings above 4 stands here", "a row with savings 4 stands here".

**Theorem (chance level).** If `k` entries have equal keys and their labels are assigned to their places at random, each of the `k!` final orders has probability `1/k!`.

*Proof.* Given the places and keys, the sort moves these `k` places by a fixed bijection. A uniformly random order followed by a fixed bijection is uniformly random. QED

So a text that is "random" in this sense hits the wanted order with probability `1/20! = 4 x 10^-19`.

### 8.2 The avalanche

**Proposition.** If one row that needs neither register nor memory is inserted somewhere into the first list, at most `m + 4` different orders of the 22 large objects can result, where `m` is the number of rows waiting for a register (here `m = 114`, so at most 118 orders).

Measured by inserting such a row at each of the 1,297 possible places [M]:

| | text A | text B |
|---|---:|---:|
| places at which the order stays the same | **0** | **0** |
| different orders that occur | 80 | 84 |
| displaced objects of 22: smallest, median, largest | 14, 18, 22 | 14, 19, 22 |

One intermediate result too many, *anywhere* in 12 kilobytes of code, displaces most of the large objects. There is no "almost right".

### 8.3 The variables of the problem

A text of the searched family is described by

```
x = (h, p, w, l, m, d)

h   which variable holds each of 34 values (or a variable of its own inside the case)        <- variable sharing
p   which of 21 expressions are first stored ("parked"), and in which variable
w   wording of three similar cases (64 possibilities)
l   where the loop variables are declared (9)
m   do `level` and `code` share a variable with the loop variables?
d   order of up to 17 declarations                                                          <- declaration order
```

Formally about 2^183 combinations [E]. Both kinds of choice, sharing and declaration order, act on the lists in simple ways:

* **Sharing** decides the *number* of rows. The length of the first list is, for the whole family,

  ```
  N = 1300 + dN + sh + S4 + con
  ```

  with small integers for variables in use, values inside their cases, parked values, loop variables and the wording ([MATHEMATICS.md, section 6](MATHEMATICS.md#6-the-length-of-the-first-list)). This formula was right for 688 of 688 texts that were compiled for a test [M]. The number of pieces follows from `h` and `p` in the same way.
* **Declaration order** decides the *order* of rows in two places: where `dice`, `result` and `message` stand among the last rows of list 1, and in which order the blocks of pieces stand in front of list 2.

Sharing changes the gaps, and thus everything at once. Declaration order changes places only. That is why no declaration order repairs a wrong sharing, a conclusion that was reached independently in two other functions (section 11).

### 8.4 Why the solution set is large

If the orders of different states behave like independent random orders, a family of `F` states contains about `F / 20!` solutions, here formally `2^183 / 2^61 = 2^122` [E]. This number is not to be taken literally, but its message is safe: starting from one solution and going only through solutions, a program collected 269,287 different ones in 90 seconds [M].

The same formula says why complete enumeration of small families had no chance: 5.3 x 10^13 comparisons give an expected number of accidental hits of `2 x 10^-5`. It could have worked only if the original text had been inside the family [R].

---

## 9. The search

### 9.1 A model instead of the compiler

Compiling costs 0.17 s. The model replaces it:

1. **Table.** 11,093 single changes were compiled and their effect on the lists was read from the logs: 1,691 left the instructions unchanged, with 218 different effects on the list [M]. The effects of the changes used in the family are the table `soft.tab` [private]; its principle is described in [GPU_SEARCH.md, section 3.5](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects).
2. **Addition.** The lists of a text are the lists of a base text plus the sum of the effects of its choices.
3. **Sorts.** The three sorts run on bit sets (Lemma 2). One chain of gap `g` becomes a column of a table with `g` columns; 64 columns are counted at once with logical operations.

The assumption in step 2 is not self-evident and was checked with real compiles of random texts: at the end 60 of 60 and 48 of 48 right [T]. Section 9.6 shows where it still fails.

### 9.2 Generation 1: enumeration

For families of 10^6 to 10^13 texts all orders of declarations and all divisions of the values were tried, up to 7.3 x 10^9 comparisons per second. Result: no solution (section 10).

### 9.3 The score

The natural score, the number `K` of objects at the right place, is useless as a guide, because almost every step changes everything (section 8.2). A useful score must be smoother than the thing it measures. The solution was to judge a *neighbourhood* instead of a point. For a state `x` let `Omega` be its declaration order (weight 3) and all orders with two variables exchanged (weight 1 each), `W` the sum of the weights, `K(o)` the
number of right objects for the order `o`, and

```
s_i = sum of the weights of the orders in Omega in which object i is at its place
J   = sum over o of  weight(o) * exp( 1.5 * (K(o) - 20) )

score(x) =  1/2 * sum_i log( (s_i + 0.15) / (W + 1) )            each object should be right in many neighbours
          + 1/2 * log( J / W )                                    many objects should be right at the same time
          - pen * cost(x)                                         the text should not be strange
```

The last term has nothing to do with the compiler. It counts oddities of the text and decides *which* of the many solutions are found.

**Hard limits.** A state is rejected if the length or the number of pieces is not the prescribed one, if it is impossible in C (one variable for two values at the same time), or if it breaks a measured rule for the registers.

### 9.4 Moves

Moves that keep the number of names are the important ones, because they avoid the avalanche: exchange the homes of two values (27 %), move one value into its case and another one out (22 %). Before these two were added the search solved 2 of 12 hidden test problems, afterwards 11 of 12 [T]. The other moves change one value, exchange declarations, wording or merging ([GPU_SEARCH.md, section 3.3](GPU_SEARCH.md#33-moves)).

### 9.5 Annealing

```
R = 16,384 chains in 16 separate groups;  random start;  temperatures T_0 = 4 ... T_L = 0.6 in geometric steps
for l = 0 .. L-1:
    each chain, on the graphics card:  25 times
        y = random move(x);  if y is allowed and  random < exp((score(y) - score(x)) / T_l):   x = y
        remember x if one of the orders in its Omega has all 20 objects right
    each group:
        weight_i = exp( score_i * (1/T_(l+1) - 1/T_l) )
        draw 1,024 chains anew in proportion to the weights             (population annealing)
```

One step evaluates up to 16 declaration orders with all sorts. Speed: 7.4 million steps per second on an RTX 3090, 3.7 million on an RTX 3060; memory about 300 MB [M].

**The decisive parameter was the length.** With equal computing time [M, 22 Dec, 18:14 to 18:17]:

| temperature steps x runs | groups in each run | best number of right objects : number of runs (last line: groups) |
|---|---:|---|
| 20 x 20 | 4 | 14:2 15:6 16:11 17:1 |
| 40 x 10 | 4 | 15:3 16:4 17:2 18:1 |
| 80 x 5 | 4 | 17:2 18:3 |
| 160 x 3 | 8 | 18:3 |
| 320 x 1 | 16 | 17:7 18:8 **20:1** |

![Length of the cooling](figures/cooling.svg)

About 1,460 short runs had given one complete order [T]. The next 192 groups with 320 steps gave 13 [M]. Model, region, moves and score were the same.

### 9.6 From a solution of the model to bytes

A complete order in the model is not yet an exact text:

| step, solutions of the first long runs | number |
|---|---:|
| solutions compiled | 45 |
| with the assumed 38 late names | 31 |
| of these: wanted order in the real compile | 16 |
| all registers right as well | 0 |
| twelve neutral wordings of one with a single wrong pair of registers: exact | **7 of 12** |

[M]. In all, 688 recorded states of later runs were compiled for this report. The predicted length was right for 688, the predicted order for 447 (65 %), or for 440 of the 522 with 38 late names [M]. The same model had been right for all of 108 *random* texts. The difference is instructive: a search prefers states that the model judges too kindly, so **a search collects the errors of its model** [R].

---

## 10. What failed

The full account is [FAILED_APPROACHES.md](FAILED_APPROACHES.md). Most of the 18 hours were unsuccessful.

| attempt | result | reason |
|---|---|---|
| writing styles applied to the whole function, 4,320 texts | none right | style alone does not decide |
| first register search | void | the model counted a variable at every use |
| "ten rows are missing between case 21 and case 42" | not significant | the best of 380 hypotheses on random data looks the same |
| complete enumeration, 5.3 x 10^13 comparisons | nothing | partly wrong model; otherwise family too small |
| 0 to 8 unknown extra names | nothing | their number was right |
| repairing states with 18 of 20 right | 0 solutions around 361 states | near in number is not near in text |
| 1,150 short annealing runs in the right region | nothing | cooled too fast |
| networks for single values | hardly better than a guess | the order does not contain the information |

**Errors of the simulation.** Seven errors in the model made earlier searches void. None of them showed itself during a search. The most expensive pattern was this: *test problems were made with the model*. Such problems are solved even if the model is wrong. After 08:45 a new version had to predict the orders of 24 to 60 random texts that were really compiled before it could be used.

**Incomplete candidate spaces.** Three assumptions had excluded the later solution: that four certain values live in the main variable (true for one of them), that `level` and the number of the spell have variables of their own (never tested, because it seemed obvious), and that an author would divide values among variables in a regular way.

**Statistical errors.** Two "significant" findings disappeared when the same procedure was applied to random data. After two solutions with 38 pieces it was written down that the original has 38 pieces; two hours later exact texts with 27 pieces were known.

---

## 11. Findings from other functions

At the same time the lead worked on two drawing functions with the same kind of obstacle: `Part_Draw_` (9,788 bytes) and `Part_DrawPerspec_` (8,691 bytes). The human had ordered this division at 06:30 with the words that breakthroughs there "might eventually help the spellcollide". Seven findings were passed on [M: messages and times in `archive/correspondence` [private]]:

| from | finding | effect on `SpellCollide_` |
|---|---|---|
| `Part_Draw_`, 06:57 | a branch written twice is joined later but leaves names behind | 25 minutes after the message the solver found the two places (cases 1020 and 1037); this completed the registers |
| `Part_Draw_`, 08:19 | pieces of one variable stand together, in the order of the declarations | basis of the second list in the model |
| `Part_Draw_`, 09:06 | search over virtual changes of the list | tried; negative, which showed that the number of names was right |
| `RenderTile_`, 12:13 | the last sort compares sizes only and can be read as equations | exact test for the last sort |
| `Part_Draw_` (exact about 15:05) | a small rest after a long search says nothing against a text | the same lesson again with the length of the cooling |
| `Part_DrawPerspec_` (exact about 17:42) | one scratch variable is first a loop counter, later a drawing option | came five minutes after the first complete order; independent confirmation |

In all three functions the last errors had one common cause: **the original author had used one variable for unrelated purposes, and the reconstruction had two, or the opposite.** The number of names is then wrong, and no order can be right. The practical rule is to question the *identity* of variables before searching their *order*.

How much each finding shortened the work cannot be measured [R]. The first one is the clearest case of a direct transfer.

---

## 12. The solution

### 12.1 Three ingredients

The step from "registers right" to "exact" consists of three kinds of changes. No statement changes its meaning.

**Sharing.** In text A `level` also holds the rank of a summoned monster and five parked values; the number of the spell shares the variable `n` with the number of monsters; 17 values have a variable inside their case; the values of the cases 10, 29, 61, 89 and 1001 are kept in `i`.

**Declarations.**

```c
/* registers right */                  /* text A */            /* text B */
char message[256], result[256];        int i;                  int i;
Dice dice;                             int amount;             int value;
int skill;                             int level;              Dice dice;
int amount;                            int skill;              int level;
int count;                             Dice dice;              int power;
int level;                             int value;              int n;
int rank;                              char result[256];       char message[256];
int code;                              int n;                  int skill;
int i;                                 char message[256];      char result[256];
```

`message` must end at offset 0 of the frame. This is not free: with another offset an address needs one byte more, the common end of three cases becomes longer than 20 bytes, the compiler no longer copies it, and 64 instructions are missing [M].

**Statements.** Values are stored in two steps at twelve places (`n = level / 3; value = n + 1;`), and equal statements are arranged differently. The last change of all was the place of one line in case 49, which exchanged two equally good registers (names replaced by neutral ones here):

```diff
-    flag[target] = 1;
     home[target].x = unit[target].position[0];
     home[target].y = unit[target].position[1];
     home[target].z = unit[target].position[2];
+    flag[target] = 1;
```

29 wrong bytes before, 0 after [M, 18:19:42].

### 12.2 The last sort

Replay of the last sort for text A. Only the 22 large objects are shown; `*` = at its final place [M].

```
start    1001a 1022a 53 42a 42b 7 90 1001b 1015 1029 1016 1018 2 1005 72 20 96 59 1022b dice result message
gap 685, 343, 171    the same
gap  86  90 1001b 1015 1029 1016* 1018 2 1005* 72 20 96 59 1022b dice result message 1001a 1022a 53 42a 42b 7
gap  43  1015 1005 20 90* 1001b 96 59 1022b dice 1029 1016 1018 result message 1001a 1022a 53 2 42a 42b 72 7
gap  22  90 96* 1022b 1015 1005 1029 1016 20 result message 1001b 1001a 1022a 53 2 59 42a* 42b dice* 72 7 1018
gap  11  96 90 1022b 1016 2 1001a* 1015* 1005* 1029* 1022a* 20* result 53* message 59* 1001b* 42a* 42b dice* 72 7 1018
gap   6  96 1022b 2* 90* 1016* 1001a* 1015* 1005* 1029* 1022a* 20* 42b* 53* 72* 59* 1001b* 42a* result dice* message 7 1018
gap   3  96 1022b 2* 90* 1016* ... 42a* 7* dice* message result* 1018
gap   2  1022b* 96* 2* 90* 1016* ... 42a* 7* dice* 1018* result* message*
```

![The last sort](figures/last_sort.svg)

At the beginning not one object is where it belongs. The order appears only because 20 starting places fit together in all eleven steps.

### 12.3 Is every change necessary?

Each of 49 differences between the text with right registers and text A was taken back alone. **None of the 49 texts stayed exact** [M]. And yet no difference is necessary in itself: text B writes 28 of 33 places differently. The solutions form a large set, but from almost every point nearly every single step leads out of it. Of 335 single changes of text A 9 stay exact.

---

## 13. The neural networks

### 13.1 The question

The model computes the order from the text. For the search it would help to know the opposite: *which kind of text gives the order of the original?* Three outer parameters had to be scanned: the length `N` of the first list (about 50 values), the number of pieces, and the wording (64). With short runs no direction could be seen.

The opposite direction has no unique answer, but it has a probability, and a network can learn it from examples:

> **Proposition.** Among all functions `q`, the expected loss `E[-log q(t | y)]` is smallest for the true conditional probability `q = p(t | y)`; the smallest value is the conditional entropy `H(t | y)`.

*Proof.* The loss equals `H(t|y) + E_y[KL(p(.|y) || q(.|y))]`, and the divergence is non-negative and zero only for equality. QED

### 13.2 Data, input, structure

**Data.** Random texts of the family are drawn on the graphics card, and the model computes their orders: about one million examples per second [T]. The networks never saw the original executable during training.

**Input.** 590 numbers: a 20 x 20 table "object a is at place p" and 190 comparisons "a lies above b".

**Structure.**

```
590 -> Linear(1536) -> 5 x [ x + Linear(3072 -> 1536)( GELU( Linear(1536 -> 3072)( LayerNorm(x) ) ) ) ] -> LayerNorm
     -> one linear output for each question:  length N (96 classes), pieces (60), loop form (9), wording (64),
                                              for each of 34 values "inside its case?" ...
```

48.5 million parameters. **Training:** AdamW, batch 65,536, 420 seconds on an RTX 3090, about 65 million texts, each used once.

![Training](figures/training.svg)

| network | question | time | result |
|---|---|---|---|
| inf1 | feasibility | 16:44 | works |
| **inf2a** | length and pieces | 16:47 - 16:54 | useful |
| inf2b | the same with more unknowns | 16:57 - 17:03 | 12 % right, stopped |
| **inf3a** | structure, with N = 1296 | 17:07 - 17:17 | useful, but too sure of itself |
| inf4a | which value in which variable | 17:22 - 17:34 | hardly better than a guess |

### 13.3 Accuracy

On 1,048,576 new random texts inf2a names the right length in 67.9 % (always answering the most frequent length: 5.1 %). When it states 80 to 90 % it is right in 85.0 % [M]. inf3a had used its training data about four times; when it states 80 to 90 % it is right in 76 % [M]. This was not known at the time.

![Calibration](figures/calibration.svg)

A much smaller network with one hidden layer (1.06 million parameters) reaches 61.8 % after 75 seconds of training on a slower card [M]. The depth was not needed.

### 13.4 The answer and its use

For the order of the original:

| question | answer |
|---|---|
| length N | **1296: 0.81**, 1297: 0.07, 1306: 0.03 |
| pieces, with N = 1296 | **38: 0.86**, 39: 0.12 |
| wording | six of 64 wordings together 0.66 |
| which value in which variable | nothing |

[M; can be repeated with `verify/network/ask.py` [private].] Both main texts have 1,296 names, 38 pieces and one of the six wordings. The search had been restricted to these values, so this is partly circular.

**What it was worth.** For this report the final search was run again with and without the hints. A group is an independent population of 1,024 chains [M]:

| fixed in advance | groups with a complete order, 320 steps | 640 steps |
|---|---:|---:|
| length, wording group, 38 pieces | 15 of 288 | 8 of 48 |
| length, wording group | 3 of 96 | 5 of 192 |
| the same, without a restriction for case 1029 | - | 0 of 96 |
| wording group | 0 of 96 | 0 of 128 |
| length | 0 of 96 | 0 of 32 |
| nothing | 0 of 96 | 1 of 448 |

![Control runs](figures/control_runs.svg)

With length and wording group 31 of 720 groups were successful, without this pair 1 of 896 (one-sided exact test, p = 1.7 x 10^-10). The ratio is about 39, and the data guarantee only that it is above 6. A restriction for case 1029 that came from real compiles, not from a network, was active in all successful runs with hints; its share cannot be separated.

Without any hint the search needed 28 runs of 16 groups for one success, about 17 minutes on an RTX 3090 [E]. The training of the networks took 50 minutes. So the networks were **helpful, not indispensable**: with the long cooling that was discovered an hour later, a blind search would probably have found a first complete order in a similar time [R]. Its registers were wrong in both examples that we have [M].

---

## 14. Verification

The proof does not use the model, the hooks or any search program. `verify/verify.sh` [private] does the following:

1. finds the function in the executable through the debug trailer and compares address, size and hash;
2. compiles the whole file `combat.c` with text A and with text B with the unmodified `wcc386` of Watcom 10.6a, first **under Wine** 11.23 in a sandbox without network, then with the native loader;
3. takes the function out of the object file;
4. fills the 431 link fields with the addresses of the original symbols, checks 19 jump table entries, and compares every byte.

| object file | different bytes of 12,269 |
|---|---:|
| text A, Wine | **0** |
| text A, native loader | **0** |
| text B, Wine | **0** |
| text B, native loader | **0** |
| sixteen further texts, native loader | **0** each |
| control: text A with two declarations exchanged | 36 |

[M, `verify/logs` [private]]. `verify.py` [private] was written for this report with the standard library of Python only and shares no code with the tools of the investigation. The control shows that the comparison can fail. How the comparison works is described in [REPRODUCIBILITY.md, section 10](REPRODUCIBILITY.md#10-how-the-comparison-works).

Text A was also tested in the project: with it 133 of the 135 functions of `combat.c` are exact, and none that was exact before is lost [M].

---

## 15. The two texts

| | text A | text B |
|---|---|---|
| origin | first solution of the long runs, then a neutral wording | chosen for natural writing among 269,287 solutions of a walk |
| names in the three lists | 1,296 / 1,332 / 1,370 | the same |
| pieces | 38 | 38 |
| rows with equal key at the same place, list 1 | 1,155 of 1,296 | |
| order of the 22 objects before the last sort | different | different |
| order after it, machine code | the same | the same |
| differences in the text | 42 cases and the declarations | |
| oddities | `level` holds a rank; `n = level / 3; value = n + 1;` | `i = FocusValue(caster, 2) - 2; value = skill + 1 + i;` |

They are independent in the sense that B was not made by editing A, and that both use different divisions of nearly all values. They are not independent in every sense: both come from the same model, the same table and the same restrictions. Text A stands in the project; text B reads better [R].

---

## 16. Equal bytes are not the original source

**Why different texts give equal code.** Three filters lie between text and bytes:

1. The front end forgets names, line breaks, `&&` against nested `if`, array against pointer notation.
2. The sorts know only the number, the keys and the places of names. Different divisions of values can give lists with the same relevant places: the 18 exact texts have six different orders before the last sort and one after it [M].
3. Of 1,370 names in the last list only 22 need a certain place.

**By counting.** The slot order carries 61 bits, the registers about 79 bits [T]. The family offers formally up to 183 bits of choice [E]. Many solutions must exist.

**What the instructions do tell.** Two experiments give a rough scale. In 131 exact functions of the same file 8,435 single changes of spelling were compiled [M]: array for pointer notation changed the code in 0 of 924 cases, exchanged declarations in 9 of 145, exchanged statements in 1,158 of 1,230. And single places of text B were written differently and compiled with 60 random orders of the
equal names: some spellings never become right, whatever the order, and are therefore excluded [M]. This supports the conditional expressions in the cases 93, 98 and 102, the variable in case 90 and three separate zero assignments in case 104.

| part of the text | status |
|---|---|
| control flow, calls, constants, order of most statements | supported by the instructions |
| names of functions and global variables | historical, from the debug trailer |
| `?:` in 93, 98, 102; three statements in 104 | supported; other tested spellings are excluded |
| dice inside `FocusValue(...)` | supported by a sister function in the same file |
| branch written twice in 1020 and 1037 | possible; fits only together with the rest |
| which variable holds which value, declaration order, parked values | **found by search, probably not original** |
| names of local variables and fields | invented |

---

## 17. Limits

* **One function.** All numbers about the search are from one function and one family of texts. A second function of the project with 11,106 bytes was solved with parts of the method on the same day ([GENERALIZATION.md, section 2.1](GENERALIZATION.md#21-a-second-function-executecode_)), but the full chain including networks was used once.
* **A trained eye was needed.** The table of effects, the list of 34 values and the register rule are hand-made for this function. Building them took hours and most of the errors.
* **The model is not complete.** Names made after register allocation and the real registers were not modelled.
* **The networks' answer depends on the prior**, the way random texts are drawn. It gave 27 pieces a probability of 0.0003, but five exact texts with 27 pieces exist [M].
* **Control runs are small.** One success without hints is a weak basis for a rate.
* **The bytes prove equal machine code**, not that the function is free of errors or that the called functions are right.
* **Attribution.** The influence of single ideas on the duration cannot be measured afterwards.

---

## 18. Reproducibility

The levels of this table use private programs. What can be repeated with the public edition alone is listed in [REPRODUCIBILITY.md, section 0](REPRODUCIBILITY.md#0-what-can-be-repeated-with-this-edition-alone).

| level | what | time |
|---|---|---|
| 1 | both texts, Wine and native, byte comparison; 16 further texts; negative control | 1 minute |
| 2 | replay of the compiler's sorts, avalanche experiment | in the same script |
| 3 | search with seed 3005: 40 solutions, 120 texts, 3 exact | 72 s + 25 s, RTX 3060 |
| 4 | question to the networks | 1 minute, no card needed |
| 5 | original tools in a working copy | hours |

The search gave the same 40 solutions on two different cards [M]. The game and the compiler are not included for legal reasons; their hashes are. Training data of the first networks cannot be repeated exactly, because the seeds came from the clock. Commands, versions and seeds: [REPRODUCIBILITY.md](REPRODUCIBILITY.md). `MANIFEST.sha256` [private] lists every archived file.

---

## 19. Use for other projects

[GENERALIZATION.md, section 3](GENERALIZATION.md#3-recipe-for-the-same-compiler-watcom-10x-c), gives a recipe. In short:

1. **Compare without masks**, with the addresses of the original.
2. **Look before searching.** An hour spent on a native host and on hooks for the compiler's lists paid for itself many times.
3. **Force the order** to find out whether the statements are right.
4. **Question the identity of variables** before their order.
5. **Measure effects one at a time**, then add them, then test the sum with random real compiles.
6. **Count bits.** Below about 20 bits of disorder enumerate; up to 40 bits replay the sort on a processor; above that a score and annealing are needed.
7. **Cool slowly.** Vary the length of the annealing before changing anything else.
8. **Choose the text at the end.** If there are many solutions, take the one that a person would write, and say what is not known.

The expensive part of the method is worth it only for functions with ten or more equal objects among more than a thousand names. In this project two of about 4,400 functions needed it.

For other compilers the plan needs three things: the compiler can be run many times, its lists can be seen or inferred, and the source controls the ties. This holds for many compilers of that time; the sort and its details do not carry over.

---

## 20. Conclusions

A function of 12 kilobytes was rebuilt to the last byte with the compiler of 1996. The obstacle was not the logic of the program but the order in which the compiler handled equal things. It became tractable when the compiler was treated as an object of measurement: its lists were logged, its sorts repeated, the effect of each change of the text measured. After that the problem was
a search in a large space with an exact but chaotic objective, and it was solved by smoothing the objective over neighbouring declaration orders and by cooling slowly enough.

The networks contributed two numbers and a group of six wordings. This saved search time by a measurable factor but was probably not decisive. The most expensive mistakes were not in the search but in believing a model that had been tested only with problems of its own making.

The result is certain in one respect, the bytes, and open in another, the original text. Both statements belong together. A matching reconstruction is a proof about a program and only a hypothesis about its author.

---

## Credits

* **The user (human)** started and directed the project, set byte equality as the goal, supplied the executables and the compiler, gave this function its own agent and priority, provided the graphics cards, proposed to study the compiler itself and the habits of the authors, ordered the parallel work on the drawing functions, found the v1.0 executable, and asked for this report and for the preservation of the original
  tools.
* **The earlier campaign** (another AI agent) supplied the first text, the identification of the compiler and the decoder of the debug information.
* **The lead** (Claude Opus 5.6) wrote the native host and the first hooks, solved the drawing functions, passed on the findings, verified and landed the result, and wrote this report.
* **The solver** (Claude Opus 5.6, separate agent) wrote the search programs, the score and the networks, and found both exact texts.
* **Automated search** chose the final distribution of values and declarations.

A detailed table with times is in [PROVENANCE.md, section 2](PROVENANCE.md#2-who-did-what).

---

## References

Pages were read on 21 and 22 December 2026. For items marked (abstract) only the abstract or a summary was read; for items marked (standard) the bibliographic data were checked, the content is cited from general knowledge. All entries were checked again for the public edition; two titles and one address were corrected and DOIs were added.

1. "Wizards & Warriors (2000 video game)". Wikipedia. https://en.wikipedia.org/wiki/Wizards_%26_Warriors_(2000_video_game)
2. "Wizards & Warriors". Hardcore Gaming 101. https://www.hardcoregaming101.net/wizards-warriors-2000/
3. "Watcom C/C++". Wikipedia. https://en.wikipedia.org/wiki/Watcom_C/C%2B%2B ; Open Watcom version 2, source, revision `8aa2fe306234448827fe73421f2f82823269e2c3`. https://github.com/open-watcom/open-watcom-v2
4. decomp-permuter. https://github.com/simonlindholm/decomp-permuter
5. decomp.me. https://github.com/decompme/decomp.me
6. mwcc-debugger. https://github.com/cadmic/mwcc-debugger
7. ds-decomp-more-tools. https://github.com/hmatt1/ds-decomp-more-tools
8. n64decomp/ido. https://github.com/n64decomp/ido
9. decompals/ido-matching-decomp. https://github.com/decompals/ido-matching-decomp
10. Daggerfall decompilation. https://github.com/brotchie/daggerfall-decomp
11. gamesrc-ver-recreation. https://www.doomwiki.org/wiki/Gamesrc-ver-recreation (summary)
12. E. Schulte, J. Ruchti, M. Noonan, D. Ciarletta, A. Loginov: Evolving Exact Decompilation. Workshop on Binary Analysis Research (BAR) 2018. https://www.cs.unm.edu/~eschulte/data/bed.pdf ; longer version with the title "Evolving Byte-Equivalent Decompilation from 'Big Code'": https://www.cs.unm.edu/~eschulte/data/bed-full.pdf
13. J. Bi, X. Fang, A. Chaube, J. W. De Souza Magalhães, R. C. O. Rocha, M. O'Boyle: Echo: Learning-based Matching Decompilation using Trusted Back Translation. arXiv 2609.18706, 2026 (abstract)
14. A. Shypula, O. Bastani, E. Schwartz: Decaf: Improving Neural Decompilation with Automatic Feedback and Search. arXiv 2605.11501, 2026 (abstract)
15. O. Abusabha, S. Hwang: The Evolution of Binary Decompilation in the Modern Era: A Taxonomy, Literature Review, and Future Perspectives. arXiv 2608.24955, 2026 (abstract)
16. H. Massalin: Superoptimizer: A Look at the Smallest Program. ASPLOS II, 1987, 122-126. DOI 10.1145/36206.36194 (standard)
17. E. Schkufza, R. Sharma, A. Aiken: Stochastic Superoptimization. ASPLOS 2013. arXiv 1211.0557 (abstract)
18. F. C. Chow, J. L. Hennessy: The Priority-Based Coloring Approach to Register Allocation. ACM TOPLAS 12(4), 1990, 501-536. DOI 10.1145/88616.88621 (standard)
19. G. J. Chaitin: Register Allocation & Spilling via Graph Coloring. SIGPLAN Symposium on Compiler Construction, 1982, 98-105. DOI 10.1145/800230.806984 (standard)
20. P. Briggs, K. D. Cooper, L. Torczon: Improvements to Graph Coloring Register Allocation. ACM TOPLAS 16(3), 1994, 428-455. DOI 10.1145/177492.177575 (standard)
21. D. L. Shell: A High-Speed Sorting Procedure. Communications of the ACM 2(7), 1959, 30-32. DOI 10.1145/368370.368387 (standard)
22. R. M. Frank, R. B. Lazarus: A High-Speed Sorting Procedure. Communications of the ACM 3(1), 1960, 20-22. DOI 10.1145/366947.366957 (standard)
23. S. Kirkpatrick, C. D. Gelatt, M. P. Vecchi: Optimization by Simulated Annealing. Science 220(4598), 1983, 671-680. DOI 10.1126/science.220.4598.671 (standard)
24. K. Hukushima, Y. Iba: Population Annealing and Its Application to a Spin Glass. AIP Conference Proceedings 690(1), 2003, 200-206. DOI 10.1063/1.1632130 (standard)
25. J. Machta: Population annealing with weighted averages: A Monte Carlo method for rough free-energy landscapes. Physical Review E 82, 026704, 2010. DOI 10.1103/PhysRevE.82.026704, arXiv 1006.0252 (abstract)
26. L. Y. Barash, M. Weigel, M. Borovský, W. Janke, L. N. Shchur: GPU accelerated population annealing algorithm. Computer Physics Communications 220, 2017, 341-350. DOI 10.1016/j.cpc.2017.06.020, arXiv 1703.03676 (abstract)
27. K. Cranmer, J. Brehmer, G. Louppe: The frontier of simulation-based inference. PNAS 117(48), 2020, 30055-30062. DOI 10.1073/pnas.1912789117, arXiv 1911.01429 (abstract)
28. M. Balog, A. L. Gaunt, M. Brockschmidt, S. Nowozin, D. Tarlow: DeepCoder: Learning to Write Programs. ICLR 2017. arXiv 1611.01989 (abstract)
29. I. Loshchilov, F. Hutter: Decoupled Weight Decay Regularization. arXiv 1711.05101 (AdamW, standard)
30. K. He, X. Zhang, S. Ren, J. Sun: Deep Residual Learning for Image Recognition. arXiv 1512.03385 (standard)
31. J. L. Ba, J. R. Kiros, G. E. Hinton: Layer Normalization. arXiv 1607.06450 (standard)
32. D. Hendrycks, K. Gimpel: Gaussian Error Linear Units (GELUs). arXiv 1606.08415 (standard)

---

## Appendix A. Words used here

A longer index with the usual terms of other fields is in [README.md](README.md#terminology-index).

| word | meaning |
|---|---|
| block | piece of code without jumps inside |
| chain (sort) | entries of a list with equal distance `g` |
| chain (search) | one random walk of the annealing |
| conflict | record of a name that competes for a register |
| group | 1,024 chains of the search that exchange states among each other only |
| late name | name made after register allocation |
| name | the compiler's record for an intermediate result, a variable or a parameter |
| neutral change | change of the text that leaves the instructions the same, apart from registers and slots |
| parked value | part of an expression that is stored in a variable first |
| piece | separate live range of a variable, cut off as a name of its own |
| savings | weight of a name: number of uses, weighted by loop depth |
| slot | place of an object in the stack frame |

## Appendix B. Timeline

![Timeline](figures/timeline.svg)

| time (22 Dec 2026) | event |
|---|---|
| 21 Dec 17:02 | native host for the compiler, for another function |
| 00:27 | start with the text of 19 December |
| 01:45 | all statements right |
| 02:04 | the user gives this function priority |
| 03:09 | the user allows both graphics cards |
| 07:08, 07:33 | finding from `Part_Draw_`; the two doubled branches |
| 07:58 | all registers right |
| 08:00 - 12:40 | enumeration |
| 12:42 | first soft score |
| 15:05 | `Part_Draw_` exact |
| 16:44 - 17:34 | networks |
| 17:37 | first complete order in the model |
| 17:42 | `Part_DrawPerspec_` exact |
| 18:06 | new moves |
| 18:14 | test of the cooling length |
| **18:19:42** | **first byte-exact text** |
| 18:22 | checked and taken into the project |
| 18:34 | text B |

## Appendix C. Files

See [README.md](README.md#documents) for the documents and [there](README.md#private-supporting-evidence) for the private archive.

[private]: README.md#private-supporting-evidence
