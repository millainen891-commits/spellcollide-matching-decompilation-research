# Mathematics of the problem

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)). Proven statements are marked **Lemma**, **Proposition** or **Theorem**. That a pass of Shell's sort with a fixed distance sorts
interleaved chains is textbook knowledge; no novelty is claimed for anything here.

---

## 1. The matching problem

Let

* `S` be the set of C texts of one function (with the rest of the file fixed),
* `C : S -> O` the compiler with fixed version and options, `O` the object code with its link fields,
* `R : O -> {0..255}^n` the linking step: every field that refers to a symbol is filled in with the address that this symbol has in the original executable,
* `b` the `n` bytes of the function in the original executable. Here `n = 12,269`.

**Matching problem.** Find `s in S` with `R(C(s)) = b`.

There is no mask: with the addresses of the original symbols every byte of `R(C(s))` is known. In `SpellCollide_` 431 fields of 4 bytes are filled this way (291 relative,
140 absolute) [M]. A comparison that ignores these fields would be weaker, because it would accept a call of the wrong function.

`R o C` is not injective. Write `s ~ t` if `R(C(s)) = R(C(t))`. A solution of the matching problem is an element of the class of the original text, **not** the original text.
How large this class is, is the subject of section 8.

### 1.1 Splitting the problem

For a text `s` let `I(s)` be the sequence of instructions without registers and stack offsets, `r(s)` the registers and `z(s)` the stack slots. The work on this function had three stages:

1. `I(s) = I(b)`: statements right [M: reached at about 01:45 on 22 Dec 2026, shown by forcing the order of service in the compiler],
2. `r(s) = r(b)`: registers right [M: 07:58],
3. `z(s) = z(b)`: slots right [M: 18:19].

In stages 2 and 3 only changes of the text are allowed that keep `I` ("neutral" changes). `r` and `z` depend on `s` only through the lists of names of the compiler and their sorts.

---

## 2. Notation for the sort

A list `a_0 ... a_(n-1)`; a relation "before" that is a strict weak order given by a key. Two entries with equal keys are *equal*. The gaps are

```
g_0 = floor(n/2),   g_1 = floor(g_0/2) + 1,   g_2 = floor(g_1/2),   g_3 = floor(g_2/2) + 1,  ...   until the value is 1
```

(the added number alternates 0, 1, 0, 1, ...). For each gap the compiler repeats passes `i = 0, 1, ..., n-g-1` and exchanges `a_i` and `a_(i+g)` if `a_(i+g)` is before `a_i`, until
a pass makes no exchange.

**The sequence ends.** For `g >= 3` both `floor(g/2)` and `floor(g/2) + 1` are smaller than `g`; 2 is followed by 1 or by `2, 1`.

---

## 3. What one gap does

**Lemma 1 (chains).** With a fixed gap `g`, the passes sort each chain `a_r, a_(r+g), a_(r+2g), ...` (`0 <= r < g`) by the key, and equal entries of a chain keep their order.

*Proof.* An exchange concerns places `i` and `i + g`, that is two neighbours of one chain. Call a pair of entries of a chain inverted if the later one is before the earlier one. An exchange
swaps two inverted neighbours; the order of every other pair stays as it was, so the number of inverted pairs falls by exactly one. Therefore the process ends. At the end no two neighbours are inverted; as the order is a
strict weak order, the chain is sorted. Two equal entries are never an inverted pair, and no exchange changes the order of another pair, so they keep their order. QED

