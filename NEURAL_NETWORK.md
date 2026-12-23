# The neural networks

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)).

In short: five networks were trained within 50 minutes on 22 Dec 2026 (16:44 to 17:34); two of them gave useful answers. They learned, only from artificial examples made by the model of the compiler, to look at the order of 20 stack objects and to say
which *kind* of text produces such an order. Asked once about the original function, they pointed to a small region of the search space. Control runs show that the search finds solutions in this region much more often than
without it (31 of 720 groups against 1 of 896). The networks did not find a solution, did not write source code, and the control runs also show that they were not strictly necessary: the final search finds complete orders without them, only much more rarely.

| where [private] | what |
|---|---|
| `archive/original/scratchpad/wm_a5/a5sc/inf1.py inf2.py inf3.py inf4.py` | original training programs |
| same folder, `inf1.pt inf2a.pt inf2b.pt inf3a.pt inf4a.pt` | trained weights |
| same folder, `inf2a.out inf2b.out inf3a.out inf4a.out` | training logs with the answer for the original order |
| same folder, `inf3a.npy` (1.6 GB), `inf4a.npy` (1.0 GB) | stored training data |
| same folder, `gpu/gen.cu`, `gpu/softmk.h`, `libgen.so`, `gpgen.py` | generator of the training data |
| `verify/network/ask.py` | small new program: loads the original weights and asks them again (needs only PyTorch, no graphics card) |
| `experiments/network_check/` | new tests made for the private archive: training options, reliability, simpler models |

