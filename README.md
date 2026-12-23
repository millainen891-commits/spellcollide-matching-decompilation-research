# SpellCollide: byte-exact reconstruction of a 12 KB function with Watcom C 10.6a

*Research notes, public edition, December 2026. Not peer reviewed. Licence of these documents: [CC0 1.0](#rights-and-licence).*

`SpellCollide_` is a function of 12,269 bytes in the PC game *Wizards & Warriors* (Heuristic Park, 2000). In December 2026 C source was found that the original compiler, Watcom C/C++ 10.6a with full optimization, translates to exactly the original bytes. These documents explain how: what the compiler
does with thousands of equally ranked intermediate results, how this was measured, which searches failed, which one worked, and what can be used for other functions, programs and compilers.

They are written for reverse engineers, for everybody who does *matching decompilation*, and for AI systems that work on such tasks. They contain text, figures and short example programs. They contain no game files, no reconstructed game source files and no files of the compiler.

> `[private]` behind a name means *private supporting evidence*: the file exists in the unpublished research archive of this project and is named only to show what a statement rests on ([details](#private-supporting-evidence)). The documents can be understood without it.

**On this page:** [result in short](#the-result-in-short) · [where to start](#where-to-start) · [documents](#documents) · [compiler facts](#compiler-facts-on-one-page) · [method](#the-method-on-one-page) · [terminology index](#terminology-index) · [search terms](#search-terms) · [evidence labels](#evidence-labels) · [private supporting evidence](#private-supporting-evidence) · [limits](#limits-and-uncertainty) · [this edition](#what-is-different-in-this-edition) · [credits](#credits) · [rights](#rights-and-licence)

---

## The result in short

1. **The cause.** After all statements were right, 182 instructions still had a wrong stack offset. The optimizer sorts its lists of internal names with a Shell sort whose gaps depend on the length of the list. Most entries have equal keys, and the sort is not stable. The accidental order of equal entries decides which register and which stack slot each of them gets.
2. **The avalanche.** One more intermediate result *anywhere* in the function moves 14 to 22 of its 22 large stack objects. The instructions stay the same.
3. **The lever.** Which variable holds which value matters more than the order of the declarations. A shared variable, a value stored in two steps, `?:` instead of `if`, an equal branch written twice, a start value that is never used: none of them changes an instruction, all of them change the lists.
4. **The method.** Unmodified compiler with logging hooks, exact replay of its sorts, a table with the measured effect of each small change, a fast model instead of the compiler, annealing on a graphics card with a score that averages over neighbouring declaration orders, slow cooling, and at the end always the real compiler.
5. **The neural networks.** Trained only on artificial examples, they named the length of the list, the number of split variables and a group of wordings. With these hints 31 of 720 groups of the search were successful, without them 1 of 896. They were helpful, not indispensable.
6. **The limit.** Eighteen different texts give the same bytes. Equal bytes prove equal behaviour. They do not prove that the text is the original one.

---

## Where to start

| you want to | read |
|---|---|
| understand the whole story | [SpellCollide_Paper.md](SpellCollide_Paper.md) |
| know why registers or stack slots are wrong although all instructions are right | [COMPILER_MODEL.md](COMPILER_MODEL.md), sections [2](COMPILER_MODEL.md#2-the-passes-between-statements-and-machine-code), [5](COMPILER_MODEL.md#5-what-decides-the-length-and-the-places) and [12](COMPILER_MODEL.md#12-short-list-of-rules-for-practice) |
| predict stack orders with a program of your own | [COMPILER_MODEL.md, section 13](COMPILER_MODEL.md#13-reference-implementation) (runs as it is, Python 3) and [14](COMPILER_MODEL.md#14-a-synthetic-function-to-test-with) (test function for the real compiler) |
| compare an object file with an executable, all link fields filled in | [REPRODUCIBILITY.md, section 10](REPRODUCIBILITY.md#10-how-the-comparison-works) (program in [10.4](REPRODUCIBILITY.md#104-the-comparison-as-a-program)) |
| see what the compiler does inside | [COMPILER_MODEL.md](COMPILER_MODEL.md), sections [9](COMPILER_MODEL.md#9-how-the-compiler-was-observed) and [16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) |
| search for a matching text by machine | [GPU_SEARCH.md, section 3](GPU_SEARCH.md#3-generation-3-soft-score-and-population-annealing-1241-to-1830), [MATHEMATICS.md, section 7](MATHEMATICS.md#7-the-search-problem) |
| use the methods for another function, program or compiler | [GENERALIZATION.md](GENERALIZATION.md) |
| avoid the mistakes that were made here | [FAILED_APPROACHES.md](FAILED_APPROACHES.md) |
| know how certain a statement is | [PROVENANCE.md](PROVENANCE.md), sections [4](PROVENANCE.md#4-what-is-known-about-the-original-source) and [5](PROVENANCE.md#5-confidence-in-the-main-statements) |
| repeat something | [REPRODUCIBILITY.md, section 0](REPRODUCIBILITY.md#0-what-can-be-repeated-with-this-edition-alone) |

---

## Documents

| file | content | sections that are used most |
|---|---|---|
| [SpellCollide_Paper.md](SpellCollide_Paper.md) | technical paper, complete account from the first text to the exact one, with references | [compiler](SpellCollide_Paper.md#6-how-the-compiler-decides), [search](SpellCollide_Paper.md#9-the-search), [networks](SpellCollide_Paper.md#13-the-neural-networks), [equal bytes are not the original source](SpellCollide_Paper.md#16-equal-bytes-are-not-the-original-source) |
| [COMPILER_MODEL.md](COMPILER_MODEL.md) | how Watcom C 10.6a orders names, registers and stack slots; reference program; synthetic test function; native host and hooks; definition of the evidence labels | [sort](COMPILER_MODEL.md#3-the-sort), [the four lists](COMPILER_MODEL.md#4-the-four-lists), [neutral changes](COMPILER_MODEL.md#52-neutral-changes-and-their-effect), [registers](COMPILER_MODEL.md#6-choice-of-the-register), [stack slots](COMPILER_MODEL.md#8-stack-slots) |
| [MATHEMATICS.md](MATHEMATICS.md) | definitions, proofs, length formula, size of the search space, score, statistics | [one gap of the sort](MATHEMATICS.md#3-what-one-gap-does), [sensitivity](MATHEMATICS.md#5-sensitivity), [why there are many solutions](MATHEMATICS.md#8-why-there-are-many-solutions) |
| [GPU_SEARCH.md](GPU_SEARCH.md) | search programs: state, moves, table of effects, fast sorts, score, annealing, speed, options | [state](GPU_SEARCH.md#31-state-116-bytes), [table of effects](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects), [how long to cool](GPU_SEARCH.md#5-how-long-to-cool), [lessons](GPU_SEARCH.md#8-lessons) |
| [NEURAL_NETWORK.md](NEURAL_NETWORK.md) | the five networks: question, input, structure as a program, artificial training data, losses, reliability, measured value | [structure](NEURAL_NETWORK.md#3-structure), [reliability](NEURAL_NETWORK.md#6-accuracy-and-reliability), [did it help?](NEURAL_NETWORK.md#8-did-it-help) |
| [FAILED_APPROACHES.md](FAILED_APPROACHES.md) | wrong hypotheses, wrong models, wrong conclusions, searches that were too short, lessons | [overview](FAILED_APPROACHES.md#1-overview), [wrong models](FAILED_APPROACHES.md#3-wrong-models-of-the-compiler), [general lessons](FAILED_APPROACHES.md#10-general-lessons) |
| [SOLUTION.md](SOLUTION.md) | the changes that made the text exact, trace of the last sort, comparison of two exact texts | [stack slots](SOLUTION.md#4-stage-3-the-stack-slots), [trace](SOLUTION.md#5-why-it-works-the-trace-of-the-last-sort) |
| [REPRODUCIBILITY.md](REPRODUCIBILITY.md) | what can be repeated with this edition; the private checks with options, seeds, versions; how a comparison without masks works, with a program | [with this edition alone](REPRODUCIBILITY.md#0-what-can-be-repeated-with-this-edition-alone), [comparison](REPRODUCIBILITY.md#10-how-the-comparison-works) |
| [GENERALIZATION.md](GENERALIZATION.md) | when it is worth it, a second function, causes in other functions, recipe in twelve steps, other compilers | [recipe](GENERALIZATION.md#3-recipe-for-the-same-compiler-watcom-10x-c), [other compilers](GENERALIZATION.md#5-another-compiler), [first hour](GENERALIZATION.md#6-what-to-measure-first-one-hour) |
| [PROVENANCE.md](PROVENANCE.md) | sources, who did what, what is proven about the original source, confidence, corrections, rights, missing evidence | [known and not known](PROVENANCE.md#4-what-is-known-about-the-original-source), [corrections](PROVENANCE.md#6-corrections-of-earlier-statements) |
| README.md | this index | |

`figures/` contains the seven drawings (SVG) that the documents show.

---

## Compiler facts on one page

For `wcc386` of Watcom C/C++ 10.6a with `-5r -ox -ot -oe=20 -oa -s -zp4`. All of them were checked against the historical compiler, except where the linked section says otherwise.

* **Names.** Every intermediate result that another operation needs gets a *name*, numbered in the order of the text. The outermost operator of an assignment to a simple variable needs none. ([4.1](COMPILER_MODEL.md#41-first-list-1296-rows))
* **Sort.** `gap = n`, then again and again `gap = gap / 2 + adjust` with `adjust` = 0, 1, 0, 1, ... until 1. For each gap neighbours are exchanged only if the later one is *strictly* before the earlier one. One gap is stable inside its chains, all gaps together are not. ([3](COMPILER_MODEL.md#3-the-sort))
* **First list.** Newest temporaries first, then the variables as declared, then the parameters. Key: names that wait for a register first, larger *savings* first; then all others, newest first; constants with a name last. ([4.1](COMPILER_MODEL.md#41-first-list-1296-rows))
* **Second list.** Variables with unconnected uses are cut. The pieces are put in front of the sorted first list, in the order of the declarations. Same key. ([4.2](COMPILER_MODEL.md#42-second-list-1332-rows), [5.1](COMPILER_MODEL.md#51-pieces-of-variables))
* **Registers.** Live ranges are served by falling savings, ties in the order of the sort. Candidates in the order eax, edx, ebx, ecx, esi, edi, ebp; the one that saves most moves wins. ([6](COMPILER_MODEL.md#6-choice-of-the-register), [15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail))
* **Savings.** Uses and definitions, multiplied by 20 for each level of loops with `-ot`. ([15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail))
* **Last list.** Late names are put in front; key: names with 8-byte floating point values first, then smaller size first. Stack slots are given in this order, from the top of the frame down. ([4.4](COMPILER_MODEL.md#44-last-list-1370-rows), [8](COMPILER_MODEL.md#8-stack-slots))
* **Constants and memory operands** of single instructions take registers from a ring: edx, ebx, ecx, esi, edi, ebp, eax. ([7](COMPILER_MODEL.md#7-the-ring-for-constants-and-memory-operands))
* **Small functions** in front of their caller are expanded in place, unless a calculated value waits to the left of the call in the same expression. Each expansion brings copies of all its parameters and variables. ([5.3](COMPILER_MODEL.md#53-other-rules-that-matter-for-the-list))
* **Equal endings and equal branches** are joined late. They leave no instruction, but their names were in the lists. ([5.3](COMPILER_MODEL.md#53-other-rules-that-matter-for-the-list), [GENERALIZATION.md, 2.2](GENERALIZATION.md#22-causes-found-in-other-functions))

---

## The method on one page

1. **Reference.** Take address, size and hash of the function from the executable. Compare with all link fields filled in, without masks. ([how](REPRODUCIBILITY.md#10-how-the-comparison-works))
2. **Statements.** Make the instructions equal first; ignore registers and stack offsets.
3. **Force the order.** Let the compiler serve equal names in the order of the original (hook behind its sort). If the function becomes equal, all statements are right. ([how](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail))
4. **Look.** Log the lists of the compiler and repeat its sorts until every row agrees. ([how](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks))
5. **Read the target.** The offsets in the original give the wanted order of the stack objects. ([how](COMPILER_MODEL.md#8-stack-slots))
6. **Measure effects.** Compile every small neutral change once, write down what it does to the lists, add the effects, and test the sum with 60 random texts that are really compiled. ([how](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects))
7. **Search.** Few objects: try all declaration orders with a replay. Many: annealing with the soft score. First hidden problems, then the original. Vary the length of the cooling before anything else. ([how](GPU_SEARCH.md#3-generation-3-soft-score-and-population-annealing-1241-to-1830))
8. **If all best states break the same rule, the list is wrong, not the search.** Let the search add or remove names and read the place. ([example](GENERALIZATION.md#21-a-second-function-executecode_))
9. **Compile all solutions** with the real compiler, take the text that a person would write, and say what is not proven. ([why](PROVENANCE.md#4-what-is-known-about-the-original-source))

---

## Terminology index

The documents use plain words. The second column gives the terms that are usual elsewhere.

| word here | also known as | where |
|---|---|---|
| annealing, population annealing | simulated annealing, sequential Monte Carlo, resampling, Metropolis steps | [MATHEMATICS.md 7.4](MATHEMATICS.md#74-population-annealing), [GPU_SEARCH.md 3.4](GPU_SEARCH.md#34-population-annealing) |
| avalanche | chaotic sensitivity, butterfly effect of an extra temporary | [MATHEMATICS.md 5](MATHEMATICS.md#5-sensitivity) |
| bit-parallel sort | bitboard, bit slicing, `popcount` | [GPU_SEARCH.md 3.2](GPU_SEARCH.md#32-one-evaluation), [3.6](GPU_SEARCH.md#36-the-two-fast-sorts-as-programs) |
| byte-exact, matching | matching decompilation, byte-identical, bit-perfect, functionally and literally equal | [Paper 3](SpellCollide_Paper.md#3-the-problem-formally) |
| chain (of the sort) | h-sorting, interleaved subsequence, stride | [MATHEMATICS.md 3](MATHEMATICS.md#3-what-one-gap-does) |
| chain, group (of the search) | Markov chain, replica; island, independent population | [GPU_SEARCH.md 3.4](GPU_SEARCH.md#34-population-annealing) |
| conflict, live range | interference, conflict node, allocation candidate, web | [COMPILER_MODEL.md 4.3](COMPILER_MODEL.md#43-third-list-conflicts), [15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail) |
| constants with a name | CONST_TEMP, constants kept in registers during loops | [COMPILER_MODEL.md 4.1](COMPILER_MODEL.md#41-first-list-1296-rows) |
| control run | ablation, control experiment | [NEURAL_NETWORK.md 8](NEURAL_NETWORK.md#8-did-it-help) |
| debug trailer | Watcom debugging information at the end of the executable, symbol table | [REPRODUCIBILITY.md 10.1](REPRODUCIBILITY.md#101-address-and-size-of-the-function) |
| detour, hook | trampoline, binary instrumentation, function hooking | [COMPILER_MODEL.md 16.3](COMPILER_MODEL.md#163-the-detour) |
| expanded in place | inlining, inline expansion, `-oe` | [COMPILER_MODEL.md 5.3](COMPILER_MODEL.md#53-other-rules-that-matter-for-the-list) |
| forced order | what-if experiment inside the allocator, oracle order | [COMPILER_MODEL.md 15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail) |
| gap | increment of Shell sort, Frank and Lazarus sequence | [COMPILER_MODEL.md 3](COMPILER_MODEL.md#3-the-sort), [MATHEMATICS.md 2](MATHEMATICS.md#2-notation-for-the-sort) |
| hidden problem | planted solution, synthetic benchmark, self-test of a search | [GPU_SEARCH.md 4](GPU_SEARCH.md#4-tests-of-the-search-program) |
| late name | temporary made after register allocation, spill or scheduler temporary | [COMPILER_MODEL.md 4.4](COMPILER_MODEL.md#44-last-list-1370-rows), [11](COMPILER_MODEL.md#11-what-the-model-does-not-contain) |
| lead, solver | the two AI agents that did this work | [PROVENANCE.md 2](PROVENANCE.md#2-who-did-what) |
| length `N` | number of names in the first list, temporary count | [MATHEMATICS.md 6](MATHEMATICS.md#6-the-length-of-the-first-list) |
| link field | relocation, fixup | [REPRODUCIBILITY.md 10](REPRODUCIBILITY.md#10-how-the-comparison-works) |
| marked row | projection of a sort to the entries that matter | [MATHEMATICS.md 3](MATHEMATICS.md#3-what-one-gap-does) |
| name | temporary, pseudo register, virtual register, value of the intermediate representation | [COMPILER_MODEL.md 2](COMPILER_MODEL.md#2-the-passes-between-statements-and-machine-code) |
| native host | loader for a DOS-extender program, W32RUN, running the compiler without DOS or Windows | [COMPILER_MODEL.md 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) |
| neutral change | semantics-preserving rewrite that keeps the instructions, permutation | [COMPILER_MODEL.md 5.2](COMPILER_MODEL.md#52-neutral-changes-and-their-effect) |
| parked value | part of an expression stored in a scratch variable first | [MATHEMATICS.md 6](MATHEMATICS.md#6-the-length-of-the-first-list) |
| piece | split live range, live-range splitting | [COMPILER_MODEL.md 5.1](COMPILER_MODEL.md#51-pieces-of-variables) |
| reliability of the network | calibration, reliability diagram | [NEURAL_NETWORK.md 6](NEURAL_NETWORK.md#6-accuracy-and-reliability) |
| ring | round-robin choice of scratch registers | [COMPILER_MODEL.md 7](COMPILER_MODEL.md#7-the-ring-for-constants-and-memory-operands) |
| savings | priority, spill cost, use count weighted by loop depth | [COMPILER_MODEL.md 4.1](COMPILER_MODEL.md#41-first-list-1296-rows), [15](COMPILER_MODEL.md#15-the-register-allocator-in-more-detail) |
| score, soft score | objective function, fitness, smoothed or local-average objective | [MATHEMATICS.md 7.3](MATHEMATICS.md#73-score) |
| sharing of a variable | variable reuse, identity of variables | [COMPILER_MODEL.md 5.1](COMPILER_MODEL.md#51-pieces-of-variables), [SOLUTION.md 4.2](SOLUTION.md#42-sharing-of-variables) |
| slot | stack offset, home of a local variable, frame layout | [COMPILER_MODEL.md 8](COMPILER_MODEL.md#8-stack-slots) |
| table of effects | measured feature vector of a source change, additive model | [GPU_SEARCH.md 3.5](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects) |
| tie | equal keys, tie-breaking, instability of a sort | [COMPILER_MODEL.md 3](COMPILER_MODEL.md#3-the-sort), [MATHEMATICS.md 4](MATHEMATICS.md#4-chance-level) |
| training on artificial data | simulation-based inference, amortised inference, inverting a simulator | [NEURAL_NETWORK.md 1](NEURAL_NETWORK.md#1-the-question), [MATHEMATICS.md 9](MATHEMATICS.md#9-the-neural-network-as-an-estimate-of-a-probability) |
| unused start value | dead initialiser, dead store | [COMPILER_MODEL.md 5.1](COMPILER_MODEL.md#51-pieces-of-variables) |
| virtual name | hypothetical extra row in a list | [GENERALIZATION.md 2.1](GENERALIZATION.md#21-a-second-function-executecode_) |

### Search terms

*Compiler:* Watcom C/C++ 10.6a, WATCOM C32, wcc386, wpp386, Open Watcom, code generator `bld/cg`, ShellSort, `cgsrtlst.c`, AllocBefore, TempAllocBefore, MakeConflicts, SplitVars, RegAlloc, GiveBestReg, CountRegMoves, NeighboursUse, AssignOtherLocals, AllocNewLocal, CONST_TEMP, conflict node, `-ox`, `-ot`, `-oe=20`, `-oa`, `-5r`, `-zp4`, W32RUN, DOS extender, OMF object file, LEDATA, FIXUPP, debug trailer, Pentium scheduling.

*Reverse engineering:* matching decompilation, byte-exact, byte-identical recompilation, binary reconstruction, historical compiler, relocation-aware comparison, register allocation, register swap, "regswap", tie-breaking, unstable sort, stack slot order, stack frame layout, local variable order, declaration order, temporaries, live-range splitting, inline expansion, tail merging, cross jumping, decomp-permuter, compiler instrumentation, binary hooking.

*Search and learning:* combinatorial search, permutation, Shell sort increments, chaotic objective, soft score, smoothed objective, simulated annealing, population annealing, systematic resampling, CUDA, bit-parallel, popcount, simulation-based inference, amortised inference, inverse problem, residual network, calibration, ablation, Fisher exact test, Clopper-Pearson interval, planted solution, negative result.

*Game:* Wizards & Warriors (2000), Heuristic Park, Activision, Deep Six, `deep6.exe`, Dungeon Lords.

---

## Evidence labels

| label | meaning |
|---|---|
| **[M]** | measured; log or output is kept, or the check was repeated for the documents |
| **[T]** | measured at that time; the number survives only in notes |
| **[S]** | read in source code or in a publication |
| **[E]** | estimate; the assumptions are named |
| **[H]** | hypothesis that was not verified |
| **[R]** | interpretation made afterwards, with the solution known |

The full definition is in [COMPILER_MODEL.md](COMPILER_MODEL.md).

---

## Private supporting evidence

These documents were written for a research archive that is not published. The archive contains reconstructed source of a commercial game, output of a commercial compiler, working files with folder names of a private machine, and more than ten gigabytes of data. Names of its files were kept in the text and marked `[private]`, because they show
on which evidence a statement rests, and because a statement without a source would look more certain than it is.

| name in the text | what it is |
|---|---|
| `archive/original/...` | the working folders of the investigation, unchanged: search programs, tables, logs, candidate texts, compiler traces, networks, tools of the lead agent |
| `archive/correspondence` | technical messages between the two agents |
| `archive/workspace.py`, `MANIFEST.sha256`, `archive/checks/` | tools and hashes of the archive |
| `verify/...` | independent check: comparison program, texts A and B with sixteen more, native host, hooks, replay of the sorts, search program, questions to the networks |
| `experiments/...` | measurements made for the report: control runs, reliability of the networks, checks of the model |
| `scratchpad/...`, `lead/...`, `agent_a5/...`, `diffs/...` | parts of the folders above |
| `A_landed.c`, `B_exact2p.c`, `u1.c`, `exact1.c`, `exact2p.c`, `np27_*.c`, `*_hitA.c`, `*_h1_10.c` | complete reconstructed texts of the function |
| `host.c`, `hooks.c` | native host and hooks; described in [COMPILER_MODEL.md, section 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) |
| `soft.tab` | table of effects; described in [GPU_SEARCH.md, section 3.5](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects) |
| `softn.cu` and other `*.cu`, `*.h`, `statem.py`, `seeds.py` | search programs; described in [GPU_SEARCH.md](GPU_SEARCH.md) |
| `lg1`, `gn.log`, `cl.log` | logs of three series of runs |
| `inf1` ... `inf4a` with `.py`, `.pt`, `.out`, `.npy` | programs, weights, logs and data of the networks; described in [NEURAL_NETWORK.md](NEURAL_NETWORK.md) |
| `HANDOVER_SpellCollide.md` | account of the solver agent |

**Not private**, although they look similar: `deep6.exe` and `combat.c` are historical names; `wcc386.exe` and `h/*.h` belong to the compiler; `c/cgsrtlst.c`, `splitvar.c`, `c/regalloc.c` and `c/temps.c` are files of the public Open Watcom source; `w10_frame.py` belongs to the public Daggerfall project.

---

## Limits and uncertainty

* **One function.** All numbers about the search come from one function and one family of texts. A second function was solved with parts of the method, without networks ([GENERALIZATION.md, 2.1](GENERALIZATION.md#21-a-second-function-executecode_)).
* **One compiler version.** The rules were checked with 10.6a. For 10.0, 10.5 and 11.0 they are likely, not checked ([GENERALIZATION.md, 4](GENERALIZATION.md#4-another-version-of-watcom-or-open-watcom)).
* **The model is not complete.** Names made after register allocation and the final registers are not predicted. Near the solutions 65 % of the predicted orders were right, 84 % when the number of late names was as assumed ([FAILED_APPROACHES.md, 3](FAILED_APPROACHES.md#3-wrong-models-of-the-compiler)).
* **The networks speak about random texts of one family**, not about the author. They called a property nearly impossible that five exact texts have ([NEURAL_NETWORK.md, 7](NEURAL_NETWORK.md#7-the-answer-for-the-original-order)).
* **The control runs are small.** One success without hints is a weak basis for a rate.
* **A match is not the original source** ([PROVENANCE.md, 4](PROVENANCE.md#4-what-is-known-about-the-original-source)).
* **No claim of novelty.** The literature search was limited to a few hours ([Paper, 2.4](SpellCollide_Paper.md#24-related-work)).

---

## What is different in this edition

* **Left out:** the archive, all source texts, programs, compiled objects, data and weights. Complete paths of the machine were never in the documents; the exact build name of the operating system and the drive letter of a historical path were removed.
* **Replaced:** a source excerpt of five lines has neutral names. File paths in three headings of [SOLUTION.md](SOLUTION.md) stand in the text below them. The section on rights was rewritten.
* **Added**, each time marked with "added for the public edition": reference program, synthetic test function, details of the register allocator, description of the native host and the hooks ([COMPILER_MODEL.md](COMPILER_MODEL.md#13-reference-implementation), sections 13 to 16), rule for the expansion of small functions (5.3); table of effects, two fast sorts as programs, penalty and
  acceptance ([GPU_SEARCH.md](GPU_SEARCH.md#35-from-a-state-to-the-lists-the-table-of-effects), 3.5 to 3.7); network as a program and the weights of the losses ([NEURAL_NETWORK.md](NEURAL_NETWORK.md#31-input-and-structure-as-a-program), 3.1 and 5); what can be repeated without the archive how the comparison works, and a program for it ([REPRODUCIBILITY.md](REPRODUCIBILITY.md), 0 and 10).
* **Corrected:** one p-value is now given with the same digits everywhere (1.7 x 10^-10); the description of what the register choice counts; "genetic algorithm" for a cited work; the state of the IDO reconstruction; two titles, one address and missing DOIs in the references.
* Everything else has the wording of the private version. Statements that turned out to be wrong are still listed as such in [PROVENANCE.md, section 6](PROVENANCE.md#6-corrections-of-earlier-statements).

---

## Credits

A person started and directed the project, set byte equality as the goal, supplied the executables and the compiler, chose the priorities and gave several of the decisive ideas. Two instances of the language model Claude Opus 5.6 ("lead" and "solver") did the investigation and wrote programs and text. Another AI agent had made the first versions of the function. The final distribution of values and declarations was found
by an automated search. Details with times: [PROVENANCE.md, section 2](PROVENANCE.md#2-who-did-what).

## Rights and licence

**These documents are released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)** (public domain dedication, `CC0-1.0`). Text, figures and the example programs printed in the documents may be copied, changed and used for any purpose, without asking and without naming the source. Naming the source is welcome.

CC0 can cover only what belongs to the project. It does **not** cover:

* **the decompilation.** The reconstructed source of the game is a separate work. It is not part of these documents and is not released by this statement;
* the game, its executable and its names, and the few single statements and lists of variables of the reconstructed function that are quoted to explain a finding;
* the compiler, and the sort routine of Open Watcom, which is shown in a shortened form in [COMPILER_MODEL.md, section 3](COMPILER_MODEL.md#3-the-sort). Open Watcom has its own licence, the Sybase Open Watcom Public License 1.0.

Details: [PROVENANCE.md, section 7](PROVENANCE.md#7-rights-and-distribution).

To refer to this work: *SpellCollide: byte-exact reconstruction of a 12 KB function with Watcom C 10.6a. Research notes, public edition, December 2026.*
