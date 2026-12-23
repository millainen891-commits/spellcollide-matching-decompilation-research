# The optimizer of Watcom C 10.6a: a working model

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

What has to be known about the historical compiler to rebuild a function byte for byte when every statement is already right and only
registers and stack slots are wrong. Everything here was needed for `SpellCollide_`; most of it applies to every function of the project.

**Evidence labels** used in all documents of this folder

| label | meaning |
|---|---|
| **[M]** | measured; the log, output or receipt is in the private archive, or the check was repeated while this was written |
| **[T]** | measured at that time; the number survives only in the notes and summaries written during the work |
| **[S]** | read in source code or in a publication |
| **[E]** | estimate; the assumptions are named |
| **[H]** | hypothesis that was not verified |
| **[R]** | interpretation made afterwards, with the solution known |

Two sources of knowledge must be kept apart:

* **Open Watcom source [S].** The code generator was published years after 10.6a, as part of Open Watcom. We read revision
  [`8aa2fe306234448827fe73421f2f82823269e2c3`](https://github.com/open-watcom/open-watcom-v2/tree/8aa2fe306234448827fe73421f2f82823269e2c3/bld/cg) of `open-watcom-v2`,
  folder `bld/cg`. File names such as `c/cgsrtlst.c` in this text are relative to it. It explains *why* something happens. It is not the source of 10.6a and must not be trusted for details.
* **The historical binary [M].** The unmodified compiler image was run with logging hooks (section 9). Only what was seen there, or what predicted
  real compiles, is stated as a fact about 10.6a.

---

## 1. Identity of the compiler and the command line

| item | value | label |
|---|---|---|
| product | Watcom C/C++ 10.6a, `wcc386` ("WATCOM C32 Optimizing Compiler Version 10.6") | [M] |
| `binnt/wcc386.exe` | 9,216 bytes, sha256 `b533dd0b4685cd6e1b32a4dcb2e83624a5bf36d61453af6d171527602c049d7e`, a loader for the next file | [M] |
| `binw/wcc386.exe` | 567,698 bytes, sha256 `a257b6a25a95f02b404c4571839297af0a8cd941479f4dd19149ea949fd88c42`, the compiler itself (W32RUN format) | [M] |
| options | `-zq -bt=nt -mf -5r -ox -fp5 -fpi87 -s -zp4 -ot -oe=20 -oa` | [M] |

How the version was found: the C and math libraries linked into the game agree completely with those of 10.6a (135 of 135 and 25 of 25 library
modules), while 10.5 gives 112 of 135 and 11.0 gives 44 of 123 [M, `archive/original/project/phase5h/analysis/toolchain/README.md` [private]]. The options were settled
earlier in the project by matching thousands of functions, not by this work.

What the options mean here: `-5r` register calling convention (arguments in eax, edx, ebx, ecx), `-ox` full optimization, `-ot` favour time,
`-oe=20` inline functions of up to 20 operations, `-oa` assume no aliasing, `-s` no stack checks, `-zp4` structure packing 4.

---

## 2. The passes between statements and machine code

```
C text
  |  front end (one name for every intermediate result, in text order)
  v
instruction list + list of NAMES (temporaries, variables, parameters)
  |  joins repeated calculations, moves code out of loops, shares equal block endings ...
  |  constants and memory operands of single instructions take registers from a RING            section 7
  v
MakeConflicts        FIRST SORT of the name list                                             section 4.1
  v
SplitVars            variables with separate live ranges are cut into PIECES                 section 5
                     SECOND SORT of the name list                                            section 4.2
  v
RegAlloc             THIRD SORT, the list of conflicts = order in which registers are served section 4.3, 6
  v
scheduler, late temporaries
  v
AssignTemps          LAST SORT of the name list = order of the stack slots                   section 4.4, 8
  v
object file
```

The order of the calls was read in the historical image [M]: image base 0x10000000, MakeConflicts 0x10062ea8 with the name sort at the call 0x10062cc3;
SplitVars 0x10063596, which ends with a second MakeConflicts; DeadInstructions 0x10064396; RegAlloc; sort of the conflicts called at 0x1006194f; last name sort
called at 0x1005ead5; ring at 0x1006c5b8.

**The one idea that explains everything else:** the machine code depends on the names of the intermediate results through *four sorts of lists in which
most entries have equal keys*. The sort is not stable over the whole list, so the place of equal entries depends on the length of the list and on the places of
all other entries. A change anywhere in the function that adds one intermediate result can therefore exchange registers and stack slots everywhere, although the
instructions stay the same.

---

## 3. The sort

`ShellSort` in `c/cgsrtlst.c` [S]; the image behaves exactly like it [M: replay against the compiler, section 10]:

```c
gap = length;
adjust = 1;
do {
    adjust = !adjust;
    gap = gap / 2 + adjust;
    do {
        swap = false;
        for (i = 0; i < length - gap; ++i)
            if (before(array[i + gap], array[i])) {          /* strictly before */
                exchange(array[i], array[i + gap]);
                swap = true;
            }
    } while (swap);
} while (gap != 1);
```

Consequences (proofs in [MATHEMATICS.md, section 3](MATHEMATICS.md#3-what-one-gap-does)):

1. **Equal entries are never exchanged.** With a fixed gap `g` the list falls into `g` chains (places `r, r+g, r+2g, ...`), and the pass sorts every chain
   stably.
2. Over all gaps the result is **not** stable: two equal entries can overtake each other because they stand in different chains and are carried along by
   different neighbours.
3. **The gaps depend on the length.** `n = 1296`: 648 325 162 82 41 21 10 6 3 2 1. `n = 1370`: 685 343 171 86 43 22 11 6 3 2 1. The value 2 can occur twice
   (`n = 994`: 497 249 124 63 31 16 8 5 2 2 1).
4. Entries that differ from the mass of equal ones ("marked" rows) can be followed alone. Their final places do not depend on the order of the others. This makes
   a replay in microseconds possible.

Lists longer than the available memory are cut in two and merged [S]; this never happened here.

---

## 4. The four lists

Numbers in brackets are those of the final text of `SpellCollide_` (text A, `verify/sources/functions/A_landed.c` [private]), read from the trace [M].

### 4.1 First list (1,296 rows)

Order before the sort, from the front:

```
[temporaries, newest first] [declared variables, first declared first] [parameters, last first]
 t1652 t1651 t1650 ...        i amount level skill dice value result n message   impact target caster spell
```

* The front end numbers the names while it reads the text. A temporary is a name for **one operation whose result is needed by another operation**: an operator
  inside an argument, inside a condition, or in front of a store into a structure member. The outermost operator of an assignment to an `int` variable needs none [M].
* Constants that are used in loops get names of their own (flag CONST_TEMP); they are told apart by value only, 32 and 32.0 share one name [M].
* Every call of a function that is expanded in place ("inlined") brings copies of its parameters and local variables. The 19 calls of
  `DamageDice(count, sides, bonus)` give 19 copies of a 12-byte structure `Dice`.

Sort key `AllocBefore` [S, M]:

1. constants (CONST_TEMP) behind all others;
2. names that wait for a register ("have a conflict node") before those that do not;
3. among the waiting ones: larger **savings** first, where savings = number of uses, each weighted by the loop depth of its block;
4. among the others: higher number first.

In this function 114 rows wait for a register at this point: 16 with savings above 4, 80 with savings exactly 4 and 18 with less; 20 rows are constants, the other
1,162 have savings -1 in the log ("not waiting") [M]. **Of the 80 rows with savings 4, 76 belong to the 19 structure copies** (each has one row for the whole
structure and one for each of its three members). All 80 have the same key, so their order among themselves is an accident of the sort.

### 4.2 Second list (1,332 rows)

```
[38 pieces of split variables, highest number first] [first list after its sort, without 2 constants that became unnecessary]
```

Sorted with the same key. The pieces are explained in section 5.

Some texts of the family make the compiler run this stage twice: the trace shows a third rough sort of a list that is already sorted, and it changes nothing [M, seen in the solutions of the one control run without hints that found complete orders, seed 6101, see [NEURAL_NETWORK.md, section 8](NEURAL_NETWORK.md#8-did-it-help)].

### 4.3 Third list: conflicts

One entry for each live range that competes for a register: first the ones that live inside one block (in fixed order), then the reversed sorted first list, then
the pieces. Key: savings, larger first. **This order is the order in which registers are served** (section 6). In this function about 1,270 rows [T, M].

### 4.4 Last list (1,370 rows)

```
[38 late names: made after register allocation] [second list after its sort]
```

Key `TempAllocBefore` [S, M]: names that carried an 8-byte floating point value first; then the **smaller size first**; parts of one variable from its end.
Names that live in registers take part in the sort, although they get no slot. Sizes here: 6 rows of 1 byte, 6 of 2, 1,330 of 4, 6 of 8, 20 of 12 and 2 of 256 bytes [M].

---

## 5. What decides the length and the places

### 5.1 Pieces of variables

A variable whose uses fall into several unconnected ranges is cut (`splitvar.c` [S]). Rules measured on this function [M/T]:

* the piece of the **highest** block (last case of the switch) keeps the name and the place of the variable in the first list;
* every other piece becomes one new row at the front of the second list; variables in the order of their declaration, inside a variable from the highest block to the
  lowest;
* the pieces have their own savings: a value used twice in straight code is "light", a loop counter or a value used in many places is "heavy";
* a variable with only one range is not cut;
* a dead initialiser (`int i = 0;` that is never read) leaves no instruction, but turns every real use into a later piece.

So **sharing one variable between several jobs, or giving each job its own variable, leaves the machine code of each job alone and moves rows between the lists.**
This was the main freedom of the search.

### 5.2 Neutral changes and their effect

"Neutral" means: the instructions stay the same. Effects measured by compiling the change alone (examples from this function [T], table of 25,532 single changes in
`archive/original/scratchpad/sc/a5/nmap.json` [private] [M]):

| change of the text | names in the first list | pieces |
|---|---:|---:|
| `amount = level / 3 + 1;` becomes `x = level / 3; amount = x + 1;` with a shared `x` | -1 | +1 |
| value moved from a shared variable into a variable inside its case | +1 | -1 |
| `if / else` becomes `?:` | +1 for each | 0 |
| `x--;` becomes `--x;` in a loop | constants change | 0 |
| body of two equal cases written twice (joined later by the compiler) | about +1 to +11 | 0 |
| helper function with a result variable instead of `return` of the expression | +1 for each of its 19 copies | 0 |
| `level` and `rank` in one variable | -1 | changes |

A formula for the length in terms of these choices is given in [MATHEMATICS.md, section 6](MATHEMATICS.md#6-the-length-of-the-first-list). How the effects are added up is described in [GPU_SEARCH.md, section 3.5](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects).

### 5.3 Other rules that matter for the list

* Repeated calculations are shared only inside a region of at most 32 blocks; a switch tree is cut from its last case backwards [M].
* Equal endings of cases are joined when they are short enough. For the cases 93, 98 and 102 the common ending is copied up to 20 bytes and otherwise reached with a
  jump; `message` must therefore be the array at offset 0, whose address needs the shorter instruction [M, see [SOLUTION.md, section 4.1](SOLUTION.md#41-declarations)].
* Two branches with the same store of a constant are joined only after the ring (section 7) was served. The code of one branch disappears, its step of the ring stays [M].
* `a = b = 0;` and `b = 0; a = 0;` give different names [M].
* **When a small function is expanded in place** *(added for the public edition; 53 synthetic statements compiled on 22 Dec 2026 [M])*. The helper stands in front of its caller and fits into the limit of `-oe`. Its call is
  nevertheless **not** expanded if a *calculated* intermediate result is waiting to the left of it in the same expression, or if it stands inside `?:`:

  | expanded | not expanded, the call stays |
  |---|---|
  | `send(9, pack(a, b, c))`, `send(value, pack(..))` | `send(value + 1, pack(..))`, `send(value * 2, pack(..))`, `send(read_value(who), pack(..))` |
  | global variable, `*p`, `list[2]`, member at a fixed place, string literal as left argument | array or other address as left argument: `put(text, pack(..))`, `put(&text[4], pack(..))`; a converted value as left argument: `put((char *)number, pack(..))` |
  | `send(pack(..), who + 9)`, `1000 * pack(..)`, `value + pack(..)` | `(who + 2) + pack(..)` |
  | `n = who + 9; send(n, pack(..));` and `p = text; put(p, pack(..));` | `list[who] = pack(..);` |
  | `read_value(pack(..))`, `if (pack(..) > 3)`, `n += pack(..);` | one of the two calls in `send(pack(..), pack(..))` |

  In `SpellCollide_` this explains why 19 of the 20 dice rolls are expanded and the one of case 5 is not: a local text array is an argument to the left of it. Every expanded call brings its own copies of all parameters and local variables, so this rule decides how many equal
  objects the lists contain.

---

## 6. Choice of the register

`AssignConflicts`, `GiveRegister`, `GiveBestReg`, `CountRegMoves`, `NeighboursUse` in `c/regalloc.c` [S]; the behaviour was followed in the image with the
hooks `WCC_RA` [M]. The exact counting and a test of this rule against 2,508 recorded choices are in [section 15](#15-the-register-allocator-in-more-detail).

```
for each live range in the order of the third list:
    if savings == 0: memory
    taken = registers of all ranges that are alive at the same time, registers destroyed inside the range
    best = none, best_saves = -1
    for reg in eax, edx, ebx, ecx, esi, edi, ebp:                       (order of the candidate table)
        if reg is taken or forbidden: continue
        saves = what the instructions of the range gain with reg: "mov reg, reg" disappears, "op reg, x -> reg" needs no extra mov
        if saves > best_saves, or (saves == best_saves and reg was already used in this function and best was not):
            best = reg
    if best was never used in this function and is not worth a push/pop: memory
```

Three consequences:

* A range that is served earlier takes the register from a range that is served later. **Two ranges with equal savings are served in the order of the sort.**
* The rule about already used registers makes the choice depend on everything served before, not only on overlapping ranges.
* The compiler looks at its choice only once. There is no second round that repairs a bad order (except for instructions that need work, which start a new
  round with a new sort).

---

## 7. The ring for constants and memory operands

An instruction that stores a constant to memory, or that has a memory operand, may be split into two (`mov reg, const; mov [mem], reg`), because this was faster on the
Pentium. The register is taken from a ring [S, M]:

* 4 bytes: edx, ebx, ecx, esi, edi, ebp, eax;  1 byte: al, ah, dl, dh, bl, bh, cl, ch;
* the position moves on with every instruction that takes part; registers that are alive, that the instruction destroys or that hold its result are skipped;
* pairs that are still neighbours after scheduling are joined again, so many steps leave no trace in the listing.

A constant in the "wrong" register therefore points to a missing or an extra operation *earlier* in the function, even when that operation left no visible
instruction.

---

## 8. Stack slots

`AssignOtherLocals` and `AllocNewLocal` in `c/temps.c` [S]. The names are visited in the order of the last list; every name that needs memory gets the next slot
**downwards from the top of the frame**, its size rounded up to 4. Temporaries that live inside one block may reuse a slot.

Because small objects come first, the arrays of 256 bytes end at the bottom of the frame. In `SpellCollide_`, from the top: two slots of 4 bytes, 19 structure copies of 12 bytes with
the variable `dice` in between, then `result`, then `message` at `[esp]`; 8 + 240 + 512 = 760 = 0x2f8 bytes [M].

**How to read the wanted order from an executable:** each of the 19 places of the text uses its own copy with a fixed offset from `esp`. The offsets give the order. From the top
of the frame (case number; a and b are the first and the second use in the case):

```
1022b 96 2 90 1016 1001a 1015 1005 1029 1022a 20 42b 53 72 59 1001b 42a 7 dice 1018 result message
```

---

## 9. How the compiler was observed

`binw/wcc386.exe` is a 32-bit program for a DOS extender. `host.c` [private] (7,945 bytes) loads the unmodified image into a native Linux process: it relocates the image to 0x10000000,
switches to its entry point and serves the DOS calls (files, memory, clock) in C. `hooks.c` [private] (17,491 bytes) replaces single `call` instructions in memory by a detour that writes a log
before and after the original routine runs. [Section 16](#16-how-to-build-a-native-host-and-hooks) contains what is needed to write both again.

| hook at | what is written | switch |
|---|---|---|
| 0x1004c134 | start of each function | always |
| 0x10062cc3, 0x1005ead5 | name list before and after the first and second sort, and the last sort | `WCC_NAMES=1` |
| 0x1005a06e | name list at an extra sort that only some functions have | `WCC_NAMES=1` |
| 0x1004c1ef | name list at the end, with the final slots | `WCC_NAMES=1` |
| 0x1006c5b8 | every step of the ring | always |
| 0x1006194f | conflict list | `WCC_SORT=1` |
| 0x10061f7b, 0x100619e6, 0x100619db, ... | allocator: which range is served, what is free, what it takes | `WCC_RA=1` |
| 0x1004c161 ... 0x1004c411 | instruction list between the passes | `WCC_IR=1` |

One line of a name list:

```
NM t44{dice}:xx size 12 usage 3f flags 0 loc -44 id 44 blk 0 conf 4
   |            |       |        |       |       |     |     savings (-1 = does not wait for a register)
   |            |       |        |       |       |     block, 0 = more than one
   |            |       |        |       |       number of the name
   |            |       |        |       place in the frame (only in the last list)
   number{variable of the source}+offset:type
```

The same program can also change the order of the lists on purpose ("what if" switches `WCC_FUZZ`, `WCC_FZP`, `WCC_ORDER`, ...). These switches were used to find out whether a text has the right
structure; they were never used for a proof. The proof is always the unmodified compiler under Wine.

The whole file of 135 functions compiles in 0.8 s this way (1.1 s under Wine), a shortened file with only the function and what it needs in about 0.17 s [M]. Several processes can run side by
side without a Windows environment. That made tens of thousands of real compiles possible (three of the logged series: 25,532 + 11,093 + 4,448 [M/T]).

---

## 10. How well the model describes the compiler

| check | result |
|---|---|
| `verify/model/replay.py` [private]: independent replay of all three name sorts against the trace of the compiler | every row equal in all three sorts, for 18 different exact texts [M] |
| slot addresses recomputed from the last list | equal for 18 of 18 [M] |
| chain model of the lead: any order of the declarations predicted from one compile | 6 of 6 orders equal at every stage; C program and Python program equal for 21 of 21 [T] |
| random texts of the family: order of the 22 objects predicted, then really compiled | 40/40, 39/40, 38/40; later 9/10, 11/12, 15/15, 12/12, 60/60, 48/48; with dead initialisers 50/52 [T] |
| the 45 solutions compiled at 18:19 on 22 Dec 2026 | 31 with the assumed number of late names, 23 of them exactly as predicted; 14 with another number of late names [M] |
| 688 solutions and near states of later runs (`experiments/model_check` [private]) | length of the first list right in 688; 522 with 38 late names, 440 of them exactly as predicted; 166 with 39 to 42 late names, 7 as predicted [M] |
| *added for the public edition:* the program of [section 13](#13-reference-implementation) against three recorded traces and ten versions of a synthetic function | every row of all sorts equal; every stack slot of the synthetic function equal [M] |

The differences in the last lines were not in the sorts but in the *translation* of a text into list rows (section 11).

## 11. What the model does not contain

* **Late names.** The number of names made after register allocation (38 here) was measured, not derived. 14 of 45 solutions had 39, 40 or 43 [M], and 166 of 688 later states 39 to 42 [M]. This is the main reason for wrong predictions.
* **Registers.** The search used only one measured rule (exactly one split variable with a light last piece, in case 1029, 1022, 1018 or 1016). The real registers came from
  compiling. Ties in the cases 8, 49, 72, 2 and 90 could not be predicted [M].
* **Which changes are neutral** was found by compiling, not by theory. A change that is neutral alone can be harmful together with another one.
* The model was checked for C code with integers and structures. Floating point code uses additional rules (order of the x87 stack, 8-byte temporaries first in the last sort),
  which are not part of this documentation (they are collected in the guide of the project, `archive/original/lead/match/GUIDE.md` [private]).

## 12. Short list of rules for practice

1. Get every instruction right first. Force the wanted order of service inside the compiler; if all parts of the function come out right, the statements are right and only the names are off.
2. Read the wanted slots from the executable and the wanted order of service from the registers.
3. Count names. The length of the first list decides the gaps; a text with a wrong length can only be right by accident.
4. Look for names, not for instructions: variables that share a job, values written in two steps, `?:` against `if`, equal branches written twice, dead initialisers.
5. Check every model against real compiles of random texts before searching with it. A model checked only with problems made by itself proves nothing.

---

## 13. Reference implementation

*Added for the public edition.*

The program below contains the mechanism of sections 3 and 4: gap rule, sort, both keys, order of the lists. It needs only Python 3. It was written for this edition and tested in two ways [M, 22 Dec 2026]:

* with the recorded name lists of three byte-exact texts of `SpellCollide_` (1,296 / 1,332 / 1,370 rows twice and 1,296 / 1,321 / 1,359 rows once): every row of all nine sorts equal;
* with the synthetic function of section 14 in ten versions, compiled by the historical compiler: every row of all 30 sorts and every stack slot equal.

```python
import re
from collections import namedtuple

Name = namedtuple('Name', 'number size savings constant x87 offset', defaults=(False, False, 0))


def gaps(n):
    g, adjust, out = n, 1, []
    while True:
        adjust = 1 - adjust
        g = g // 2 + adjust
        out.append(g)
        if g == 1:
            return out


def shell(rows, before):
    """the sort of the compiler, literally"""
    a = list(rows)
    for g in gaps(len(a)):
        swapped = True
        while swapped:
            swapped = False
            for i in range(len(a) - g):
                if before(a[i + g], a[i]):
                    a[i], a[i + g] = a[i + g], a[i]
                    swapped = True
    return a


def rough_before(p, q):
    """AllocBefore: first and second sort"""
    if p.constant != q.constant:
        return q.constant                               # constants last
    if p.savings < 0:                                   # -1 = does not wait for a register
        return q.savings < 0 and p.number > q.number
    return q.savings < 0 or p.savings > q.savings       # equal savings: a tie


def slot_before(p, q):
    """TempAllocBefore: last sort"""
    if p.x87 != q.x87:
        return p.x87                                    # names that carried an 8-byte floating point value first
    if p.size != q.size:
        return p.size < q.size                          # equal size: a tie
    return p.number == q.number and p.offset > q.offset # parts of one variable from its end


def slot_order(first, pieces=(), late=(), dropped=()):
    """last list after its sort; stack slots are handed out in this order, from the top of the frame down"""
    second = list(pieces) + [x for x in shell(first, rough_before) if x not in dropped]
    return shell(list(late) + shell(second, rough_before), slot_before)


# ---- test with the synthetic function of section 14 ----

def read(text):
    """Compact form of a name list, front first.
    120 = name number 120 of 4 bytes that does not wait for a register;  9:3 = with savings 3;  118:21k = a constant
    113r = record of 12 bytes: rows for the members at +8, +4, +0 and for the whole, savings 4;  4m = members only;  4w = whole only"""
    out = []
    for word in text.split():
        number, kind, savings, constant = re.fullmatch(r'(\d+)([rmw]?)(?::(\d+))?(k?)', word).groups()
        number, savings = int(number), int(savings or (4 if kind else -1))
        if kind in ('r', 'm'):
            out += [Name(number, 4, savings, offset=o) for o in (8, 4, 0)]
        if kind in ('r', 'w'):
            out.append(Name(number, 12, savings))
        if not kind:
            out.append(Name(number, 4, savings, bool(constant)))
    return out


BASE = ('120 119 118:21k 114 113r 105 101 100r 92 87 4m 83 82r 77 73 68 67r:80 56 55r 44 43r 37 32 31r '
        '25 23 19 18r 10 9:3 7:11 6:101 5 4w 3:41 2:5 1:2')
TESTS = [        # version, first list, pieces, late names, order that the compiler made
    ('text as printed', BASE, '', '121', '2 5 1 3a 4 own 3b 8 7'),
    ('n declared before i', BASE.replace('6:101 5', '6 5:101'), '', '121', '2 5 7 3a 1 own 3b 8 4'),
    ('own declared first', BASE.replace('4m', '6m').replace('6:101 5 4w', '6w 5:101 4'), '', '121', '2 5 8 3a 1 7 3b own 4'),
    ('own declared last', BASE.replace('4m', '3m').replace('4w 3:41', '4:41 3w'), '', '121', '4 5 2 3a 8 7 3b 1 own'),
    ('case 2 in two steps', '119 118 117:21k 113 112r 104 100 99r 91 86 4m 82 81r 76 72 67 66r:80 55 54r 43 42r 36 31 30r '
     '24 19 18r 10 9:3 7:11 6:104 5 4w 3:41 2:5 1:2', '120', '121', '1 2 5 7 3a own 4 3b 8'),
    ('case 2 with its own m', '121 120 119:21k 115 114r 106 102 101r 93 88 4m 84 83r 78 74 69 68r:80 57 56r 45 44r 38 33 32r '
     '26 24 23 19 18r 10 9:3 7:11 6:101 5 4w 3:41 2:5 1:2', '', '122', '1 5 3a 4 3b own 8 7 2'),
    ('case 2 uses i for n', BASE.replace('6:101', '6:105'), '121', '122', '2 5 1 3a 4 own 3b 8 7'),
]
if __name__ == '__main__':
    for version, first, pieces, late, wanted in TESTS:
        rows = [read(x) for x in (first, pieces, late)]
        records = [x for x in slot_order(*rows) if x.size == 12]
        copies = sorted(x.number for x in records if x.number > 9)      # numbers below 10 are parameters and declared variables
        label = dict(zip(copies, '1 2 3a 3b 4 5 7 8'.split()))
        order = ' '.join(label.get(x.number, 'own') for x in records)
        print('%-22s %d names  %-24s %s' % (version, len(rows[0]), order, 'as the compiler' if order == wanted else 'DIFFERENT'))
```

Output:

```
text as printed        63 names  2 5 1 3a 4 own 3b 8 7    as the compiler
n declared before i    63 names  2 5 7 3a 1 own 3b 8 4    as the compiler
own declared first     63 names  2 5 8 3a 1 7 3b own 4    as the compiler
own declared last      63 names  4 5 2 3a 8 7 3b 1 own    as the compiler
case 2 in two steps    62 names  1 2 5 7 3a own 4 3b 8    as the compiler
case 2 with its own m  64 names  1 5 3a 4 3b own 8 7 2    as the compiler
case 2 uses i for n    63 names  2 5 1 3a 4 own 3b 8 7    as the compiler
```

Notes:

* `shell` is slow on purpose. For real work sort each chain with a stable sort ([MATHEMATICS.md, section 3](MATHEMATICS.md#3-what-one-gap-does)), or follow only the marked rows ([GPU_SEARCH.md, section 3.6](GPU_SEARCH.md#36-the-two-fast-sorts-as-programs)).
* After a variable was cut, the savings of its remaining part are smaller (here `i`: 104 or 105 in the first list, 101 in the second). The program keeps the old value; in these examples the rank does not change. For large functions read the second list from the log or calculate the savings of the pieces.
* Two members of one record stand in the same block and have the same key; the key of the last sort orders them by their offset.

---

## 14. A synthetic function to test with

*Added for the public edition.*

This function has nothing to do with the game. It was written to show the whole effect in a few lines. With the options of section 1 it gives 529 bytes and a frame of 108 bytes with nine records of 12 bytes: eight copies of `rec` from the expanded calls of `pack`, and the variable `own` [M].

```c
typedef struct { int first, second, third; } Rec;

extern int  read_value(int n);
extern int  combine(Rec r);
extern void send(int channel, int value);

static int pack(int a, int b, int c)
{
    Rec rec;
    rec.first = a;
    rec.second = b;
    rec.third = c;
    return combine(rec);
}

void demo(int key, int who)
{
    int i;
    int n;
    Rec own;
    int value;

    value = read_value(who);
    switch (key) {
    case 1:
        send(1, pack(1, value, 3));
        break;
    case 2:
        n = value / 3 + 1;
        send(n, pack(n, n + 3, n));
        break;
    case 3:
        send(3, pack(2, value + 1, 0));
        send(4, pack(who, 6, value));
        break;
    case 4:
        for (i = 0; i < value; i++)
            send(i, pack(i, value, 5));
        break;
    case 5:
        n = read_value(value) + 2;
        send(who, pack(3, n, value - n));
        break;
    case 6:
        own.first = value;
        own.second = who + 2;
        own.third = 1;
        send(6, combine(own));
        break;
    case 7:
        send(7, pack(read_value(1), 2, 4));
        break;
    case 8:
        n = value * 5 + 1;
        send(n, pack(1, 8, n));
        break;
    }
}
```

Seven versions, compiled with the historical compiler [M, 22 Dec 2026, native host]. A number stands for the copy in this case; 3a and 3b are the first and the second call in case 3. All versions have the same length and the same instructions.

| change of the text | names in the three lists | records from the top of the frame down | code |
|---|---|---|---|
| none | 63 / 63 / 64 | 2 5 1 3a 4 own 3b 8 7 | reference |
| `n` declared before `i` | 63 / 63 / 64 | 2 5 7 3a 1 own 3b 8 4 | 10 instructions with another stack offset |
| `own` declared first | 63 / 63 / 64 | 2 5 8 3a 1 7 3b own 4 | 16 with another offset |
| `own` declared last | 63 / 63 / 64 | 4 5 2 3a 8 7 3b 1 own | 19 with another offset |
| case 2: `i = value / 3; n = i + 1;` | 62 / 63 / 64 | 1 2 5 7 3a own 4 3b 8 | 26 with another offset |
| case 2 in a block with `int m;` and `m` instead of `n` | 64 / 64 / 65 | 1 5 3a 4 3b own 8 7 2 | 23 with another offset |
| case 2 with `i` instead of `n` | 63 / 64 / 65 | 2 5 1 3a 4 own 3b 8 7 | **identical** |

What it shows:

1. Exchanging two declarations is enough to change the stack order, although no variable that moved has a stack slot (`i` and `n` are in registers).
2. One value stored in two steps gives one name fewer in the first list and one piece more, and the order is completely different. This is the avalanche of [MATHEMATICS.md, section 5](MATHEMATICS.md#5-sensitivity) in a small form.
3. The last version is another text with other lists and gives the same bytes. The machine code cannot tell which of the two was written.

To repeat it with your own copy of the compiler: `wcc386 -zq -bt=nt -mf -5r -ox -fp5 -fpi87 -s -zp4 -ot -oe=20 -oa demo.c`, then disassemble `demo.obj`. When nothing is pushed, record number `k` from the top begins at `[esp + 108 - 12k]`; arguments that are already pushed add 4 bytes each.

---

## 15. The register allocator in more detail

*Added for the public edition.*

Section 6 gives the short form. What follows is enough to write the choice of the register again, if the live ranges are known (from the log or from an analysis of your own).

**Rounds.** The allocator works in rounds [S: `RegAlloc`, `AssignConflicts`]. Every round expands the instructions that still need work, calculates the savings of the ranges that have none yet, sorts all remaining ranges with the sort of section 3 (key: larger savings first, equal savings are a tie) and serves them from front to end. In `SpellCollide_` there are four rounds with 1,247, 2, 22 and 2 ranges; inside each round the savings never rise [M].

* A range with savings 0 goes to memory without a try.
* Constants with a name (CONST_TEMP) wait: a round stops at the first of them, unless it begins with one [S].
* Only the first 128 names that are used in more than one block get a bit in the sets of live names. The others have savings 0 in the first round and are served in a later one, in the order of the first list [S; M in `ExecuteCode_`, 343 different texts].

**Savings.** Every definition and every use counts what a register saves there compared with memory; this value is multiplied by the weight of the block, 20 for each level of loops with `-ot` [S: `CalcSavings`, `Weight`, `SetLoopCost`; M: a record member that is written once and read once has savings 4 in straight code and 80 in a loop]. The values depend on the kind of the operand. In this work they were always read from the log and never calculated.

**Free registers.** For the range that is served, collect: registers of all ranges that were served before and are alive at the same time; registers that an instruction inside the range destroys; registers that must not be used at all. A range that is only a copy of the other at that moment (`mov`) does not count as a neighbour [S: `NeighboursUse`].

**Choice** [S: `GiveBestReg`, `CountRegMoves`; M: log]:

```
best = none;  best_count = -1
for reg in eax, edx, ebx, ecx, esi, edi, ebp:                (1 byte: al ah dl dh bl bh cl ch, 2 bytes: ax dx bx cx si di)
    if reg is not free: continue
    if reg is the last register of a kind that an instruction inside the range still needs: continue        ("too greedy")
    count = 0
    for each instruction inside the range:
        mov name -> reg  or  mov reg -> name:                        count += size of the value in bytes      (the move disappears)
        op with name and reg as first operand and result:            count += half of the size                (one instruction instead of two)
        mov or conversion between name and a register that overlaps reg:   count += half of the size
    if count > best_count, or count == best_count and reg was already given in this function and best was not:
        best = reg;  best_count = count
if best is a register that must be saved and saves less than push and pop cost: the range goes to memory
otherwise the range gets best; from now on best counts as "already given"
```

**Test of this rule** [M, made for the public edition]. Of the 1,269 ranges that were served in text A of `SpellCollide_`, 15 found no free register at all and stayed in memory. For the other 1,254 the free registers and the counts were read from the log and the choice was predicted with the rule: right
in 1,254 of 1,254 cases, the same for text B, and in 30 of 30 for each of four versions of the function of section 14. In 627 of the 1,254 choices (text A) more than one register had the best count; there the fixed order of the registers decided. The preference for registers already given did not change a
single choice in these texts; it can matter in functions that use few registers. "Too greedy" was seen twice, "does not save as much as push and pop cost" five times.

**Forcing an order.** The most useful experiment of the whole work (section 12, rule 1) needs only a hook behind the sort of the ranges: the sorted list is a chain of `next` pointers whose head is returned in eax; the hook links equal entries in the wanted order and returns the new head. The compiler then continues normally. If the function comes out right with some order, all statements are right.

---

## 16. How to build a native host and hooks

*Added for the public edition.*

Enough to write `host.c` and `hooks.c` [private] of section 9 again. Everything was read in the image of 10.6a [M]; other versions have other addresses.

### 16.1 File format of `binw/wcc386.exe`

The file begins with a normal DOS header. The 16-bit word at file offset 8, multiplied by 16, is the offset of a second header of 32-bit values:

| value | meaning |
|---:|---|
| 0 | signature 0x4643 |
| 1 | file offset of the image |
| 2 | bytes to read |
| 3 | offset of the relocation table inside the loaded image |
| 4 | size of the memory that the image needs, the rest behind the read bytes is zero |
| 5 | offset of the entry point |

The relocation table consists of 16-bit words, in groups: number `n` of places in the group (0 ends the table); high and low word of the offset of the first place; then `n - 1` words, each the distance to the next place. The load address is added to the 32-bit value at each place.

### 16.2 Start and DOS calls

* A 32-bit Linux process (`gcc -m32`) can run the code directly: allocate readable, writable and executable memory at 0x10000000, load, relocate.
* Entry: push the code segment, then a near call, because the program returns with a far return. Registers: eax = 0x200, bx = code segment, ecx = 0, edx = address of the routine for DOS calls, edi = address of a block of seven 32-bit values: program name, command line, environment (strings that end with 0, an empty one at the end), address of a byte for the break flag, 0, 0, 0.
* The program makes its DOS calls with a far call to the routine from edx, with the registers of `int 21h`, 32-bit addresses in full registers, and expects a far return with the carry flag as error sign.
* Functions that the compiler uses: 06 print a character, 19 current drive, 1A, 2A date, 2C time, 3B change folder, 3C create, 3D open, 3E close, 3F read, 40 write (0 bytes: cut the file here), 41 delete, 42 seek, 43 attributes, 44 kind of device, 47 current folder, 48 allocate memory (bytes in ebx, address back in eax), 4C end, 4E and 4F find a file, 57 time of a file, 60 full name.
* Drive letters are removed, `\` becomes `/`, and names are searched without regard to case. A fixed date and time make the object files repeatable.

### 16.3 The detour

A hook replaces the distance of one 5-byte `call` instruction, so that it reaches a small generated routine:

```
save flags and all registers
call log_before(number of the hook, address of the saved registers)
restore registers and flags
call the original routine
save, call log_after, restore
return
```

The routines of the code generator get their arguments in eax, edx, ebx, ecx and return in eax. In the hooks of the sorts eax is the head of the list, before and after.

### 16.4 Records in memory (10.6a, offsets in bytes)

| record | fields |
|---|---|
| name | +0 next; +4 class in the low 7 bits (0 constant, 1 memory, 2 temporary or local variable, 3 register, 4 indexed); +5 type (0 to 10: u1 i1 u2 i2 u4 i4 cp pt fs fd xx); +8 size; +12 conflict, 0 = none; +16 offset inside the variable, or value of a constant; +20 symbol; +24 usage bits; +32 place in the frame; +36 number; +40 block; +42 flags (0x100 constant with a name, 0x200 8-byte floating point) |
| usage bits | 1 used in its block; 2 used in another block; 4 defined; 8 address taken; 0x10 used in memory; 0x40 has a slot; 0x80 needs a slot |
| conflict | +0 next; +8 name; +12 first block; +20 savings; +56 first and +60 last instruction; +84 state |
| instruction | +4 next; +8 live registers; +32 line of the source; +34 operation (0x4b = end of the block); +44 destroyed registers; +48 result; +56 type; +63 number of operands; +68 operands |
| block | +4 first instruction; +40 next; +80 depth of loops; +82 number; +88 number of successors; +104 successors, 16 bytes each |
| global values | 0x1008592c first block; 0x10085920 list of conflicts; 0x10085910 list of names; 0x100858e0 registers already given; 0x10085934 current function |
| register sets | eax 0x1000003, edx 0x80000c0, ebx 0x200000c, ecx 0x4000030, esi 0x10000100, edi 0x20000200, ebp 0x400, esp 0x800; al 1, ah 2, bl 4, bh 8, cl 0x10, ch 0x20, dl 0x40, dh 0x80 |

In the log of a name list, "savings" is the value at +20 of the conflict, or -1 when the name has none.

[private]: README.md#private-supporting-evidence
