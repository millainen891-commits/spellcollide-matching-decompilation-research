# The search programs for the graphics card

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)).

There were three generations of programs: complete enumeration, annealing for the registers, annealing with a soft score for the stack slots. The last one, `softn`, found the solution. All original programs are kept unchanged in the archive
(`archive/original/scratchpad/sc/gpu/`, `archive/original/scratchpad/wm_a5/`, `archive/original/scratchpad/wm_a5/a5sc/gpu/`; `verify/search/gpu/` contains byte-identical copies of the final version with a small set of helpers around it) [private].

They are not needed to build a search of this kind again: the state is described in [section 3.1](#31-state-116-bytes), one evaluation in 3.2, the moves in 3.3, the table of effects in [3.5](#35-from-a-state-to-the-lists-the-table-of-effects), the two fast sorts as programs in
[3.6](#36-the-two-fast-sorts-as-programs), penalty, start and acceptance in [3.7](#37-penalty-start-and-acceptance), the options with their final values in [section 7](#7-use). Sections 3.5 to 3.7 were added for the public edition.

| | |
|---|---|
| cards | NVIDIA RTX 3090 (24 GB) for the original search, RTX 3060 (12 GB) for control runs and the repetition |
| driver, compiler | 620.85.02; CUDA 13.5, `nvcc` V13.5.79; host compiler gcc 16.2.1 |
| build [private] | `nvcc -O3 -std=c++17 -arch=sm_86 -w -Xcompiler -march=native -o softn softn.cu` |
| memory needed | about 300 MB on the card [M] |
| random numbers | xorshift64 (shifts 13, 7, 17), one state for each chain, started from the key `seed`; repetition on another card model gave the same 40 solutions [M] |

---

## 1. Generation 1: complete enumeration (22 Dec, 03:37 to 12:42)

Idea: for a small family of texts compute *every* order of the declarations and *every* sum of offsets, and compare the order of the 20 objects with the original.

```
on the processor, for each configuration (division of the values among the variables, parked values, ...):
    build list 1, do the first two sorts exactly for all needed cases
    write bit masks: which columns are already occupied by dice, result, message in the last passes
on the card, for all orders of up to 10 variables x all vectors of offsets:
    places of the 19 copies = base + offsets of the pieces in front of them
    do the last passes of the last sort only for the 19 copies
    stop as soon as one name cannot reach its place any more
```

| program [private] | time | what was new |
|---|---|---|
| `sc3.cu`, `sc4.cu`, `sc5.cu` with `mk*.py` | 03:49 - 06:13 | first kernels: last sort on the card, orders x offsets |
| `sc6` - `sc9` | 09:08 - 09:49 | many texts at once; exact places of `dice`, `result`, `message` for each arrangement |
| `sc10`, `sc11` | 09:58 - 10:39 | thousands of small jobs in one binary stream, all three sorts exact |
| `sc12`, `sc12x`, `sc12t` | 12:02 - 12:30 | each value on its own inside or outside its case |

**Amount** [M, 23 retained logs [private]]: 5.3 x 10^13 comparisons, the largest single runs 2.6 x 10^13 (`q1`), 7.8 x 10^12 (`e2`), 5.2 x 10^12 (`run_f1`), 4.9 x 10^12 (`w1`), 3.1 x 10^12 (`w2`); up to 7.3 x 10^9 comparisons per second. **No solution for the original order.** In runs with a hidden known answer the programs did
find it (`t14`: 38 hits).

Why it had to fail [R]: (1) several of the models behind these runs were still wrong ([FAILED_APPROACHES.md, section 3](FAILED_APPROACHES.md#3-wrong-models-of-the-compiler)), so part of the runs is void; (2) even with a right model the chance of an accidental hit is `5 x 10^13 / 2.4 x 10^18 = 2 x 10^-5`; a hit was possible only if the original text belonged to the
family. Enumeration is the right tool when the family is small and certainly contains the original. Here it was neither.

---

## 2. Generation 2: annealing for the registers (05:41 to 08:10)

`gann.cu`, `gann2.cu` [private]: annealing over the wordings of all parts of the function with the list of the register allocator as target; `jann.cu`, `jann2.cu` [private]: the same together with the slot order. Energy: weighted number of violated orders between names. They led to the family of texts with the right registers
(`u1.c` [private], 07:58), but the decisive steps there were made with real compiles of thousands of single changes on the processor [T].

---

## 3. Generation 3: soft score and population annealing (12:41 to 18:30)

| program [private] | time | what was new |
|---|---|---|
| `soft.h`, `climb.cpp`, `softk.cu` | 12:41 - 12:51 | soft score instead of the number of right names |
| `softh.cu`, `softh2` ... `softh7` | 13:26 - 15:53 | order of the declarations is part of the state; places of `dice`, `result`, `message`; merged variables; register rule |
| `softm.cu` | 16:00 - 17:18 | up to eight value variables; values also in `i`, `rank`, `count` |
| `softn.cu` with `softnk.h` | 18:06 - 18:12 | new exchange moves, penalty for unnatural texts, fixed wordings, groups of chains |
| `walk20.cu`, `polish.cu` | 18:11 - 18:30 | collect all solutions around one solution; all combinations of up to three changes around near solutions |

### 3.1 State (116 bytes)

| bytes | content |
|---|---|
| 0 - 33 | home of each of the 34 values: 0 - 7 value variable, 8 `i`, 9 `rank`, 10 `count`, 11 variable inside the case |
| 40 - 43 | which of the 21 expressions are parked |
| 44 - 75 | the variable of each parked expression |
| 76 | where the loop variables are declared (9 forms) |
| 77 | wording of the cases 93, 98, 102 (64) |
| 92 - 94 | with which variable `level`, `skill`, `code` are merged |
| 96 - 112 | order of the 17 declarations |
| 114 - 115 | variables with an initial value that is never used |

Order of the 34 values: `37 39 55 56 57 64 70 73 89 95 54 74 91 49 92 2 7 20 42 72 90 96 53 59 1001 1022 1015 1029 10 29 61 1016 1018 104`.
Order of the 21 expressions: `h2 h7 c12a c12b q d5_54 d5_74 d5_91 pw1001 pw1015 pw1029 pw1022 p58 p63 who2 t104a t104b t104c e5_54 e5_74 e5_91`. The table `soft.tab` [private] holds, for each value, wording and form, the measured change of the lists. It was learned from real compiles ([section 3.5](#35-from-a-state-to-the-lists-the-table-of-effects)).

### 3.2 One evaluation

```
prepare(state):
    N, places of all rows that wait for a register  <- sums of the entries of soft.tab
    reject if N or the number of pieces is not the prescribed one, or the register rule is broken
    first sort on bit sets                          -> rank of each of the 19 copies among the rows of equal savings   (sort1.h)
for the order of the declarations itself (weight 3) and all orders with two variables exchanged (weight 1):
    second sort: put the bit strings of the pieces together, count bits                                                (drawo)
    last sort of the 22 large objects                                                                                  (rank3; slow3 as exact fallback)
    k = number of the 20 names at the wanted place;  s_i += weight for each right name;  J += weight * exp(1.5 (k - 20))
score = 0.5 * sum log((s_i + 0.15) / (W + 1)) + 0.5 * log(J / W) - pen * cost(state)
```

(`sort1.h`, `drawo`, `rank3`, `slow3` [private]: names of a file and of routines; both fast sorts are written out in [section 3.6](#36-the-two-fast-sorts-as-programs).)

With up to six variables all exchanges of two are tried (at most 16 orders), with more variables only neighbours. The first sort is kept in a cache when a move changes only the order of the declarations.

**Bit-parallel sort** (`sort1.h` [private]). By the projection lemma ([MATHEMATICS.md, section 3](MATHEMATICS.md#3-what-one-gap-does)) the first sort only has to follow the rows that wait for a register. They are kept as two bit sets over about 1,300 places: H (savings above 4) and M (savings 4). For a large gap `g` one pass is a column-wise counting of `g` columns with 64 columns at a time: level sets
`h[l]` = "columns that contain more than l rows of H". For a small gap the columns are counted with bit masks and `popcount`. The 19 places of the copies are moved by the same counts. 23 words of 64 bits replace 1,296 list entries.

### 3.3 Moves

| share | move |
|---:|---|
| 27 % | exchange the homes of two values |
| 22 % | move a value into its case or out of it, together with a second one |
| 15 % | give one value another variable |
| 9 % | exchange two declarations |
| 9 % | shift a declaration by one place |
| 8 % | exchange with `dice`, `result`, `message` in the declarations |
| 5 % | change the merging of `level`, `code` |
| 2.5 % | exchange two random declarations |
| 2 % + 2 % | flag "inside" of one value; a whole group of similar cases |
| 1.4 % | unused initial value |
| 0.7 % | wording, loop form |

In a quarter of the steps a second move is made at once. The first two moves were added at 18:06. Before, only 2 of 12 hidden problems were solved with three value variables, afterwards 11 of 12 [T]. Reason: these moves keep the number of names (`N`), so they do not trigger the avalanche.

### 3.4 Population annealing

```
R = 16,384 chains in G = 16 groups;  T from 4 to 0.6, geometrically over the launches
repeat for each launch:
    each chain: 25 Metropolis steps on the card
    each group: weights w_i = exp((score_i - max) * (1/T_next - 1/T)); draw 1,024 chains anew with systematic resampling (one random number)
    states with at least `hitmin` right names that would be lost are written down
```

### 3.5 From a state to the lists: the table of effects

*Added for the public edition.*

The search never calls the compiler, because every choice was measured once and the effects are added.

**Measuring** (once for a function):

1. Take one text whose instructions are right (base text). Compile it and keep the first list, the pieces in front of the second list and the number of late names.
2. Make every single change of a fixed set of kinds (22 kinds here: value into another variable, value into a variable of its case, part of an expression stored first, `?:` against `if`, prefix against postfix, ending written twice, ...). Compile each one. Keep the changes that leave the instructions as they are.
3. Compare the first list with that of the base text line by line. All numbers of names behind a change are shifted, so compare size, savings and role, not the number. The result is a set of pairs *(place, change of the number of names)* and a change of the pieces.
4. Changes with the same result are one entry of the table. (11,093 compiles gave 1,691 neutral changes and 218 different results [M].)

**Adding.** Count places from the *end* of the list, the oldest name is 0, because new names are put in front:

```
change[p] = 0 for every place p
for each choice of the state that differs from the base text:
    for each (place, amount) in its entry:   change[place] += amount
d = change of the number of variables that are declared for the whole function      (they are the oldest names)
new place of a row = old place + d + sum of change[p] for all p <= old place
N                  = N of the base text + d + sum of all changes
```

**Pieces.** For each variable go through its uses from the highest case down. The first one keeps the name and the place of the variable. Every further one in which the value is used at least twice gives one bit: 1 = heavy (savings above 4), 0 = light (savings 4). A start value that is never used turns the first one into a piece too. The bit strings of the variables, put
together in the order of the declarations, are the front of the second list. An exchange of two declarations exchanges two strings and costs almost nothing.

**Example** with the function in [COMPILER_MODEL.md, section 14](COMPILER_MODEL.md#14-a-synthetic-function-to-test-with), 63 names in the base text [M]:

| choice for case 2 | first list | pieces |
|---|---|---|
| `n = value / 3 + 1;` (base text) | - | - |
| the same with its own variable `m` | one name more at place 14 | - |
| in two steps through `i` | one name fewer at place 14 | one more, for `i` |
| `i` instead of `n` | - | one more, for `i` |

The three objects `own`, `result`, `message` or `dice` of a function, which are declared variables without a register, do not belong to the marked rows of the first two sorts. Their places are calculated separately: they stand among the names that do not wait for a register, in falling order of their numbers, behind them only the parameters and the
constants.

**Check.** The assumption that effects can be added is wrong for some pairs of changes. Compile 60 random states for real before the table is used, and repeat this after every change of the base text ([FAILED_APPROACHES.md, section 3](FAILED_APPROACHES.md#3-wrong-models-of-the-compiler)).

### 3.6 The two fast sorts as programs

*Added for the public edition.*

Two short programs for the ideas of [MATHEMATICS.md, section 3](MATHEMATICS.md#3-what-one-gap-does). `gaps` is the function of [COMPILER_MODEL.md, section 13](COMPILER_MODEL.md#13-reference-implementation); `bit_count` needs Python 3.10. Both were compared with the recorded lists of three exact texts (the 20 or 22 large objects in the last sort, the 80 rows with savings 4 in the first one: all places right) and `bit_pass` also
with the plain sort on 200 random lists: no difference [M, 22 Dec 2026].

```python
def follow_marked(n, rows):
    """Last sort with the large objects only. rows = [(place, size), ...]; the other n - len(rows) entries are smaller.
    Returns the final places. The other entries are never looked at."""
    place = [p for p, _ in rows]
    for g in gaps(n):
        for r in range(g):
            chain = sorted((i for i in range(len(rows)) if place[i] % g == r), key=lambda i: (rows[i][1], place[i]))
            length = (n - r + g - 1) // g               # number of places in this chain
            for k, i in enumerate(chain):
                place[i] = r + g * (length - len(chain) + k)
    return place


def bit_pass(g, n, heavy, tied, follow):
    """One gap of the first sort. Bit p of a number stands for place p, counted from the front of the list.
    heavy = rows with savings above the tie, tied = rows of the tie, follow = places of some rows of the tie."""
    comb = sum(1 << i for i in range(0, n, g))
    new_heavy = new_tied = 0
    where = {}
    for r in range(g):
        column = comb << r & (1 << n) - 1
        h, t = (heavy & column).bit_count(), (tied & column).bit_count()
        new_heavy |= sum(1 << r + g * k for k in range(h))
        new_tied |= sum(1 << r + g * k for k in range(h, h + t))
        for p in follow:
            if p % g == r:
                where[p] = r + g * (h + (tied & column & (1 << p) - 1).bit_count())
    return new_heavy, new_tied, [where[p] for p in follow]
```

On the card the inner loop is replaced by two ways of counting:

```
small gap (below 16):  one mask for each column r with a bit at r, r+g, r+2g, ...;  number of rows = popcount(set & mask)

large gap:             64 columns at once. h[l] = columns that contain more than l rows of H
    for each line k of the table (places k*g to k*g + g - 1):
        carry = bits of H in this line
        for l = 0, 1, 2, ... while carry is not 0:
            next = h[l] & carry;   h[l] = h[l] | carry;   carry = next
    the same goes on with the bits of M:  t[l] = columns that contain more than l rows of H or M
    new H: place l*g + r is set if column r is in h[l];      new M: if it is in t[l] and not in h[l]

place of a followed row p = k*g + r:    r + g * (rows of H in column r  +  rows of M in column r in front of p)
```

Counted from the end of the list as in the search program, "in front" and "behind" change their roles; the rules stay the same.

### 3.7 Penalty, start and acceptance

*Added for the public edition.*

**Penalty** `cost(x)`, all weights chosen by hand [M: read in the final program]:

| what is counted | weight |
|---|---:|
| wording of the cases 93, 98, 102 other than the three most regular ones | 1 |
| value of a group of similar cases that is not in the most frequent variable of this group | 1 each |
| value variable in use beyond the first | 1 each |
| `i`, `rank` or `count` that also holds other values | 1 each |
| group of similar parked expressions with at least one parked | 1, and 0.7 for each member that differs from the majority or uses another variable |
| other parked expression | 1 each |
| `level`, `skill` or `code` sharing a variable | 1.5 each |
| loop variables not in the plain form | 1 (0.5 for two of the eight other forms) |
| start value that is never used | 0.5 each |

The sum is multiplied by `pen` = 0.3 in the score.

**Start.** Every chain draws random states until one is possible, at most 300 times.

**Step.** One move, with probability 0.25 a second one directly behind it. The state is refused if two values that are alive at the same time share a variable, if the length or the number of pieces is not the prescribed one, or if the register rule is broken. Otherwise it is accepted if its score is not lower, or with probability `exp((new - old) / T)`. The
state with the highest score and the state with the most right names are remembered separately.

**Resampling** of one group of `n` chains: `w_i = exp((score_i - best score) * (1/T_next - 1/T))`, one random number `u` between 0 and 1; chain `i` is copied as often as numbers `j + u` (`j = 0 ... n-1`) fall into its part of the interval `0 ... n`, where the parts are proportional to `w_i`.

---

## 4. Tests of the search program

* **Against the slow version.** Every reported state is evaluated again by a plain version on the processor [T]. The converter and the replay of the private archive check them once more with other code [M].
* **Hidden problems.** A random state of the family is chosen, its order becomes the target. With the final moves 11 of 12 such problems were solved in 3.5 s each; with a wrong prescribed length 0 of 24 [T]. *These problems are easier than the original* (0 hits in about 1,150 short runs), so this is a test of the program, not a forecast.
* **Score against truth.** Correlation of the score in the model with the score from real compiles 0.963 [T].
* **Real compiles near the solutions** (`experiments/model_check` [private]): the predicted length of the first list was right in 688 of 688 recorded solutions and near states, the predicted order in 447 (65 %). Main reason: the model assumes 38 names made during register allocation; with that number 440 of 522 orders were right (84 %), with 39 to 42 only 7 of 166. Of 161 states that the model calls complete, 93 (58 %) really have the wanted order [M].

---

## 5. How long to cool

All with the same options and about the same computing time, RTX 3090, 22 Dec 18:14 to 18:17 [M]. Entries: best number of right names : number of runs or groups.

| launches x runs | groups | result | seconds |
|---|---:|---|---:|
| 20 x 20 | 1 | 15:14 16:5 17:1 | 25.8 |
| 20 x 20 | 4 | 14:2 15:6 16:11 17:1 | 25.9 |
| 40 x 10 | 4 | 15:3 16:4 17:2 18:1 | 22.3 |
| 80 x 5 | 4 | 17:2 18:3 | 21.3 |
| 80 x 5 | 1 | 16:2 17:2 18:1 | 22.1 |
| 160 x 3 | 8 | 18:3 | 26.4 |
| 160 x 3 | 32 | 18:3 | 25.1 |
| 320 x 1 | 16 | 17:7 18:8 **20:1** | 17.8 |

![Length of the cooling](figures/cooling.svg)

Before this test about 1,460 short runs (20 to 30 launches) had been made with the hints of the networks: one complete order in the first 312, none in the following 1,150 [T]. After it, runs with 320 launches gave a complete order in 13 of 192 groups [M]. **The same program with the same options failed or
succeeded depending on the length of the cooling alone.** Many short runs do not replace a long one, because the acceptance of the last temperatures has no time to repair the last names.

Speed [M]: 320 launches x 25 steps x 16,384 chains = 131 million steps in 17.8 s = **7.4 million steps per second** (RTX 3090); 262 million steps in 71 s = 3.7 million per second (RTX 3060). One step evaluates up to 16 orders.

---

## 6. Runs with solutions

| log [private] | options that differ | groups with a complete order |
|---|---|---|
| `lg1` | length 1296, 38 pieces, six wordings, 1029 inside; 320 launches, seeds 2710 - 2760 | 1, 3, 3, 2, 2, 2 of 32 (13 of 192), 142 solutions |
| `gn.log`, family 1 | the same, 640 launches | 1, 3, 4 of 16 |
| `gn.log`, family 2 | number of pieces free, wordings 63 14 62 | 0, 1, 0 of 16 |
| `gn.log`, families 3, 4 | two variables; own `level` and `code`, length free | 0 of 32 each |
| `cl.log`, `f0.3` | own `level` and `code`, length free, wordings 63 and 14 | 1 of 16 (length 1,306); 0 in fifteen other runs with similar or stricter limits |
| repetition, seed 3005 | RTX 3060, 640 launches | 3 of 16 at 20, 40 solutions printed |
| control runs | see [NEURAL_NETWORK.md, section 8](NEURAL_NETWORK.md#8-did-it-help) | |

A solution of the model is not yet a byte-exact text. The way from 31 solutions of the first long runs [M, `lg1` [private]]:

```
31 complete orders in the model (38 late names)
16 have the wanted order in a real compile                       (statem.py)
 0 have all registers right at once
12 neutral wordings of a solution with one wrong register pair   (seeds.py)
 7 of 12 are byte-exact, first exact1.c at 18:19:42
```

(`statem.py` turns a state into C text, compiles it and compares; `seeds.py` does the same for twelve equivalent wordings of one state; both [private].)

`walk20` [private] started from one solution and followed all neighbours that keep the complete order: 269,287 different solutions in 90 s [M]. Among them natural ones were chosen; that led to the second text `exact2p.c` [private] (18:34).

---

## 7. Use

The programs of this section are private. The command lines and options are kept, because together with section 3 they describe the runs completely.

### 7.1 Repeat the search

```
cd verify
search/repeat.sh 3005        # build, search (71 s on an RTX 3060), texts, real compiles, comparison
```

or by hand:

```
softn soft.tab real seed=3005 chains=16384 stop=99999 hitmin=18 lv=1 show=40 runs=1 launches=640 isl=16 \
      nv=3 xv=7 te=3 mg=9 fixlv=0 pen=0.3 fixn=1296 fixp=38 sty=60,54,61,53,37,38 fix=1029:in > out.txt
python3 state_to_text.py ...   python3 try_texts.py ...
```

Output: `HIT 20 | N 1296 cost .. | text #116 bytes in hexadecimal`, `near 18 | ...`, `islands 17:7 18:8 20:1` (best number of each group), `scan ...` (summary).

| key | meaning | final value |
|---|---|---|
| `seed`, `runs` | start value, number of runs | 3005, 1 |
| `chains`, `isl`, `launches`, `steps` | chains, groups, temperature steps, steps at each temperature | 16384, 16, 640 (320), 25 |
| `T0`, `T1` | temperatures | 4, 0.6 |
| `nv`, `xv` | value variables; which of `i` (1), `rank` (2), `count` (4) may hold values | 3, 7 |
| `te`, `tex`, `teo` | parked expressions allowed; excluded; only these | 3, `p58,p63`, - |
| `mg`, `ms` | merged variables | 9, 0 |
| `lv`, `fixlv`, `sty` | loop forms; wordings | 1, 0, six numbers |
| `fixn`, `fixp`, `nq` | length, pieces, late names | 1296, 38, 38 |
| `fix` | fixed values, for example `1029:in` | `1029:in` |
| `pen`, `w..` | weight of the penalty and of its parts | 0.3 |
| `wm`, `wj`, `beta`, `w0` | constants of the score | 0.5, 0.5, 1.5, 3 |
| `reg` | register rule | 1 |
| `hitmin`, `show`, `stop` | smallest number of right names that is recorded; lines printed; end after so many hits | 18, 40, 99999 |
| mode `hidden`, `hs`, `fn` | hidden problem as a test of strength | - |

### 7.2 Other original programs

```
enum soft.tab reg=0 < states        all orders of the declarations of a text
polish soft.tab < near              all combinations of up to three changes
walk20 soft.tab < hit               all solutions reachable from a solution
softpm soft.tab < states            what the model predicts for a state
statem.py file [prefix]             state -> C text -> real compile -> comparison
seeds.py file 0,1,2 12              twelve neutral wordings of the solutions 0, 1, 2
```

`archive/workspace.py` [private] builds a folder in which they run without changes.

---

## 8. Lessons

1. First a model that is right in 60 of 60 random real compiles, then the search. Every search with an unverified model had to be thrown away.
2. Test the search with a hidden answer before believing a negative result.
3. A score needs a slope. "Number of right names" has none here; the average over neighbouring orders has.
4. Moves that keep the number of names are worth more than any amount of computing time.
5. Cool one population for a long time instead of many for a short time; divide it into groups to get independent samples.
6. Write down all solutions, not only the first. The next stage (registers, natural wording) needs a choice.
7. Verify with the real compiler. About six of ten solutions of the model have the wanted order there, and few of these also have all registers right. A search must deliver many solutions, not one.

[private]: README.md#private-supporting-evidence
