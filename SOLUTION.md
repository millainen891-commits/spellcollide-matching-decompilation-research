# The solution

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)).

`SpellCollide_` (address 0x004b7bc0, 12,269 bytes, module `d6\work\combat.c`, drive letter omitted) is reproduced byte for byte by Watcom C 10.6a with the options `-zq -bt=nt -mf -5r -ox -fp5 -fpi87 -s -zp4 -ot -oe=20 -oa` from two different main texts and from sixteen further ones [M].

| | file [private] | SHA-256 of the function text |
|---|---|---|
| **A** | `verify/sources/A_landed/actor/combat.c`, function alone in `verify/sources/functions/A_landed.c` | `171d0342...` |
| **B** | `verify/sources/B_exact2p/actor/combat.c`, function alone in `verify/sources/functions/B_exact2p.c` | `7554ef54...` |
| more | `verify/sources/more_exact/*.c` | `verify/reference/sources.sha256` |

SHA-256 of the 12,269 bytes: `e4fc55bb0dc1b6afd6f1c7837dcef39623708933962591ba6349d2cea5fe6805`.

The complete texts are reconstructed source of a commercial game and are not part of this edition. This document describes what had to be changed and why; it quotes single statements and short fragments only.

---

## 1. Milestones

Measured again for the private archive with the independent verifier (`verify/milestones/measure.py` [private]) [M]. The original has 3,225 instructions.

| text [private] | time (22 Dec) | size | different bytes | equal instructions | only stack offset differs | register or constant differs | other instruction |
|---|---|---:|---:|---:|---:|---:|---:|
| `1_before_live.c`, text of the project since 19 Dec | 00:28 | 12,263 | - | 3,025 | 35 | 146 | 37 |
| `4_b6.c`, statements right | 01:30 | 12,277 | - | 2,956 | 133 | 125 | 24 |
| `5_registers_right_u1.c` | 07:58 | 12,269 | 182 | 3,043 | **182** | 0 | 0 |
| `6_slots_right_hitA.c` | 17:38 | 12,265 | - | 3,197 | 0 | 25 | 3 |
| `7_h1_10.c` | 18:19:00 | 12,269 | 29 | 3,211 | 0 | 14 | 0 |
| `8_exact1.c` | 18:19:42 | 12,269 | **0** | 3,225 | 0 | 0 | 0 |
| `9_A_landed.c` (8 with other names) | 18:22 | 12,269 | **0** | 3,225 | 0 | 0 | 0 |
| `10_B_exact2p.c` | 18:34:24 | 12,269 | **0** | 3,225 | 0 | 0 | 0 |

`4_b6.c` [private] looks worse than the text before in some columns, because right statements with a wrong number of temporaries displace more registers and slots. That its statements are right was shown in another way: when the order in which the register allocator serves the names was forced to the order of the original,
all 119 parts of the function became equal and only slots remained [T, 01:45].

---

## 2. Stage 1: the statements

Eight kinds of corrections, found by comparing case by case (complete difference: `diffs/1_to_4_statements.diff` [private]):

| case | before | after |
|---|---|---|
| 104 | `dice.count = dice.sides = dice.bonus = 0;` | three separate statements |
| 1007 | `member = gPartyI[i]; if (target != member && ...` | `gPartyI[i]` written out each time |
| 93, 98, 102 | `count = 1 + (rank < 3);` | `count = rank < 3 ? 2 : 1;` and `i = skill;` behind it |
| 99 and last case | `NetMsg_COMBMSG(0, message, 1000, 15);` | the small function `CombatMessage(0, message, 1000, 15);`, which the compiler expands |
| 6 | value directly in `+=` | through a variable |
| 61 | bonus alone in the variable | complete value in the variable |
| 1010 | one condition with `&&`, `message[0] = 0` outside | two nested conditions, `message[0] = 0` inside the first |
| 1010 | order of the statements | as in the machine code |

---

## 3. Stage 2: the registers

The register allocator sorts all values by savings with the same unstable sort. The right registers appeared when all cases followed **one uniform habit** (complete difference: `diffs/4_to_5_registers.diff` [private]):

* every result of `FocusValue` goes through a variable: `amount = FocusValue(caster, 300000); AddEnchant(target, 11, 4, amount);`
* a dice roll is written inside the call: `amount = FocusValue(caster, DamageDice(1, 6, 3));`
* the common part of an argument comes first: `amount = level / 3 + 1; SpellDamage(target, DamageDice(amount, amount + 3, amount), ...);`
* the upper limit in the cases 93, 98 and 102 is written as a choice: `else count = summonALimit[rank] < count ? summonALimit[rank] : count;` instead of `else if (count > ...) count = ...;`
* `rank--` and `i--` instead of `--rank` and `--i` in the same cases, and `i = FocusValue(caster, 2) - 2; amount = skill + 1 + i;` in case 61,
* each variable has its own declaration line,
* in the cases 1020 and 1037 the last branch is written twice (nested `if` with `else` each time). The compiler joins the two copies again, so the code does not change, but about ten more temporaries exist while the sorts run.

