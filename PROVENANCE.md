# Provenance: sources, credit, confidence

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)). Times are local times of the machine, year 2026.

The most important sentence of this file: **the text compiles to the original bytes; it is not the original text.** Section 4 says which parts of it are supported by evidence.

---

## 1. Historical evidence

| source | what it tells us | what it does not tell us |
|---|---|---|
| `deep6.exe` v1.0 from the publisher's patch archive (`wwpatchv1_0.zip`, sha256 `dbaf7475...`; executable `0bd07696...`) | every byte of the function; reference of this work | |
| `deep6.exe` as sold later (`bff2964a...`) | 365 bytes in 15 other functions were edited by hand (mouse, CD check). `SpellCollide_` is identical in both files [M] | |
| Watcom debug trailer inside the executable (version 3.0) | path of each source file (`d6\work\combat.c`, drive letter omitted), names and addresses of functions and global variables, including `static` ones | **no** local variables, **no** types, **no** line numbers: these parts are empty in all modules [M, the decoder asserts it] |
| Watcom C 10.6a | which text gives which bytes | |
| Open Watcom source, revision `8aa2fe30...`, fetched 21 Dec 16:54 | names and purpose of the passes, comparison keys, gap rule | it is a later version; details were accepted only when 10.6a behaved the same way |
| 132 of the other 134 functions of `combat.c`, already byte-exact | habits of the author, types of the shared data | nothing about this function directly |
| `dlords.exe` of the Dungeon Lords 1.0 demo (same developer, later, another compiler) | a relative of the function at 0x41c6a0 with 2,032 bytes; it was rewritten, so it gives only habits | no slots, sizes or registers |

Names such as `SpellCollide_`, `OKHasTrait`, `FocusValue`, `gPartyI` are historical (the compiler added the underscore behind functions). Names such as `amount`, `dice`, `level` and all field names are inventions of this and the earlier work.

---

## 2. Who did what

"Lead" and "agents" are instances of a language model (Claude Opus 5.6 in Claude Code). They wrote the programs, ran them and drew the conclusions. The human directed the work.

### 2.1 The user (human)

