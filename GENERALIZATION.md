# Using the methods elsewhere

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)).

This file is for someone who has another function, another program or another compiler, and wants to know which parts of this work can be reused, in which order, and when it is worth the effort.

---

## 1. When is it worth it?

Use the cheap methods first. The order below is the order of cost.

| state of your text | method | effort |
|---|---|---|
| wrong instructions | compare statement by statement with the machine code; look at functions of the same author that already match | hours |
| instructions right, some registers wrong | try both orders of operands, variable or direct expression, `if` or `?:`; read which rule decides the tie | minutes to hours |
| only stack slots wrong, few objects | search over the orders of the declarations with a replay of the sort (tens of thousands per second and core) | minutes |
| the same, but no order fits | the *number* or the *identity* of names is wrong: insert virtual names into the list and see where the order becomes possible | an hour |
| 10 or more equal objects out of order in a function with more than 1,000 names | the full method of these documents: exact model, learned table of effects, annealing | a day |

The last line describes `SpellCollide_`. In the same project the search part was needed for two of about 4,400 functions. The second one, `ExecuteCode_` with 11,106 bytes, was solved on the same evening (section 2.1).

A quick test decides between "statements wrong" and "only order wrong": **force the order of service in the compiler** (section 3, step 3). If the function becomes equal, all statements are right.

---

## 2. Findings that moved between functions

Three functions with the same kind of problem were worked on in parallel. Times are local, 22 Dec 2026.

| from | finding | time | use in `SpellCollide_` |
|---|---|---|---|
| `Part_Draw_` (9,788 bytes) | a branch written out twice is joined later, but leaves names and register picks behind | found 06:57, sent 07:08 | the solver's test of 07:28 contained this family; at 07:33 it found the two places, cases 1020 and 1037; this completed the registers (07:58) |
| `Part_Draw_` | pieces of one split variable stand together; their blocks follow the order of the declarations; declared variables never share a slot | sent 08:19 | basis of the second list in the model |
| `Part_Draw_` | search over *virtual* changes of the list instead of real texts | sent 09:06 | tried with 0 to 8 virtual names, no solution: the number of names was right |
| `RenderTile_`, `Part_Draw_` | the last sort compares only sizes; most names keep their order; each name out of order is an equation | sent 12:13 | reading of the last sort, `check3.h` [private] |
| `Part_Draw_` | width of flag fields, `1.0` against `1.0f`: same instructions, other temporaries | sent 14:07, 14:33 | not relevant here (no floating point calculations) |
| `Part_Draw_` (exact at about 15:05) | a small rest after a long search says nothing against a text; the search may be too weak | sent 15:11 | the same lesson again at 18:14 with the length of the cooling |
| `SpellCollide_` | variables that share their storage with another purpose (`level` with `rank`) | in the search since 15:17 | later part of the solution |
| `Part_DrawPerspec_` (8,691 bytes, exact at about 17:42) | one scratch variable is first a loop counter and later a drawing option; my text had two variables. This one change made all slots right | sent 17:43 | came after the first complete order (17:37); confirms the same mechanism independently |

**Common cause.** In all three functions the last errors had the same reason: the original author used one variable for several unrelated purposes (or the opposite), and the text had it differently. No order of the declarations can repair that, because the number of names is wrong. *Check the identity of the variables before you search their
order.*

### 2.1 A second function: `ExecuteCode_`

`ExecuteCode_` (11,106 bytes, a script interpreter with 70 commands) became byte-exact about two hours after `SpellCollide_` [M]. The same method was used, without the networks. Files: `archive/original/second_function_ExecuteCode/` [private].

| step | result |
|---|---|
| force the wanted order of service in the compiler | the text becomes equal: all statements are right, only ties are wrong [M] |
| collect the orders that matter, by random walks through forced orders | 58 pairs "A before B". **Necessary, but not sufficient:** of 240 random orders that respect all of them not one was completely right [T] |
| derive the missing conditions from a model of the register allocator | 63 single orders, 48 rules "at least one of these orders" (up to 7 alternatives), 45 pairs that must hold in two rounds, one slot condition. Test: 6,000 random orders that fulfil the rules gave the right register for all 676 compared names, every time [T] |
| program for the graphics card that searches the sharing of the scratch variables (79 uses, 12 variables) and the order of the declarations | agrees with the slower reference program on 4,250 of 4,250 random states [M] |
| search with the text as it was | no state satisfies all rules; all 508 best states break the *same* one |
| **the same search with virtual changes of the list** (names added, removed or moved at a free place) | with "two names less" 384 of 384 groups reach zero, and 6,137 of 6,144 states name the same two places [M] |
| look at the text at these two places | an invented helper variable that only carried a value from one memory location to another: `{ i16 hp = gMonster[actor].maxHP; pc[actor].maxHP = hp; ... }` |
| write the assignment directly | 128 of 128 groups satisfy all rules within 28 seconds |
| compile the found states | with the old table corrected by hand: 1 of 540 exact. With the table made again for the new text: 115 of 300 exact [M, files `search/real_*.json` [private]] |
| search for the most natural text among the exact ones | half an hour on the card, 1,856 further states compiled, 651 exact [M]. Chosen: few variables at function level, each with one meaning; everything else declared inside its case |

