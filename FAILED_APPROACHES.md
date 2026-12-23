# What did not work, and why

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)). All times are local time, December 2026.

Most of the work on this function was unsuccessful. This file keeps the wrong hypotheses, the errors in the tools and the lessons, so that nobody has to repeat them.

---

## 1. Overview

| # | attempt | time | result | reason |
|---:|---|---|---|---|
| 1 | trying single source changes by hand and comparing (earlier campaign) | 20 Dec, 00:31 - 04:21 | from 6,834 down to 207 differing bytes, then stuck | the last bytes depend on all names of the function at once |
| 2 | writing styles, applied to the whole function | 22 Dec, 00:55 - 01:09 | 4,320 texts compiled, none right | style alone does not decide it |
| 3 | register search with a wrong list model | 01:10 - 03:15 | void | model counted a variable at every use |
| 4 | statistics "ten rows are missing between case 21 and case 42" | 04:20 - 04:50 | not significant | no control with artificial problems at first |
| 5 | complete enumeration of small families of texts | 08:00 - 13:00 | 5.3 x 10^13 comparisons, no solution | part void (wrong model), rest: families too small |
| 6 | unknown extra names ("virtual names") | 08:10 - 16:44 | no solution | the number of names was right |
| 7 | hidden small array, helper with a result variable, two more helpers | 14:49 - 15:02 and before | excluded | instructions become wrong |
| 8 | number of right names as score | before 12:42 | useless | no slope, see section 5 |
| 9 | repairing "18 of 20" by small changes | 17:39 - 18:12 | 0 solutions around 361 near states | near in number is not near in text |
| 10 | about 1,150 short annealing runs in the right region | 17:39 - 18:12 | none | cooling too short |
| 11 | asking a neural network for single values | 17:22 - 17:34 | answers hardly better than a guess | the order does not contain this information |
| 12 | the relative of the function in the Dungeon Lords demo | 21 - 22 Dec | only habits | function was rewritten there |

---

## 2. The earlier campaign (13 to 20 December)