| time | decision or idea | effect |
|---|---|---|
| Sept - 20 Dec | started the project, collected executables and compilers, ran an earlier campaign with another model | everything here is built on it |
| 21 Dec 23:08 | gave the project to this model, goal: every function byte-exact with the original compiler | set the standard "exact bytes", not "similar" |
| 21 Dec 23:34 | parallel agents | |
| 22 Dec 00:26 | the biggest open function gets its own agent | that agent solved `SpellCollide_` 18 hours later |
| 22 Dec 02:04 | priority: 100 % of `SpellCollide_` | the work was not stopped at "all statements right" |
| 22 Dec 03:09 | both graphics cards and the full machine may be used | the GPU programs start here; the lead's first one ran before 04:00, the solver's at 05:14 |
| 22 Dec about 03:59 - 04:06 | found the v1.0 patch, made its executable the reference | clean target. No effect on this function, its bytes are the same in both |
| 22 Dec 05:44 | proposed to study the compiler executable itself: register allocation and tie-breaking | the lead had started that on 21 Dec 17:07 for another function; the proposal confirmed the direction. The passes were read in the disassembly at 14:49 |
| 22 Dec 05:53 | proposed to learn the author's habits from functions that already match | habit study at 05:56 (section 4.3). The registers became right at 07:58 with *one uniform habit in all cases*. The solver had tried uniform habits before (03:17), with a model that still had an error. How much the study helped was not measured |
| 22 Dec 06:30 | leave the RTX 3090 and one agent on `SpellCollide_`, move the lead to the drawing functions, "breakthroughs there might eventually help" | this is what happened: seven findings were passed on ([GENERALIZATION.md, section 2](GENERALIZATION.md#2-findings-that-moved-between-functions)) |
| 22 Dec 06:42 | pointed to the Dungeon Lords demo | relative found, but it was rewritten |
| 22 Dec 19:00, 19:01 | this documentation; "preserve the neural network and GPU solver before anyone starts cleaning them up" | the original files were copied and locked first |

### 2.2 The earlier campaign (12 - 20 December)

Another AI agent (according to the user GPT 6.3, run through Codex). For this function: first compiled version (13 Dec), version with 12,263 bytes and proven behaviour in 5,514 emulated cases (19 Dec), private texts down to 207 different bytes with the right size (20 Dec). Most statements of the final texts come from here: 3,025 of 3,225 instructions were already equal, and case 98 had its nested choice. For the project: identification of compiler version and options,
decoding of the debug trailer, comparison with filled link fields, build rounds. Files: `archive/original/project/earlier_campaign` [private].

### 2.3 The lead

* Native loader and logging hooks for the compiler image (21 Dec 17:02 - 17:12, made for `ExecuteEventCode_`), comparison and search tools in `archive/original/lead` [private].
* In this function: the wording of the limits in 93, 98, 102 (`n = limit < n ? limit : n`, sent 05:34; part of both final texts), the test that case 98 needs its nested choice (05:54), the exact rule for pieces of split variables (06:14), the first exhaustive GPU search of the slot order.
* The findings from the drawing functions (06:57 - 17:43).
* Decision to hand the function over completely (06:30), verification under Wine, landing (18:22).
* Wrong hints: "7 to 11 more rows before case 42" (withdrawn), restriction to too narrow families.

### 2.4 The solver agent

* Statements right within 75 minutes (01:45), proof by forced order of service.
* Table of effects of 11,093 single changes; models of the register list and the name lists; the place of the doubled `else` (07:33); all registers right (07:58).
* All annealing programs, the score, the calibration with hidden problems, both networks, the long schedule, the first exact text (18:19), the walk through solutions and text B (18:34).
* The account `HANDOVER_SpellCollide.md` [private], on which [FAILED_APPROACHES.md](FAILED_APPROACHES.md) and parts of the other documents are based, and the tests in sections 4.1 and 4.2.

### 2.5 Other agents

They worked on other functions. Used here: the reading of the last sort as equations, fast search programs for few objects, the observation that branches were written twice in monster functions.

### 2.6 Automated search

The final values in the text (which value in which variable, order of the declarations) were not chosen by a person or a language model. They were found by population annealing on a graphics card. A network supplied two of the outer parameters ([NEURAL_NETWORK.md, section 8](NEURAL_NETWORK.md#8-did-it-help), for its measured share).

---

## 3. Time

| time (22 Dec) | state |
|---|---|
| 00:27 | start with the text of 19 Dec (12,263 bytes) |
| 01:45 | all statements right |
| 07:58 | all registers right, 182 wrong slots |
| 08:00 - 12:40 | exact enumeration, no solution |
| 12:42 - 16:44 | annealing with score, no solution |
| 16:43 - 17:34 | networks |
| 17:37 | first complete slot order in the model |
| 18:19:42 | first byte-exact text |
| 18:34:24 | text B |

About 18 hours. Machine: one RTX 3090 most of the time, an RTX 3060 at times, 3 to 5 processor threads.

---

## 4. What is known about the original source

### 4.1 Supported by the instructions

Test [M, files `forms_exact2p.txt` and `forms_orders.txt` in `archive/original/later_additions/agent_a5/work/handover/tests` [private]]: one place of text B is written in another way and compiled with 60 random orders of all equally ranked names. If the place never becomes right in any order, the other spelling is excluded.

| place | excluded spelling | right in 60 orders (final spelling) |
|---|---|---|
| 93, 98, 102: rank of the monster | `if`/`else` instead of `?:` | 0, 0, 0 (33, 35, 26) |
| 93, 98, 102: number | `if`/`else` instead of `?:` | 0, 0, 0 (33, 35, 26) |
| 93, 98, 102: kind of monster | in a variable of its own instead of the loop counter | 0, 0, 0 (33, 35, 26) |
| 90 | value directly in the call | 0 (12) |
| 104 | three zeros in one chained statement | 0 (60) |
| 1007 | `gPartyI[i]` kept in a variable | 0 (60) |

Also [T, 16 orders each]: case 98 needs the nested `Random(3) ? (Random(2) ? 3 : 7) : 200` (nine other wordings failed), case 104 needs `amount % 7 + amount / 7` without `dice.count`.

Limit: a spelling is excluded only against the ones that were tried.

### 4.2 Not proven

| place | equally possible |
|---|---|
| 93, 98 limit; 102 limit | `else if (n > limit) n = limit;` or `?:` |
| 102, last choice | `if`/`else` |
| 42, 1001, 1022 | second value in another variable |
| 55, 1018 | value directly in the call |
| 1005 | value through a variable |
| 1020, 1037 | one condition with `&&` instead of the last branch written twice |
| head | grouping of the first statements |

These places are fixed only *together*: with the rest of the final text only the final spelling gives the right number of names. Another change elsewhere could balance it.

Only possible, certainly not unique:

* all names of local variables;
* which variable holds which value; sharing of `level` with other values;
* order of the declarations; variables inside a block;
* values parked in a variable before the call;
* the number of 38 pieces: five exact texts have 27;
* the length 1,296 of the first list: all exact texts have it, but nearly all searches with solutions were restricted to it. Well supported, not proven.

Oddities that the search left behind and that nobody should read as history: `n = level / 3; value = n + 1;` in A, `i = FocusValue(caster, 2) - 2;` in B.

### 4.3 How much can machine code tell? A measurement

In 131 byte-exact functions of the same file one spelling at a time was changed and compiled (8,435 changes, tool `scratchpad/hab/habits.py` [private]) [M]:

| change | function stays exact | function changes |
|---|---:|---:|
| array index instead of pointer arithmetic, or the reverse | 924 | 0 |
| `a && b` to nested `if` | 106 | 0 |
| `else` added after a branch that leaves | 225 | 1 |
| comparison with zero written out | 367 | 4 |
| order of two declarations | 136 | 9 |
| prefix, postfix, `+= 1` | 122 | 43 |
| cast added or removed | 950 | 302 |
| operands exchanged | 519 | 156 |
| one variable divided into two | 161 | 106 |
| two variables joined | 42 | 201 |
| nested call to variable | 309 | 479 |
| variable to nested call | 11 | 102 |
| `?:` to `if`/`else` and back | 4 | 25 |
| two statements exchanged | 72 | 1,158 |
| comparison `< n` to `<= n - 1` | 5 | 244 |

So machine code of this compiler keeps the order of statements, comparisons and most helper variables, and loses array notation, nesting of conditions and mostly the order of declarations. In a function with hundreds of equally ranked temporaries this changes: there the order of the declarations is visible, but only as one of many
possible causes.

**Support from sister functions** [M, same data]. In `CheckSpellAccum_`, which matches and belongs to the same file, the author wrote `amount = FocusValue(caster, DamageDice(2, 5, 10) * 1000);`, and the machine code changes if the dice are put into a variable first. The final texts of `SpellCollide_` use this
form in all cases of that kind; so this habit is supported by a second function. The other habit, the result of `FocusValue` in a variable before `AddEnchant`, is not: `RadialParty_` works with both forms.

### 4.4 Why different texts give the same code

1. **Many texts, one intermediate form.** Names, declaration lines, `&&` or nested `if` disappear in the front end.
2. **Many intermediate forms, one order.** The sorts depend only on the number of names, their keys and their order. Different divisions of the values can give lists of the same length with the wanted order (measured: 6 different starting orders in 18 exact texts).
3. **Many orders, one result.** Of 1,370 names in the last list only 22 need a certain place; the others are in registers or have free places.

By counting: the wanted order carries 61 bits, the freedom in writing far more than that ([MATHEMATICS.md, section 8](MATHEMATICS.md#8-why-there-are-many-solutions)). Therefore many solutions *must* exist, and a solution found by search is most probably not the original one.

---

## 5. Confidence in the main statements

| statement | confidence | reason |
|---|---|---|
| texts A and B compile to the original bytes | certain | compared byte by byte, two hosts, independent program |
| same behaviour as the original function | certain, for this function in this executable | identical code; the called functions are not part of the statement |
| compiler version and options | very high | whole libraries and thousands of functions agree |
| rules of the three sorts | very high | replay equal in all rows for 18 texts and in random tests |
| rule which registers are reused and served first | high for this function | predicted hundreds of texts; not tested as widely as the sorts |
| table of effects (`soft.tab` [private]) | high for the final style | right in most random texts, rare misses near solutions |
| length 1,296 in the original | medium to high | network 0.81 (calibrated), all solutions; partly circular |
| 38 pieces in the original | low | counterexamples exist |
| one style in all cases in the original | medium | registers became right only with it, but other combinations were not covered completely |
| text A or B equals the original text | very low | see 4.4 |

---

## 6. Corrections of earlier statements

Statements that were made during the work and are wrong. They are listed because they still stand in the archived notes [private].

| earlier statement | correct |
|---|---|
| "else twice in 1020 and 1037", "1005 directly", "both values of 42, 1001, 1022 in one variable" are proven | not proven, only fixed in combination |
| "solving for the registers alone has 0 hits, so the text is outside" | the model had an error |
| "a solution needs 38 pieces" | 27 is possible |
| "the network cannot give anything because the order is flat" | the length was predictable, single values were not |
| "without the network's hints the search finds nothing" (not said, but suggested by the first control runs) | one control run without any hint found complete orders (`experiments/control_runs` [private]) |
| `inf2b` was trained with the options in its log name | options recovered by calculation, [NEURAL_NETWORK.md, section 4](NEURAL_NETWORK.md#4-training-data) |
| length formula in the solver's account | two values were missing (49 and 92); corrected in `verify/model/length.py` [private]; the right formula is in [MATHEMATICS.md, section 6](MATHEMATICS.md#6-the-length-of-the-first-list) |
| the doubled `else` branches were found independently of the drawing functions | the idea had been passed on 25 minutes before; the solver's notes call it "hint 2" |

---

## 7. Rights and distribution

This is a technical description, not legal advice. *(Section rewritten for the public edition; the table of the private version is kept with one more column.)*

| part | owner | in the private archive | in this edition | may be passed on? |
|---|---|---|---|---|
| game executable, original bytes | rights holder of the game | no, only hashes, addresses and sizes | no, only hashes, addresses and sizes | no |
| Watcom C 10.6a | successor of Sybase/Watcom | no, only hashes | no, only hashes | no |
| files of Open Watcom | Sybase Open Watcom Public License 1.0 | yes, unchanged, with licence text, as evidence | no, only a link; the sort routine is quoted in a rewritten form of 15 lines | under that licence |
| reconstructed C text | derived from the game by reverse engineering | yes | no; single lines and lists of variable names are quoted where a finding cannot be explained without them | **not covered by CC0, not released here.** The legal position is unclear and depends on country and purpose |
| disassembly of the original function | as above | yes, as quotations and in tool logs | no listings and no byte dumps; instruction patterns and stack offsets only | check before publishing |
| own programs, network weights | the project | yes | no; new short example programs instead | decision of the user |
| documents, figures, example programs of this edition | the project | documents and figures | yes | **yes, under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)**; chosen by the owner of the project on 22 December 2026 |

CC0 can cover only what belongs to the project. Quoted single statements and variable names of the reconstructed function and the shortened sort routine of Open Watcom keep their own status.

What was done for this edition:

* *Personal data.* The documents and figures were searched for login name, computer name, folder names of the machine, mail addresses, network addresses, hardware numbers and session numbers; they contain none. The names in the texts are those of published authors, of the credited designer of the game and of
public software projects.
* *Parts of the game.* The one longer source excerpt (a difference of five lines) has neutral names now. The drive letter of the historical source path is omitted.
* *Technical content.* No derivation, measurement, failed attempt or limitation was removed. What was added is marked with "added for the public edition".

---

## 8. Missing evidence

* Logs of about 40 early programs were overwritten or never written; their numbers are marked [T].
* Training data of the first networks: seeds from the clock.
* The first version of the training program of `inf2a`.
* Exact time spent by the graphics cards: only the times in the logs, no total was recorded.
* The conversations themselves are not part of the archive. `archive/correspondence/` [private] contains the technical messages between lead and solver.

[private]: README.md#private-supporting-evidence