A program with the same structure, written for this edition, is in [section 3.1](#31-input-and-structure-as-a-program); how the training data are drawn is in [section 4](#4-training-data), the losses with their weights in [section 5](#5-training).

---

## 1. The question

The model of the compiler answers: *given this text, in which order do the 20 stack objects lie?* The reconstruction needs the opposite direction: *the original has this order; what was the text like?*

A direct inversion is impossible, because very many texts give the same order ([MATHEMATICS.md, section 8](MATHEMATICS.md#8-why-there-are-many-solutions)). But a probability can be learned: draw random texts, compute their orders with the model, and train a network to predict properties of the text from the order. The minimum
of the training loss is the true conditional probability ([MATHEMATICS.md, section 9](MATHEMATICS.md#9-the-neural-network-as-an-estimate-of-a-probability)). This is known as amortised or simulation-based inference (Cranmer, Brehmer and Louppe 2020); related ideas in program synthesis go back to DeepCoder (Balog and
others 2017). No new method is claimed.

Why it was needed [T]: the search had three outer parameters that had to be scanned one after the other: about 50 possible lengths of the name list, 9 forms of the loop variables and 64 wordings of three cases. With short runs nothing showed where to look longer.

---

## 2. Input

20 names, always numbered like this (the names are cases; `42a` and `42b` are the two dice of case 42):

```
index  0  1  2   3   4   5  6  7  8  9  10     11     12    13    14    15    16    17     18     19
name   2  7  20  42a 42b 53 59 72 90 96 1001a  1001b  1015  1029  1005  1016  1018  1022a  1022b  dice
```

The order is given as the place of each name, counted from the lowest address (0) to the highest (19). For the original function [M, read from the executable]:

```
place  17 2  9   3   8   7  5  6  16 18 14     4      13    11    12    15    0     10     19     1
```

From this the program makes 590 numbers:

* 400 numbers: 20 x 20 table "name a is at place p", 1 or 0, multiplied by 4.4 (so that the 20 ones have about the same total size as the other part: `20 x 4.4^2 = 387` against 190);
* 190 numbers: for each pair of names +1 if the first lies above the second, else -1.

The pairs contain nothing new, but they give the first layer the comparison between names directly, and comparisons are what a sort does [R].

---

## 3. Structure

```
 590 numbers
     |
 Linear 590 -> w
     |
     +------------------------------------------+
     |                                          |
 LayerNorm -> Linear w -> 2w -> GELU -> Linear 2w -> w      this block 5 times
     |                                          |
     + <----------------------------------------+
     |
 LayerNorm
     |
     +--> Linear w -> 96     length N of the first list (1262 ... 1357)
     +--> Linear w -> 60     number of pieces of split variables
     +--> Linear w ->  9     where the loop variables are declared
     +--> Linear w -> 64     wording of the cases 93, 98, 102          (inf3a, inf4a)
     +--> Linear w -> 34     for each value: does it live inside its case? (yes/no)
     +--> ...                further questions, see the table
```

Each head gives one number for each possible answer; the exponential function, normalised, makes probabilities of them. Residual connections (He and others 2015), LayerNorm (Ba and others 2016) and GELU (Hendrycks and Gimpel 2016) are standard parts.

| | inf1 | inf2a | inf2b | inf3a | inf4a |
|---|---|---|---|---|---|
| purpose | feasibility | which length N? | the same, more unknowns | with N = 1296: which structure? | with N, pieces and wording fixed: which variable for which value? |
| width w | 2,048 | 1,536 | 2,048 | 1,536 | 1,536 |
| blocks | 4 simple (LayerNorm, GELU, Linear) | 5 | 5 | 5 | 5 |
| outputs in all heads | 216 | 239 | 244 | 456 | 516 |
| parameters [M] | 18,454,744 | 48,502,511 | 85,651,700 | 48,836,040 | 48,928,260 |
| time | 16:44 - 16:46 | 16:47 - 16:54 | 16:57 - 17:03 | 17:07 - 17:17 | 17:22 - 17:34 |

Check of the number of parameters for inf2a: `590w + w = 907,776`; one block `2w + (2w^2 + 2w) + (2w^2 + w) = 9,444,864`, five blocks 47,224,320; last LayerNorm 3,072; heads `239 (w + 1) = 367,343`; sum 48,502,511.

*Remark on the source:* `inf2.py` [private] in the archive is the version of 16:59. inf2a was trained with the version before; the number of outputs shows that the head for the "constants" was added afterwards. No other difference is known.

### 3.1 Input and structure as a program

*Added for the public edition.* Written new from the description above, for PyTorch. With the sizes of inf2a it has exactly 48,502,511 parameters, the number in the table [M].

```python
import torch
import torch.nn as nn
import torch.nn.functional as F


def encode(places):
    """places[b, a] = place of object a in example b, 0 = lowest address"""
    m = places.shape[1]
    table = F.one_hot(places, m).float().flatten(1) * 4.4               # "object a is at place p"
    a, b = torch.triu_indices(m, m, 1)
    pairs = (places[:, a] > places[:, b]).float() * 2 - 1               # "a lies above b"
    return torch.cat([table, pairs], 1)


class OrderNet(nn.Module):
    def __init__(self, objects, width, heads, blocks=5):
        super().__init__()
        self.first = nn.Linear(objects ** 2 + objects * (objects - 1) // 2, width)
        self.blocks = nn.ModuleList(
            nn.Sequential(nn.LayerNorm(width), nn.Linear(width, 2 * width), nn.GELU(), nn.Linear(2 * width, width))
            for _ in range(blocks))
        self.norm = nn.LayerNorm(width)
        self.heads = nn.ModuleDict({name: nn.Linear(width, n) for name, n in heads.items()})

    def forward(self, x):
        x = self.first(x)
        for block in self.blocks:
            x = x + block(x)
        x = self.norm(x)
        return {name: head(x) for name, head in self.heads.items()}


if __name__ == '__main__':
    heads = dict(length=96, late=40, pieces=60, loops=9, inside=34)     # inf2a
    net = OrderNet(20, 1536, heads)
    print(sum(p.numel() for p in net.parameters()), 'parameters')
    answer = net(encode(torch.stack([torch.randperm(20) for _ in range(4)])))
    print({name: tuple(x.shape) for name, x in answer.items()})
```

Output:

```
48502511 parameters
{'length': (4, 96), 'late': (4, 40), 'pieces': (4, 60), 'loops': (4, 9), 'inside': (4, 34)}
```

Every head with one answer out of many is trained with the cross entropy, the heads "inside or not" with the binary cross entropy of each value.

---

## 4. Training data

**Only artificial data.** Each example is a random text of the searched family together with the order that the compiler model computes for it. The networks have never seen the original executable, its order, or any source text during training. The original order is
used only once, after the training, as a question.

How a random text is drawn (`rndstate` in `gpu/softmk.h` [private]):

1. a random permutation of the 17 declarations;
2. a random share between 0 and 1 of values that live inside their case;
3. a random subset of the allowed variables; each other value gets one of them. With probability 0.4 whole groups of similar cases get the same variable, because a person tends to write similar cases alike;
4. a random wording from the allowed list, a random loop form (with probability 0.5; otherwise the plain form 0), random merges of `level` and `code` with other variables, random parked values;
5. rejected if the text is not possible in C or needs another code (`okst`, register rule), or if N or the number of pieces differs from a prescribed value.

These choices are the *prior*. Every probability of the networks depends on them.

**Exact options.** They were not in the log files. The test data have the fixed seed 10^15 and the logs print the entropies of the test data, so the options could be found again: they must reproduce all printed entropies [M,
`experiments/network_check/options.txt` [private]]:

| network | options for the generator | printed entropies reproduced |
|---|---|---:|
| inf2a | `nv=1 te=3 tg=3 mg=9 lv=1 styset=1` (the solver's record adds `nq0=38 nq1=38`) | 4 of 4 |
| inf2b | the same with `nq0=30 nq1=46 pin=-3 virt=4` | 5 of 5 |
| inf3a | `nv=3 xv=7 te=3 mg=9 lv=1 fixn=1296` | 12 of 12 |
| inf4a | `nv=3 xv=7 te=3 mg=9 lv=1 fixn=1296 fixp=38 fixsty=63` | 3 of 3 (the options themselves were seen in a list of processes [T]) |

Meaning: `nv` number of value variables, `xv=7` also `i`, `rank`, `count`, `te` parked values, `tg` parked values in groups, `mg=9` merged variables, `lv=1` all loop forms, `styset=1` only the wordings 63 and 14, `fixn` fixed length, `fixp` fixed number of pieces, `nq0..nq1` random number of late names,
`pin=-3` two constants more or less, `virt=4` up to four unknown extra names.

**Speed of the generator:** about 1 million texts per second for the family of inf2a, about 115,000 per second with N fixed (RTX 3090) [T]; 16.3 million texts in 144 s for inf3a [M].

---

## 5. Training

| | inf2a | inf3a |
|---|---|---|
| optimiser | AdamW, weight decay 0.001 | the same |
| learning rate | rises for 300 steps to 6e-4, then half a cosine to 0 | the same with 5e-4 |
| batch | 65,536 | 32,768 |
| steps | about 990 in 420 s | about 2,070 in 420 s |
| data | about 65 million, each used once | 16.3 million, each used about 4 times |
| test data | 131,072 texts, seed 10^15 | 65,536 texts, seed 10^15 |
| loss | N + late names + 0.5 pieces + 0.2 loop form + 3 x (inside/outside) | sum over all heads with weights 0.3 to 5, see the list below |
| precision, other | half precision with loss scaling, gradient norm limited to 1, `torch.manual_seed(1)` | the same |
| hardware, software | RTX 3090, PyTorch 2.16.0, CUDA 13.5 | the same |

**Losses and weights** *(added for the public edition; read in the private programs [M])*. "Inside" (34 values) and "parked" (21 expressions) are yes/no questions with the binary cross entropy, all others use the cross entropy.

| network | loss |
|---|---|
| inf2b | N + number of late names + constants + 0.5 pieces + 0.2 loop form + 3 inside |
| inf3a | pieces + wording + number of rows with savings 4 + number of heavier rows + 0.5 loop form + 0.5 number of variables with pieces + 0.3 (variable of `level`) + 0.3 (variable of `code`) + 0.5 (place of `dice`) + 0.5 (place of `result`) + 0.5 (place of `message`) + 5 inside + 5 parked |
| inf4a | pieces + wording + 0.5 loop form + 0.5 (variable of `level`) + 0.5 (variable of `code`) + 0.3 (which variable holds the value of case 1029, the "main variable") + 0.5 number of declared names + 0.5 (place of `dice`) + 0.5 (place of `result`) + 0.5 (place of `message`) + 0.3 (place of `skill`) + 5 parked + 5 (role of the variable of each of the 34 values: main variable, inside its case, light variable, `i`, `rank`, `count`, other) |

Learning rate at step `i` and elapsed share `f` of the training time: `peak * min(1, (i + 1) / 300) * (1 + cos(pi * f)) / 2`.

The seeds of the training data come from the clock. A repetition gives data of the same kind, not the same data [M: `int(time.time())` in the programs]. For inf3a and inf4a the data are stored in the archive.

Course of inf2a on the test data [M, `inf2a.out` [private]]:

| seconds | 1 | 41 | 81 | 122 | 162 | 202 | 242 | 283 | 323 | 363 | 404 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| loss for N (without looking: 3.455) | 4.731 | 1.669 | 1.400 | 1.284 | 1.216 | 1.172 | 1.141 | 1.118 | 1.101 | 1.090 | 1.086 |
| N right | 0.9 % | 52.7 % | 59.3 % | 62.6 % | 64.3 % | 65.4 % | 66.3 % | 67.0 % | 67.4 % | 67.7 % | 67.9 % |

![Training of inf2a](figures/training.svg)

**inf2b** had random numbers of late names, constants and unknown names in addition. It reached only 12.4 % after 323 s and was stopped. **inf4a** got worse on the test data after about 180 s (over-training: 10.1 million texts used about 4.5 times); its answers were hardly better than the prior.
Both are kept as failed attempts. A first attempt of inf3a, in which generator and training ran at the same time on one card, made 35 steps in 164 s and was stopped [T].

---

## 6. Accuracy and reliability

New tests with the archived weights on new random texts [M, `experiments/network_check/calibration.txt` [private]]:

| | inf2a, length N | inf2a, pieces | inf3a, pieces | inf3a, wording |
|---|---:|---:|---:|---:|
| new texts | 1,048,576 | 1,048,576 | 262,143 | 262,143 |
| most probable answer right | 67.9 % | 62.1 % | 50.1 % | 13.5 % |
| mean stated probability | 67.9 % | 62.1 % | 53.8 % | 16.4 % |
| right answer among the first three | 85.8 % | 83.6 % | 90.4 % | 30.6 % |

How often a stated probability is true:

| stated | inf2a N | inf2a pieces | inf3a pieces | inf3a wording |
|---|---:|---:|---:|---:|
| 0.40 - 0.60 | 49.8 % | 49.8 % | 47.8 % | 41.4 % |
| 0.60 - 0.70 | 64.7 % | 64.7 % | 58.6 % | 58.3 % |
| 0.70 - 0.80 | 74.6 % | 74.9 % | 66.9 % | 69.0 % |
| 0.80 - 0.90 | 85.0 % | 85.0 % | 76.0 % | 76.1 % |
| 0.90 - 0.99 | 95.3 % | 95.0 % | 88.3 % | 91.0 % |

![Stated and true probability](figures/calibration.svg)

**inf2a is honest: its probabilities are right.** **inf3a exaggerates**, because its training data were used about four times. This was not known during the investigation.

How much of the depth is needed [M, `experiments/network_check/baselines.txt` [private]; rough comparison, 8.1 million training texts and 75 s for each model on an RTX 3060 that was also running a search]:

| model | parameters | steps in 75 s | length right | loss (nats) |
|---|---:|---:|---:|---:|
| always the most frequent length (1296) | 0 | - | 5.1 % | 3.455 |
| linear model | 56,736 | 6,449 | 47.8 % | 1.912 |
| one hidden layer of 1,536 | 1,055,328 | 2,590 | **61.8 %** | 1.324 |
| one residual block | 10,503,264 | 324 | 59.4 % | 1.408 |
| five residual blocks | 48,282,720 | 77 | 49.2 % | 1.846 |
| the archived inf2a (five blocks, 420 s on an RTX 3090, about 65 million texts) | 48,502,511 | 960 | 67.9 % | 1.086 |

The larger models had too little time here, so this is not a comparison of what they could reach. It shows something else: **a network with one hidden layer and one million parameters already gives most of the answer in about a minute.** The deep structure was not needed for the result.

---

## 7. The answer for the original order

[M, logs of 22 Dec; repeated from the archived weights with `verify/network/ask.py` [private]]

| question | network | answer | how to read it (section 6) | the two main byte-exact texts |
|---|---|---|---|---|
| length N | inf2a | **1296: 0.81**, 1297: 0.07, 1306: 0.03 | of 4,491 random texts with an equally strong answer "1296", 81.4 % really had 1296 | 1296, 1296 |
| pieces | inf2a | 39: 0.54, 38: 0.28 | | 38, 38 |
| pieces, N = 1296 given | inf3a | **38: 0.86**, 39: 0.12 | stated 0.8 - 0.9 is true in 76 % | 38, 38 |
| wording | inf3a | 60 54 61 53 37 38 together 0.66 (without looking: about 0.11) | stated 0.60 - 0.72 for this group is true in 58 % | 60, 60 |
| loop variables outside the cases | inf2a, inf3a | 0.86, 0.85 (without looking: 0.80 in inf3a) | says little | yes, yes |
| place of `result` in the declarations | inf3a | last: 0.21 (0.05) | | `result` is last in text B, `message` in text A |
| which value in which variable | inf3a, inf4a | nothing useful | the information is not in the order | |

The certainty of inf2a is that of a normal member of the family: uncertainty 0.95 nats, median of the family 0.98, and only 5 % of random orders are below 1.01 [M]. This was a first sign that the family was right.

**A strong counterexample.** Byte-exact texts with **27** pieces exist (five of them in `verify/sources/more_exact/np27_*.c` [private]). The network gave 27 pieces a probability of 0.0003 [M]. This is not an error of the network. Such texts are very rare among the random texts of the generator, so they are rare in its
answer; but a directed search finds them. *A probability of the network is a statement about the random texts that it was trained with, not about the original author.*

---

## 8. Did it help?

What followed directly from the answers: from 16:54 on only N = 1296 was searched for a long time, from 17:17 on with 38 pieces, and the wordings one by one, then as a group. First complete order at 17:37, first byte-exact text at 18:19.

What was already known: the best text at that time had N = 1296, and a scan with the search program between 15:30 and 16:44 had its best value at 1296 too [T]. The wording group was new.

**Control runs** [M, `experiments/control_runs/` [private]]: the final search again, with and without the hints. A group is an independent population of 1,024 chains.

| fixed in advance | 320 temperature steps | 640 temperature steps |
|---|---:|---:|
| **A** length + wording group + 38 pieces, control runs | 2 of 96 | - |
| A, original runs `lg1` and `gn.log` [private] | 13 of 192 | 8 of 48 |
| **B** length + wording group | 3 of 96 | 5 of 192 |
| **F** the same, but case 1029 free | - | 0 of 96 |
| **C** wording group | 0 of 96 | 0 of 128 |
| **D** length | 0 of 96 | 0 of 32 |
| **E** nothing | 0 of 96 | 1 of 448 |

(Groups with a complete order in the model. All runs that were made with these options are counted, in the order in which they were made; none was left out. `experiments/control_runs/summary.txt` [private] has the full distributions and limits for the control runs.)

![Share of successful groups, control runs only](figures/control_runs.svg)

A, B and C contain a further restriction (`fix=1029:in`, the value of case 1029 lives inside its case) that came from real compiles, not from the network.

What can be concluded:

* **The hints together help a lot.** With length and wording group (A, B, F) 31 of 720 groups were successful, without this pair (C, D, E) 1 of 896 (one-sided exact test p = 1.7 x 10^-10, [MATHEMATICS.md, section 10](MATHEMATICS.md#10-statistics-of-the-runs)). The factor is about 39; the data only guarantee that it is larger than 6.
* **"38 pieces" helps too**: 8 of 48 against 5 of 192 at 640 steps (p = 0.001), 23 of 336 against 8 of 288 in all (p = 0.015). The control runs alone (2 against 3 of 96) could not show it.
* **One hint alone** showed no solution: 0 of 224 groups with the wording group, 0 of 128 with the length. The samples only say "below 1.6 %" and "below 2.8 %".
* **Without any hint the search also finds complete orders.** One of 448 groups had 40 of them (length 1,307, wording 29). The compiler confirmed the order for all 40, but in 120 texts made from them registers were wrong in the cases 2, 42, 72 and 8, and none was byte-exact [M, `experiments/control_runs/without_hints` [private]]. In the original
runs the family `f0.3` of `cl.log` [private], without a length from the network, had one successful group too (length 1,306), also with wrong registers.
* With the hints exact texts are not automatic either: of the solutions of seed 3005 3 of 120 texts are byte-exact, of five other control runs with hints 0 of 450, the closest with 7 wrong bytes [M, `experiments/control_runs/exactness` [private]].

**Time.** At 640 steps the search without hints needed 28 runs of 16 groups for one success: about 17 minutes on an RTX 3090 or 31 minutes on an RTX 3060 [E from one success; the true value can be several times smaller or larger]. With all three hints one run gives between one and four successes. The work on the networks took 50 minutes.

**Judgement [R].** The model of the compiler was indispensable. The long cooling of the search was indispensable (short runs with the same hints failed for more than 1,000 attempts, [GPU_SEARCH.md, section 5](GPU_SEARCH.md#5-how-long-to-cool)). The networks were a large help at the time, because the search was still running with short cooling and gave no direction: they named the
right length, number of pieces and wording group in 50 minutes. Looking back, a longer cooling alone would probably have been enough to find a first complete order in about the same time; but its registers would have been wrong in the only two examples that we have.

---

## 9. Use

The programs, weights and data of this section are not part of the public edition. The command lines are kept because they contain every option of the original runs.

Ask the original networks (any computer with PyTorch, a few seconds; `verify/network/ask.py` [private]):

```
python3 verify/network/ask.py cpu
```

Train again (CUDA card with 12 GB or more; paths in the programs are relative to the folder, so work in a copy or in the workspace of `archive/workspace.py` [private]). These are the original command lines, from the solver's record; arguments: output file, seconds of training, width, options of the generator, number of stored texts in millions:

```
cd a5sc/gpu;  nvcc -O3 -std=c++17 -arch=sm_86 -w -shared -Xcompiler "-march=native -fPIC" -DNVT=16 -o ../libgen.so gen.cu;  cd ..
python3 inf1.py "nv=1 te=3 tg=3 mg=9 lv=1 styset=1" 70
python3 inf2.py inf2a.pt 420 1536 "nv=1 te=3 tg=3 mg=9 lv=1 styset=1 nq0=38 nq1=38"
python3 inf2.py inf2b.pt 540 2048 "nv=1 te=3 tg=3 mg=9 lv=1 styset=1 pin=-3 virt=4 nq0=30 nq1=46"      # stopped after 323 s
python3 inf3.py inf3a.pt 420 1536 "nv=3 xv=7 te=3 mg=9 lv=1 fixn=1296" 16
python3 inf4.py inf4a.pt 300 1536 "nv=3 xv=7 te=3 mg=9 lv=1 fixn=1296 fixp=38 fixsty=63" 10
```

The programs print the course of the training and at the end the answer for the original order. The stored `libgen.so` [private] is the last build (17:18); it was built again whenever the generator got new options.

For another function: replace the generator. Everything else (590 inputs for 20 objects, `m^2 + m(m-1)/2` for `m` objects, the residual body, one head for each question) can stay. What is needed first is an exact model that maps a text to the order; without it there are no training data. See [GENERALIZATION.md](GENERALIZATION.md#3-recipe-for-the-same-compiler-watcom-10x-c).

## 10. Limits

* The networks answer only for the family of texts in the generator. A wrong family gives confident wrong answers. The only protection that was used is the comparison of the uncertainty with random orders.
* The information in the order is limited: 3.4 bits about the length, 1.4 bits about the wording, almost nothing about single values ([MATHEMATICS.md, section 9](MATHEMATICS.md#9-the-neural-network-as-an-estimate-of-a-probability)).
* No test on another function was made.
* No systematic search for the best structure, width or input was made. The sizes were chosen by hand under time pressure [T].

[private]: README.md#private-supporting-evidence