The function had been worked on before by another AI agent (a GPT model run through Codex, see [PROVENANCE.md, section 2.2](PROVENANCE.md#22-the-earlier-campaign-12---20-december)). Its results are in `archive/original/project/earlier_campaign/` [private].

| version [private] | date | state |
|---|---|---|
| build forge16 | 13 Dec 00:30 | first compiled C version, 583 lines |
| build forge77 (`hit190`) | 19 Dec 00:11 | 937 lines; frame 0x2f8, 29 calls of `SummonSpell`, 19 dice, one call of `DamageDice`, jump tables of 6, 6 and 7 entries as in the original |
| build forge89 (`recast418`) | 19 Dec 03:51 | 945 lines; 12,263 bytes; `dice` at its place in the frame; "19 private records from inlined DamageDice still differ in order". 2,504 + 560 + 2,450 emulated test cases without a difference in behaviour. This text stayed in the project until 22 December |
| private texts, not taken over | 20 Dec 00:31 - 04:21 | differing bytes 6,834 - 4,863 - 4,012 - 4,006 - 1,642 - 1,545 - 357 - 218 - 212 - 207 |

The last private text (`spell199/message207` [private]) has the right size, the same 3,225 instructions and all 532 jumps right; 207 bytes differ [M, measured again with `verify/verify.py` [private]]. Its notes already contain correct observations that were found a second time later, for example that
the small function `CombatMessage` belongs into case 99.

**Lesson [R].** The later campaign started from the public text (12,263 bytes) and did not use the private texts, although a file list that names them had been seen on 21 December. It reached the state "all statements right" on its own within 75 minutes, so the loss was small. It could have been
avoided by reading the notes of the predecessor first.

---

## 3. Wrong models of the compiler

Each of these errors made earlier search results void. The searches themselves ran without any sign of a problem.

| found | error | how it was noticed |
|---|---|---|
| 22 Dec 03:05 | a new variable (`damage`) was counted as a new name at every use, not once; two switches edited the same place; position marks were lost in changed blocks | 60 random combinations of changes were compiled for real and compared with the model |
| about 07:00 | rows with savings 0 were put into class -1; the place of one row was random | the card and a plain Python version differed in a few of 18,000 random states |
| 07:33 | the exporter silently dropped wordings that touch the same rows as another one | energy stayed at 7.2 although a solution was known to exist |
| 08:27 - 08:45 | the extra piece of a parked value was missing in front of the second list; wrong pieces for two of three wordings of the limits | comparison of the piece lists of model and compiler for random texts |
| about 09:50 | two values that share a variable were allowed to be separated without the additional row | real compiles |
| 13:30 | order of the strings of pieces reversed | the predicted orders of real texts appeared only backwards |
| 12:45 and later | rule for unused initial values (`int i = 0;`) first described wrongly | 40 random compiles: 39 right after the correction |

**The most expensive pattern:** test problems that are made *with the model* cannot show an error *of the model*. The search solved all artificial problems and never the real one; this was read as "the original text is outside of the family", but the reason was the model.

**Rule since 08:45:** before a new version of the model may be used, it must predict the orders of 24 to 60 random texts that are compiled for real. The final version was right for 60 of 60 and 48 of 48 [T].

**A remaining error.** Close to the solutions the final model is not perfect. For the private archive all 688 states that the control runs and the repeated search had written down were compiled: 161 that the model calls complete and 527 near ones [M, `experiments/model_check` [private]].

| names made during register allocation | states | order of the 20 objects as predicted |
|---|---:|---:|
| 38, as the model assumes | 522 | 440 (84 %) |
| 39 to 42 | 166 | 7 (4 %) |
| all | 688 | 447 (65 %) |

The length of the first list was right in all 688. Of the 161 "complete" states 93 (58 %) really have the wanted order. For the 82 misses with the right number of names no single cause was found: the parked value `who2` occurs in 37 of them and in only 25 of the 440 right ones, but the states of one run are similar to each other, so this is
weak evidence.

The same model had been right for 60 of 60 *random* texts. The explanation [R]: a search looks for states with a good score, and a state that the model judges too kindly has a good score. The search collects the errors of the model. Random tests are necessary, but they do not show how good the model is at the place where the search ends.

---

## 4. Wrong conclusions from right data

1. **"Ten rows are missing."** A fit over 380 hypotheses named a place where about ten names seemed to be missing. 48 artificial problems with random shifts gave the same kind of picture (best values 17.8 to 37, the real one 21.9 to 22.9) [T]. The statement had no
   significance. *A best value out of many hypotheses must be compared with the best value of the same procedure on random data.*
2. **"The value lives in the main variable."** A test with 60 texts for each division said that four values must be in the main variable. This was true for one of the four. It excluded the later solution from all enumerations.
3. **"`level` and `code` are variables of their own."** Never tested, because it seemed obvious. In both main solutions `level` or `power` shares its variable with other values; this possibility entered the search at 15:17.
4. **Forced orders as a test.** The compiler can be made to use a prescribed order. Some wordings were called wrong because of this test; they only change the number of rows and are harmless. Random orders are the fair test.
5. **"Both texts have 38 pieces, so the original has 38."** Written down on 22 December, 19:00, after two solutions. Two hours later five byte-exact texts with 27 pieces were known. Properties of found solutions are properties of the search.
6. **"What can be read in the instructions is proven."** Some statements about the source that were first called proven were not: several ways of writing give the same instructions. The corrected list is in [PROVENANCE.md, section 4](PROVENANCE.md#4-what-is-known-about-the-original-source).

---

## 5. Scores without a slope

The number of names at the right place looks like a natural score. For this problem it is nearly useless as a guide:

* one more or one fewer name anywhere displaces 14 to 22 of 22 objects [M];
* 19 of 20 is impossible, because one wrong name displaces a second one;
* states with 18 right names appear often. In about 1,150 short runs always the same one came back ("`dice` and case 72 exchanged"). All combinations of up to three changes around 361 near states were tried: 0 solutions [M]. The solutions that were found later are elsewhere.

What worked: the average over neighbouring declaration orders ([MATHEMATICS.md, section 7.3](MATHEMATICS.md#73-score)), and changes that keep the number of names.

---

## 6. Complete enumeration

About five hours and 5.3 x 10^13 comparisons were used for families of 10^6 to 10^13 texts. The families were chosen for being *natural*: one or two variables, similar cases written alike, `level` and `code` separate. None contained a solution. The first solution has two
variables, 17 values inside their cases, others in `i`, `level` sharing `rank`, `code` sharing `count`, and twelve parked values.

* Even an endless enumeration of such families would have helped only if the original was in one of them. Chance hits cannot be expected below about 10^18 texts ([MATHEMATICS.md, section 8](MATHEMATICS.md#8-why-there-are-many-solutions)).
* The enumeration had one lasting use: the programs of that phase were the exact reference for the faster ones later.
* One run took 70 GB of main memory because all jobs were built before the first one was started, and had to be stopped. Generate jobs in a stream.

---

## 7. Search runs that were too short

The most instructive failure. At 17:17 everything that was needed was available: right model, right region, good moves, good score. The first complete order came at 17:37 by luck (1 of 312 short runs) and then none in about 1,150 further runs over 35 minutes. At 18:14 the same computing time
was divided differently, one long run instead of 20 short ones, and a complete order appeared at once; 18 more within four minutes (table in [GPU_SEARCH.md, section 5](GPU_SEARCH.md#5-how-long-to-cool)).

**Lesson.** Before changing the model or the region, change the length of the cooling by a factor of 2, 4, 8, 16 at constant total time and compare the distribution of the results. This test takes three minutes.

---

## 8. Neural networks

* `inf2b` (more unknown quantities at once) learned too slowly and was stopped at 12 % accuracy.
* `inf4a` (which value in which variable) was hardly better than the prior and became worse at the end of the training.
* `inf3a` used its training data about four times. Its probabilities are too high; the new test made for the private archive shows 76 % where it states 80 to 90 % [M, table in [NEURAL_NETWORK.md, section 6](NEURAL_NETWORK.md#6-accuracy-and-reliability)].
* The most probable answer "38 pieces" excluded byte-exact texts with 27 pieces.

---

## 9. Other ideas that led nowhere

* **Other options or another version of the compiler.** 132 of the 135 functions of the same file were already byte-exact with the same options before this work [M]; there was no reason to doubt them. The lead nevertheless compiled the file with all other compatible options; the lists of this function stayed the same [T].
* **Dungeon Lords.** The user pointed out that a later game uses the same engine. The demo contains a relative of the function (2,032 bytes at 0x41c6a0), but it was rewritten. It confirmed habits of the authors (function-wide `int i`, a small dice class), not a single statement.
* **The Open Watcom source as a substitute for experiments.** It explains the sort, the keys and the ties. It does not contain the numbers that matter here: how many names a wording creates and where. These had to be measured.
* **An order "that everybody would write" for the declarations.** With natural declarations and natural values no solution was found. The first byte-exact text had an unnatural division of the values; more natural ones were found by walking through 269,287 solutions.

---

## 10. General lessons

1. Read the notes and private attempts of predecessors first.
2. Separate the stages: statements, registers, slots. Prove the end of a stage before starting the next (forcing the order in the compiler did this).
3. Test the model with random real compiles, not with problems made by the model.
4. Give every search a hidden test problem and state its success rate together with the negative result.
5. Compare a "best of many" with the same procedure on random data.
6. Vary the length of the annealing before anything else.
7. Do not trust closeness in a chaotic problem.
8. Write down what a number is: measured, estimated or remembered. Several statements in the first notes had to be corrected because this was missing.

[private]: README.md#private-supporting-evidence