Lessons beyond `SpellCollide_`:

* **If all best states break the same rule, the list is wrong, not the search.** Let the search change the list and read the place. In `SpellCollide_` the same tool gave nothing, because the number of names was right.
* **Test a rule set with random orders that fulfil it.** A list of necessary orders looks complete and is not. False solutions are the result.
* **Make the table of effects again after every change of the text.** With the old, corrected table 0.2 % of the states were exact, with the new one 38 %.
* Even the tested rules were not complete: real compiles showed one more (two uses that must not share a variable). With it the share of exact states rose to 26-57 %.
* What the bytes do not prove: the names, which uses share a variable (767 different states gave the same bytes), the order of the declarations beyond the rules, and whether the function returned `int` or nothing. No call in the original uses a
  value, so the final text says `void`.

### 2.2 Causes found in other functions

Findings of the last day of the project, all confirmed by functions that became exact [M]:

1. **Small functions of the same file.** With `-oe=20` a small function that stands in front of its caller is expanded. If its body is written out by hand in the reconstruction, all instructions can be right, but names and ties are wrong everywhere. (`CreateChar_`, 3,993 bytes)
2. **Constants in loops** get their names in the order in which they are first used in the text. This order decides slots. Two single `--picks` instead of `picks -= 2`, a store moved in front of another statement or an unused start value change it.
3. `n--;` and `--n;` as a statement can differ by one temporary inside a loop.
4. **An invented local that only carries a value from one memory place to another is suspicious.**

### 2.3 Other neutral changes

They were decisive somewhere in the project (all: same instructions, other names):

* `x = (int)f();` against `x = f();` for a conversion from floating point;
* `p = &x->pointer[0];` against `p = x->pointer;`
* `next = p + 1;` against `++p;`
* a parameter copied into a local variable;
* a value written in both branches of an `if`;
* an initial value that is never used;
* a constant used once more; two constants with equal machine code but different value (`-1` and `0xff`);
* a local variable declared inside the block that uses it.

---

## 3. Recipe for the same compiler (Watcom 10.x, C)

The programs are private. The third column says where the public documents describe what they do.