**Corollary.** The result for one gap is the same as if each chain were sorted with any stable algorithm. This is the short form used in the replay program (`verify/model/replay.py` [private]; a public one is in [COMPILER_MODEL.md, section 13](COMPILER_MODEL.md#13-reference-implementation)):

```python
for g in gaps(len(a)):
    for r in range(g):
        a[r::g] = sorted(a[r::g], key=key)          # sorted() is stable
```

**The whole sort is not stable.** Example with 9 entries, `x` smaller, `A ... H` equal; gaps 4 3 1:

```
start   A B C D E F G H x
gap 4   x B C D A F G H E        chain 0 = A E x  becomes  x A E
gap 3   x B C D A F G H E        nothing to do
gap 1   x B C D A F G H E        A has moved behind B C D, E behind F G H
```

The one entry with another key has changed the order of equal ones. In a list with 1,370 entries and 40 entries of other sizes this happens in every step.

**Lemma 2 (projection).** Let the entries be divided into marked ones `M` and others `U`, and let every `u` in `U` be before every `m` in `M`, or every `m` before every `u`. Then the places of the marked entries after
the sort depend only on `n`, on their places before the sort and on their keys. They do not depend on the entries of `U`.

*Proof.* For one gap and one chain with `L` places, `k` of them marked: by Lemma 1 the marked entries end at the last `k` places (or the first `k`) in the stable order of their keys. `L` depends on `n`, `g` and `r` only.
So the places of the marked entries after this gap are a function of their places before. The claim follows by induction over the gaps. QED

The same argument gives: if the keys fall into classes `c_1` before `c_2` before ... , the places of the entries of the classes from `c_j` on depend only on these entries.

**Use.** Three sorts can be followed with a few rows instead of 1,370:

* first and second sort: the 114 (129) rows that wait for a register are the marked ones. Everything else follows in falling order of its number;
* last sort: the 22 objects with a size of at least 12 are the marked ones. Whatever the 1,348 smaller names do among themselves does not matter.

Programs for both cases are in [GPU_SEARCH.md, section 3.6](GPU_SEARCH.md#36-the-two-fast-sorts-as-programs).

This reduces the last sort from tens of thousands of comparisons to 22 rows times 11 gaps, and it is the reason why millions of texts per second could be tested.

---

## 4. Chance level

**Theorem 1 (exchangeability).** Let `k` entries have equal keys. If their labels are assigned to their places by a uniformly random permutation that is independent of everything else, then every one of the `k!` orders of the labels
after the sort has probability `1/k!`.

*Proof.* The sort decides by keys and places only. For given places and keys it maps the `k` places before the sort to `k` places after the sort by a fixed bijection. The final order of the labels is the
composition of a uniformly random permutation with this bijection and is uniformly random. QED

Numbers for this function [E: a random text is treated as a random assignment]:

| | orders | bits |
|---|---:|---:|
| 19 structure copies | 19! = 1.216e17 | 56.8 |
| with the variable `dice` | 20! = 2.433e18 | 61.1 |
| with `result` above `message` | 2 x 20! | 62.1 |
| registers of the whole function | - | about 79 [T, estimated from the share of random orders of service that give the right registers in each part of the function] |

`dice` is not a full member of the random group: it stands behind the copies in front of the last sort in all exact texts seen [M]. The true chance level lies between the first two lines.

**How many names are right by chance?** The number `K` of names at the right place in a random order of 20 has mean 1 and variance 1, and

```
P(K = k) = C(20,k) D(20-k) / 20!          D(m) = number of permutations of m things without a fixed one = 1, 0, 1, 2, 9, ...
P(K >= 16) = (43,605 + 2,280 + 190 + 0 + 1) / 20! = 1.9e-14
P(K = 19) = 0                             one wrong name always displaces a second one
```

The annealing reached 16 to 18 right names within seconds [M]. That is far from chance; it shows that the search uses the structure, and also that 18 of 20 is no sign of being near a solution (see
[FAILED_APPROACHES.md](FAILED_APPROACHES.md#1-overview), number 9 of the table, and [section 5](FAILED_APPROACHES.md#5-scores-without-a-slope) there).

---

## 5. Sensitivity

**Proposition 1.** One more row without a register and without memory is inserted into the first list. At most `m + 4` different orders of the 22 objects can result, where `m` is the number of rows that wait for a register.

*Proof.* The length grows by one, so the gaps are the same for all places of insertion. By Lemma 2 the final places of the marked rows depend only on how many marked rows stand behind the new row (these move
by one place). This gives `m + 1` cases. The objects `dice`, `result` and `message` are not marked in the first two sorts; their places depend on whether the new row has a higher or a lower number than they have, which divides at
most three of the cases again. QED

Measured with the replay for the two main texts [M, `verify/model/replay.py --avalanche` [private]]. One row with savings -1 is inserted at each place of the first list in turn, and all three sorts are repeated:

| | A (landed) | B |
|---|---:|---:|
| places of insertion tried | 1,297 | 1,297 |
| places that leave the order unchanged | 0 | 0 |
| different orders (bound of Proposition 1: 118) | 80 | 84 |
| displaced objects of 22: smallest / median / largest / mean | 14 / 18 / 22 / 17.5 | 14 / 19 / 22 / 18.0 |

One name too many *anywhere* in a function of 12 KB displaces most of its stack objects. This is the "avalanche" that makes the last step so hard, and it is also useful: a text with the right order has, with very high
probability, the right number of names.

---

## 6. The length of the first list

For the family of texts that was searched, measured by compiling each change and added up [M]:

```
N = 1300 + dN + sh + S4 + con
```

| term | value |
|---|---|
| `dN` | (number of variables of the whole function that take part: value variables in use, `i`, `rank`, `count`) - 4 - (how many of `level`, `skill`, `code` share one of these variables) |
| `sh` | -1 for each of the values of the cases 54, 74, 91, 49, 92 that lives in a variable of the whole function; +1 for each other value with a variable inside its case (case 42 counts once); -1 for each parked value; +3 for each of `i`, `rank`, `count` declared inside the cases 93, 98, 102; +1 for an own `i` in case 1007 |
| `S4 + con` | names and constants of the wording of the cases 93, 98, 102 (table `sty` in `verify/search/soft.tab` [private], between -3 and 0) |

A *parked value* is a part of an expression that is stored first: `x = level / 3; amount = x + 1;` instead of `amount = level / 3 + 1;`.

Example, text A (`exact1`): value variables `amount`, `value` and `i`, `rank`, `count` give 5 - 4 = 1; `level` shares `rank`, `code` shares `count`: `dN = -1`. The wording gives -3, and `sh` = 0. `N = 1300 - 1 + 0 - 3 = 1296`. [M: the
compiler makes 1,296 rows; the recorded state is number 10 in `archive/original/scratchpad/wm_a5/a5sc/h1.txt` [private].]

**Check.** `verify/model/length.py` [private] computes `N` from the recorded states: 1,296 for all 263 recorded solutions of the groups with that length and 1,306 for the three solutions of another family [M]. In the check with real compiles
(`experiments/model_check` [private]) the formula was right for all 688 compiled states, with nine different lengths from 1,296 to 1,314 [M].

*Correction:* the first written version of this formula (notes of the solver agent [private]) named only the cases 54, 74, 91 in the first part of `sh`. The table used by the search was right; it contains the cases 49 and 92 as well.

---

## 7. The search problem

### 7.1 State

A state is `x = (h, p, w, l, m, d)`:

| part | meaning | choices |
|---|---|---|
| `h` | home of each of 34 values | one of `nv` value variables, `i`, `rank`, `count`, or a variable inside the case |
| `p` | for each of 21 expressions: not parked, or parked in which variable | 1 + number of variables |
| `w` | wording of the cases 93, 98, 102 | 64 |
| `l` | where loop variables are declared | 9 |
| `m` | which of `level`, `code` share a variable with `i`, `rank`, `count` | 4 x 4 |
| `d` | order of the declarations of up to 17 names | permutation |

Formal size with three value variables: `7^34 x 7^21 x 12! ~ 2^95 x 2^59 x 2^29 = 2^183` [E; an upper bound, many combinations are not allowed or have the same effect].

### 7.2 From a state to an order

```
state -> places of rows in the first list (sum of measured effects of each choice)
      -> bit sets H (savings > 4) and M (savings = 4) over N places
      -> first sort   (Lemma 2, bit-parallel)     -> ranks of the 19 copies among the rows of equal savings
      -> pieces in front: one bit string for each variable, order of the strings = order of the declarations
      -> second sort                               -> places
      -> last sort with 22 marked rows             -> order of the objects
```

### 7.3 Score

The number of right names alone is useless as a guide, because of section 5: almost every step changes everything. The score that worked looks at a small neighbourhood. Let `Omega(x)` be the order of the declarations of `x` (weight 3) and all orders with two variables exchanged (weight 1
each; with more than six variables only neighbours are exchanged), `W` the sum of the weights, `K(o)` the number of right names for the order `o`, and

```
s_i = sum of the weights of those o in which name i is right
J   = sum over o of weight(o) * exp(beta * (K(o) - 20))

score(x) = 1/2 * sum_i log((s_i + 0.15) / (W + 1))  +  1/2 * log(J / W)  -  pen * cost(x)          beta = 1.5
```

* The first term is a log-likelihood as if the names were placed independently ("each name should be right in many of the neighbouring orders"); 0.15 is a smoothing constant.
* The second term rewards orders in which many names are right *at the same time*.
* `cost(x)` measures how unnatural the text is (many variables, values of one kind in different variables, parked values). It has no basis in the compiler. It decides which of the many solutions are found.

A state is a hit if `K(o) = 20` for one `o` in `Omega(x)`. A hit can therefore belong to a neighbour of the printed state with two declarations exchanged.

### 7.4 Population annealing

`R` chains, temperatures `T_l = T_0 (T_1/T_0)^(l/(L-1))`, from 4 to 0.6. At each temperature every chain makes 25 Metropolis steps (accept with probability `min(1, exp((score' - score)/T))`). Between two temperatures the chains
of a group are drawn again with weights

```
w_i proportional to exp( score_i * (1/T_(l+1) - 1/T_l) )            (systematic resampling: one random number for the whole group)
```

This is the population annealing of Hukushima and Iba (2003) and Machta (2010), here with the score instead of an energy and only used for optimisation. Groups ("islands") of 1,024 chains do not exchange anything, so one early favourite cannot take over the whole
population. Measured effect of the number of steps: [GPU_SEARCH.md, section 5](GPU_SEARCH.md#5-how-long-to-cool).

---

## 8. Why there are many solutions

**Expected number.** If the orders of the states behave like independent random orders, a family with `F` states contains about `F / 20!` states with the right order. With the formal size of section 7.1 this is `2^(183-61) = 2^122` [E]. The number is not
meant literally (states are neither independent nor all different as texts), but its size is not in doubt:

* a walk that starts at one solution and only follows solutions collected 269,287 different states with the complete right order in 90 seconds [M];
* 60 of 260 recorded solutions were compiled in 12 neutral wordings each: 7 of them gave at least one byte-exact text [M];
* 18 different texts (`verify/sources` [private]) are byte-identical, checked with an independent program [M]. They have 6 different orders in front of the last sort, 27 or 38 pieces, and the same order behind it [M].

**Bits of evidence against bits of choice.** The machine code fixes about 61 bits (slots) plus about 79 bits (registers) of the choices that leave the instructions alone, together about 140 bits; the family of section 7.1 offers up to 183 bits of choice [E]. So even complete equality of
all bytes cannot single out one text of this family, and the family is only a part of all possible texts.

**Consequence for exhaustive search [R].** A family with 10^13 members and no solution by design contains a solution by chance with probability about `10^13 / 2.4 x 10^18 = 4 x 10^-6`. All complete searches of this work together compared about 5.3 x 10^13 combinations; the expected number of accidental hits is 2 x 10^-5
[M: number of comparisons from 23 log files [private]; E: chance level]. They could succeed only if the original text itself was in the family. The final search succeeded because its family was large enough to contain solutions that have nothing to do with the original.

---

## 9. The neural network as an estimate of a probability

The generator draws a state `x` at random from the family and computes its order `y` with the model. The network `q(t | y)` is trained to predict a property `t` of the state (length, number of pieces, wording, ...) from `y` with the cross entropy.

**Proposition 2.** The minimum over all functions `q` of `E[-log q(t | y)]` is reached at `q = p(t | y)`, and its value is the conditional entropy `H(t | y)`.

*Proof.* `E[-log q(t|y)] = H(t|y) + E_y[ KL( p(.|y) || q(.|y) ) ]`, and the divergence is non-negative and zero only for equal distributions. QED

So the network is a trained approximation of Bayes' rule for a simulator that can only be run forwards ("simulation-based inference", see Cranmer, Brehmer and Louppe 2020). The answer is a probability *under the assumption that the original belongs to the family and that the family is
sampled like the generator does it*.

The test loss gives a lower bound of the information that the order contains about the property: `I(t; y) >= H(t) - loss`. From the logs [M]:

| property | H(t) nats | test loss | information, at least |
|---|---:|---:|---:|
| length N (inf2a) | 3.455 | 1.086 | 2.37 nats = 3.4 bits |
| number of pieces (inf2a) | 3.374 | 1.236 | 2.14 nats = 3.1 bits |
| number of pieces, N known (inf3a) | 1.517 | 1.174 | 0.34 nats = 0.5 bits |
| wording of 93, 98, 102 (inf3a) | 4.158 | 3.174 | 0.98 nats = 1.4 bits |
| form of the loop variables (inf3a) | 0.813 | 0.626 | 0.19 nats = 0.3 bits |
| home of one value: inside or not (inf3a, mean of 34) | 0.431 | 0.410 | 0.02 nats = 0.03 bits |

The order of the stack objects says something about the length of the list and next to nothing about where single values live. That agrees with section 8.

---

## 10. Statistics of the runs

A run is divided into independent groups; `k` of `n` groups found a complete order. Intervals are exact 95 % limits of the binomial distribution (Clopper and Pearson).

| fixed values | groups | with solution | share | 95 % |
|---|---:|---:|---:|---:|
| N = 1296, 38 pieces, wording group (runs of 22 Dec, 18:17) | 192 | 13 | 6.8 % | 3.7 - 11.3 % |
| the same, control runs | 96 | 2 | 2.1 % | 0.3 - 7.3 % |
| N = 1296, wording group | 96 | 3 | 3.1 % | 0.6 - 8.9 % |
| wording group | 96 | 0 | 0 | 0 - 3.8 % |
| N = 1296 | 96 | 0 | 0 | 0 - 3.8 % |
| nothing | 96 | 0 | 0 | 0 - 3.8 % |

All with 320 launches [M]. With 640 launches: all three hints 8 of 48 (original runs), N and wording group 5 of 192, without case 1029 fixed 0 of 96, wording group 0 of 128, N 0 of 32, nothing 1 of 448 [M, `experiments/control_runs/summary.txt` [private]].

One-sided exact tests (Fisher), all runs of both lengths:

| comparison | successful groups | p |
|---|---|---:|
| N and wording group fixed, against not both | 31 of 720 against 1 of 896 | 1.7 x 10^-10 |
| 38 pieces in addition, against without | 23 of 336 against 8 of 288 | 0.015 |
| only control runs: N and wording group, against not both | 10 of 480 against 1 of 896 | 1.9 x 10^-4 |

The ratio of two rare rates: under the null hypothesis the successes are divided like the numbers of groups. With 31 and 1 successes in 720 and 896 groups the ratio is 39; its exact lower 95 % limit is 6.4 (from the Clopper-Pearson limit of 31 of 32).

The groups of one run use the same options but different random numbers and never exchange chains, so they count as independent. The counts at 320 and 640 launches are added only for the tests, not as an estimate of one rate.

---

## 11. Costs

| operation | amount | label |
|---|---|---|
| replay of all sorts in Python, one order | 7 ms | [M, 1,297 orders in 9.3 s of processor time] |
| chain model in C, any order of the declarations | about 17,000 orders per second and core | [T] |
| complete enumeration on the card (last sort only, first two prepared) | up to 7.3 x 10^9 orders per second | [M] |
| annealing step (about 16 orders with all three sorts) | 7.4 x 10^6 per second on an RTX 3090, 3.7 x 10^6 on an RTX 3060 | [M] |
| real compile of the function | 0.17 s | [M] |

[private]: README.md#private-supporting-evidence