After this stage every instruction and every register was right, and 182 instructions differed only in the stack offset. All 182 belong to the order of the 19 dice records.

---

## 4. Stage 3: the stack slots

The three ingredients named in the task: **variable sharing, order of the declarations, order of statements** (complete difference: `diffs/5_to_8_slots.diff` [private]).

### 4.1 Declarations

```c
/* before (u1) */                      /* A */                  /* B */
char message[256], result[256];        int i;                   int i;
Dice dice;                             int amount;              int value;
int skill;                             int level;               Dice dice;
int amount;                            int skill;               int level;
int count;                             Dice dice;               int power;
int level;                             int value;               int n;
int rank;                              char result[256];        char message[256];
int code;                              int n;                   int skill;
int i;                                 char message[256];       char result[256];
```

`message` must get offset 0 (its address then needs a shorter instruction). Otherwise the common end of the cases 93, 98 and 102 becomes longer than 20 bytes; the compiler then jumps to one copy instead of keeping three, and 64 instructions are missing [M].

### 4.2 Sharing of variables

| | before | A | B |
|---|---|---|---|
| level of the caster | `level` | `level`, shared with the rank of the summoned monster and five parked values | `level` alone |
| number of the spell | `code` | `n`, shared with the number of summoned monsters | `n`, the same |
| 2 39 42 53 54 56 57 59 64 7 72 73 95 96 20 1022 1029 | `amount` (54: `duration`) | 17 values in a variable `v` inside the case | 2 20 53 56 57 59: `amount` inside the case; 39 42 64 72 73 95 96: `power`; 7 54 1022 1029: `value` |
| 10 29 | `amount` | `i` | `i` |
| 89, 1001, 61 | `amount` | `i` | 89: `power`; 1001 61: `value` |
| 49 92 74 | `success`, `duration` inside the case | `value` | `amount` inside the case |
| 55 70 | `amount` | `value` | `power` |
| 1015 1016 1018 | `amount` | `value` | `value` |
| 37 90 91 104 | `amount` (91: `duration`) | `amount` | 37: `power`; 90 104: `amount` inside the case; 91: `value` |
| parked values | one (61) | twelve | six (12 54 61 74 91 104) |