| step | what | described in | program [private] |
|---:|---|---|---|
| 1 | Reference: address, size, hash, symbols. Compare with all link fields filled in, no masks | [REPRODUCIBILITY.md, section 10](REPRODUCIBILITY.md#10-how-the-comparison-works) | `verify/verify.py`: change `NAME`, `SIZE`, `EXE_SHA256` |
| 2 | Compile natively, 0.2 s per text | [COMPILER_MODEL.md, section 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) | `verify/host/`, `native_compile.sh` |
| 3 | Force the order of service to prove the statements | [COMPILER_MODEL.md, section 15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail) | `archive/original/scratchpad/wm_a5/a5sc/force.py`, `archive/original/lead/host/`, `archive/original/lead/match/whatif.py` |
| 4 | Trace of the name lists; replay the sorts; must be equal in all rows | [COMPILER_MODEL.md, sections 9](COMPILER_MODEL.md#9-how-the-compiler-was-observed) and [13](COMPILER_MODEL.md#13-reference-implementation) | `verify/model/trace.sh`, `replay.py` (change `WANTED` and the function number) |
| 5 | Read the wanted order of the slots from the original instructions | [COMPILER_MODEL.md, section 8](COMPILER_MODEL.md#8-stack-slots) | `archive/original/lead/match/slots.py` |
| 6 | Few objects: search over declarations | [MATHEMATICS.md, section 3](MATHEMATICS.md#3-what-one-gap-does): replay with marked rows only | `archive/original/lead/match/chain/` |
| 7 | Many objects: compile every neutral single change once and write down its effect on the lists | [GPU_SEARCH.md, section 3.5](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects) | `archive/original/scratchpad/wm_a5/a5sc/`: `map8.py`, `mine8.py`; results `../mine8.pkl`, `soft.tab` as an example |
| 8 | Check the combined model with 60 random texts that are really compiled | [FAILED_APPROACHES.md, section 3](FAILED_APPROACHES.md#3-wrong-models-of-the-compiler) | same folder: `statem.py`; `experiments/model_check/check.py` |
| 9 | Annealing with the soft score, first on hidden problems, then on the original; vary the length | [GPU_SEARCH.md, sections 3 to 5](GPU_SEARCH.md#3-generation-3-soft-score-and-population-annealing-1241-to-1830) | `verify/search/gpu/` |
| 10 | Ask a network which length and structure fit, if there are many outer parameters | [NEURAL_NETWORK.md](NEURAL_NETWORK.md) | `verify/network/` |
| 11 | Compile all solutions, choose neutral wordings for the last ties, choose the most natural text | [SOLUTION.md, sections 4 to 7](SOLUTION.md#4-stage-3-the-stack-slots) | `verify/search/try_texts.py`, `gpu/walk20.cu` in the solver's folder |
| 12 | Check with the original compiler under Wine and all other functions of the file | [REPRODUCIBILITY.md, section 2](REPRODUCIBILITY.md#2-level-1-and-2-verification) | `verify.sh`, tools of the project |

Not general: `soft.tab` [private], the list of 34 values and 21 parked expressions, the register rule, `sort1.h` [private] with 19 copies, the penalty. General: gaps and replay of the sort, projection to marked rows, bit-parallel passes, the score, population annealing with groups, network structure, comparison program.

**Where the numbers come from.** For another function the table of effects must be measured again. In this work 11,093 single changes were compiled in 24 minutes with 3 processes [M]; 1,691 of them left the code unchanged and showed 218 different effects.

---

## 4. Another version of Watcom, or Open Watcom

* The sort, the keys and the order of the passes are the same in the Open Watcom source of 2026 and in the image of 10.6a [M for 10.6a, S for Open Watcom]. For 10.0, 10.5 and 11.0 this is likely but not checked [H].
* The addresses of the hooks belong to one image. Look for the constants of the sort (`gap / 2 + adjust`) and for the call of the sort with the comparison routine.
* The C++ compiler (`wpp386`) has another front end: names are created in a different order. The back end is the same family. Two C++ files of the project were matched with it.
* Options matter: `-oe` (size limit for expansion of small functions) changes the number of names.

---

## 5. Another compiler

What must be true so that the same plan works:

1. The compiler is deterministic and can be run many times (it can: any old compiler in an emulator or under Wine; better a native loader).
2. The result depends on internal lists that can be seen or guessed. With source code or a debugger this is direct. Without it, the rules must be inferred from experiments.
3. Ties are decided by something the source controls (order of creation, declaration, address).

| compiler | what is known | similar tools (not used here) |
|---|---|---|
| Metrowerks CodeWarrior (GameCube, DS) | register colouring depends on the order of virtual registers and thus on declarations | `mwcc-debugger` prints internal states [S]; `ds-decomp-more-tools` contains an offline simulation of the register allocator [S] |
| IDO (N64) | the source of the optimizer `uopt` is being reconstructed in public projects (`n64decomp/ido`, `decompals/ido-matching-decomp`; the second states that no program matches completely yet) [S] | an interactive debugger for the optimisation pass in `n64decomp/ido` [S] |
| GCC 2.x (PlayStation, N64) | source available | compile an instrumented version |
| Visual C++ 6 | no source; order of declarations and lifetimes change stack layout | see below |
| any | | `decomp-permuter`: random changes of the C text, scored by comparison [S] |

**Other Watcom projects.** The Daggerfall decompilation reports all 2,297 functions of the game's own code as matched with Watcom C32 10.0a, compiled without optimization (`-od`); its tool `w10_frame.py` predicts stack frames from the declarations [S]. `gamesrc-ver-recreation` rebuilds historical executables from
published source code with several Watcom versions [S].

`decomp-permuter` works without a model: it compiles every candidate. That is the right first tool for small functions. Its description says that it is best near the end, when mostly register differences remain, and weak for stack differences [S]. The approach here is the opposite: a costly model of one function, then millions of candidates per second without
compiling.

**Dungeon Lords / Visual C++ 6.** The same workspace contains the reconstruction of a later game with VC6. What could be transferred: comparison with filled link fields; the staged plan; the statistics (hidden problems, control with random data, no trust in closeness); the use of functions that already match as a corpus of
habits. What could not: everything about lists and sorts. A first step there would be a table of single neutral changes and their effects on stack layout, as in step 7 [H].

---

## 6. What to measure first (one hour)

1. How many functions of the same file already match with the same options? If none, the options are the first problem.
2. Take a function that matches. Exchange two declarations. Which bytes change? This shows how sensitive the compiler is and whether ties exist.
3. Compile the target with 60 random orders of its declarations. Do the differences stay in the same statements? If a statement never becomes right in any order, the statement is wrong. If each becomes right in some order, only the order is missing.
4. Count the bits: `log2` of the number of possible orders of the objects that are out of place. Below 20 bits: enumerate. 20 to 40 bits: replay on a processor. Above: a score and annealing.

---

## 7. Warnings

* **A match is not the original.** The larger the function and the more freedom is used for the last bytes, the less the text says about the author. State which parts are proven by instructions ([PROVENANCE.md, section 4](PROVENANCE.md#4-what-is-known-about-the-original-source)).
* **Do not make the source worse for the last bytes.** Search results need a second step that chooses natural texts. In this work 269,287 solutions were available for the choice.
* **Machine time is cheap, wrong models are not.** About ten hours of search went into families computed with wrong or too narrow assumptions.
* **Keep every log.** Three wrong claims in the first notes were found because the logs still existed.

[private]: README.md#private-supporting-evidence