Each choice changes the number of names in the first list by one or the number of pieces in the second list by one ([COMPILER_MODEL.md, section 5](COMPILER_MODEL.md#5-what-decides-the-length-and-the-places), [MATHEMATICS.md, section 6](MATHEMATICS.md#6-the-length-of-the-first-list)).

### 4.3 Order of statements and parked values

```c
/* case 2, before */                                   /* case 2, A */
if (OKHasTrait(caster, 32))                            if (OKHasTrait(caster, 32)) {
    amount += amount / 4 + Random(amount / 4);             amount = v / 4 + Random(v / 4);
                                                           v += amount;
                                                       }

/* case 1015, before */                                /* case 1015, A */
amount = level / 3 + 1;                                n = level / 3;
                                                       value = n + 1;

/* cases 93, 98, 102 */
count = limit[rank] < count ? limit[rank] : count;     else if (n > limit[level]) n = limit[level];       /* one of the three */
```

### 4.4 The last line

The first text with the complete original stack order (`7_h1_10.c` [private]) had 29 wrong bytes in case 49: two equally good registers were exchanged. Moving one free statement made it exact (`diffs/7_to_8_last_line.diff` [private], here with neutral names):

```diff
-    flag[target] = 1;
     home[target].x = unit[target].position[0];
     home[target].y = unit[target].position[1];
     home[target].z = unit[target].position[2];
+    flag[target] = 1;
```

---

## 5. Why it works: the trace of the last sort

Replay of the compiler's own lists for text A, from `verify/model/replay.py` [private] [M]. First list 1,296 names, second 1,332, last 1,370. `*` = already at its final place.

```
start    1001a 1022a 53 42a 42b 7 90 1001b 1015 1029 1016 1018 2 1005 72 20 96 59 1022b dice result message
gap 685  the same
gap 343  the same
gap 171  the same
gap  86  90 1001b 1015 1029 1016* 1018 2 1005* 72 20 96 59 1022b dice result message 1001a 1022a 53 42a 42b 7
gap  43  1015 1005 20 90* 1001b 96 59 1022b dice 1029 1016 1018 result message 1001a 1022a 53 2 42a 42b 72 7
gap  22  90 96* 1022b 1015 1005 1029 1016 20 result message 1001b 1001a 1022a 53 2 59 42a* 42b dice* 72 7 1018
gap  11  96 90 1022b 1016 2 1001a* 1015* 1005* 1029* 1022a* 20* result 53* message 59* 1001b* 42a* 42b dice* 72 7 1018
gap   6  96 1022b 2* 90* 1016* 1001a* 1015* 1005* 1029* 1022a* 20* 42b* 53* 72* 59* 1001b* 42a* result dice* message 7 1018
gap   3  96 1022b 2* 90* 1016* 1001a* 1015* 1005* 1029* 1022a* 20* 42b* 53* 72* 59* 1001b* 42a* 7* dice* message result* 1018
gap   2  1022b* 96* 2* 90* 1016* 1001a* 1015* 1005* 1029* 1022a* 20* 42b* 53* 72* 59* 1001b* 42a* 7* dice* 1018* result* message*
gap   1  the same
```

![The last sort, gap by gap](figures/last_sort.svg)

The 22 objects are equal or smaller only by size; everything else in the list is in a register or smaller. In each step the list is divided into chains, the large objects sink to the end of each chain, and those of equal size keep their order inside the chain. Which chain an object
belongs to depends on its place modulo the gap. One name more in front of it moves it into another chain. The order of the original appears only if 20 places fit in all eleven steps.

---

## 6. Is each change necessary?

Each difference between `5_registers_right_u1.c` and `8_exact1.c` [private] was taken back alone, and the text was compiled [M, `archive/original/later_additions/agent_a5/work/handover/tests/takeback_exact1.txt` [private]].

* **None of the 49 texts stayed exact.** Costs between 15 and 9,872 (1 for each wrong stack offset, 5 for each wrong register, 40 to 100 for each wrong instruction).
* **None of the changes is necessary in itself.** Text B writes 28 of the 33 cases of this table differently.
* 335 single changes of A's text (value into another variable, parked value added or removed, two declarations exchanged): 9 stay exact, 186 keep the registers and lose the slot order, 140 lose both. For B's text (282 changes): 15, 125, 142.

So the text is a point in a large, thin set: many solutions, but almost every single step leads out of the set.

---

## 7. The two texts compared

| | A | B |
|---|---|---|
| how it was found | first solution of the long annealing run, then neutral wordings | natural-looking member among 269,287 solutions found by a walk |
| names in the first / second / last list | 1,296 / 1,332 / 1,370 | 1,296 / 1,332 / 1,370 |
| pieces of split variables | 38 | 38 |
| wording of 93, 98, 102 | number 60 | number 60 |
| rows of the first list with equal key at the same place | 1,155 of 1,296 | |
| rows of the last list at the same place | 1,215 of 1,370 | |
| order of the 22 objects in front of the last sort | different | different |
| order behind it | **the same** | **the same** |
| machine code | **the same** | **the same** |
| oddities in the text | `level` also holds the rank of the monster and parked values; `n = level / 3; value = n + 1;` | `power = skill / 2; dice.sides = power + 3;` in case 12; bonus of 54, 74, 91 through a variable; `i = FocusValue(caster, 2) - 2; value = skill + 1 + i;` in case 61 |

The complete difference (`verify/milestones/diffs/9_to_10_A_to_B.diff` [private]) covers 42 cases and the declarations.

Text A was taken into the project, because it was the first one that had passed all checks of the project; B reads more like a text that a person would write. Both are equally correct as a reconstruction of the machine code. Neither can be called the original text ([PROVENANCE.md, section 4](PROVENANCE.md#4-what-is-known-about-the-original-source)).

**More solutions.** Sixteen further texts are in `verify/sources/more_exact/` [private]. Together the 18 texts have 6 different orders in front of the last sort. Five have only 27 pieces and lists of 1,296, 1,321 and 1,359 names.

---

## 8. Check

The check is made by a private script. What it does, step by step, is in [REPRODUCIBILITY.md, section 2](REPRODUCIBILITY.md#2-level-1-and-2-verification); how the comparison works is in [section 10](REPRODUCIBILITY.md#10-how-the-comparison-works) there.

```
cd verify
./verify.sh               # about 40 s: reference, both texts under Wine and natively, negative control, 16 further texts, replay of the sorts
./verify.sh --search      # in addition the search on a CUDA card
```

The control in `verify/controls/swapped_declarations` [private] is text A with two declarations exchanged; it must differ (36 bytes) and does [M].

[private]: README.md#private-supporting-evidence
