# How to reproduce the result

> **Public edition.** `[private]` behind a name means *private supporting evidence*: the file is part of the unpublished research archive of this project and is named only to show what a
> statement rests on. "The archive" always means this private archive. The documents can be understood without it. Index and terminology: [README.md](README.md).

Labels: **[M]** measured, **[T]** measured at the time and kept in notes only, **[S]** from a source, **[E]** estimate, **[H]** hypothesis, **[R]** interpretation afterwards
(definitions in [COMPILER_MODEL.md](COMPILER_MODEL.md)).

## 0. What can be repeated with this edition alone

*Added for the public edition.* The five levels of the table below use private programs. The following needs only these documents and what you own yourself.

| you have | you can repeat | where |
|---|---|---|
| Python 3 | all three sorts of the name list, seven tests with the results of the historical compiler | [COMPILER_MODEL.md, section 13](COMPILER_MODEL.md#13-reference-implementation) |
| Python 3 | the two fast sorts that make a search possible | [GPU_SEARCH.md, section 3.6](GPU_SEARCH.md#36-the-two-fast-sorts-as-programs) |
| Python 3 with PyTorch | the structure of the network, checked by its number of parameters | [NEURAL_NETWORK.md, section 3.1](NEURAL_NETWORK.md#31-input-and-structure-as-a-program) |
| a copy of Watcom C 10.6a | the effect itself: a synthetic function, six small changes of its text, the stack order of each | [COMPILER_MODEL.md, section 14](COMPILER_MODEL.md#14-a-synthetic-function-to-test-with) |
| the same, and time | a native host with hooks that shows the lists | [COMPILER_MODEL.md, section 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks) |
| Python 3 and a program built with Watcom | the comparison of an object file with the executable, all link fields filled in | [section 10.4](#104-the-comparison-as-a-program) |
| the game, version 1.0 | that the reference is the same: address, size and hash of the function, see below | here |

```python
import hashlib
import struct
import sys

data = open(sys.argv[1], 'rb').read()
print('file      ', len(data), 'bytes,', hashlib.sha256(data).hexdigest())
pe = struct.unpack_from('<I', data, 0x3C)[0]
sections, optional = struct.unpack_from('<H', data, pe + 6)[0], struct.unpack_from('<H', data, pe + 20)[0]
base = struct.unpack_from('<I', data, pe + 24 + 28)[0]
address, size = 0x004B7BC0, 12269
for i in range(sections):
    virtual_size, rva, raw_size, raw = struct.unpack_from('<IIII', data, pe + 24 + optional + 40 * i + 8)
    if rva <= address - base < rva + raw_size:
        start = raw + address - base - rva
        print('function  ', size, 'bytes at file offset', hex(start) + ',', hashlib.sha256(data[start:start + size]).hexdigest())
```

Call: `python3 reference.py deep6.exe`. Output for version 1.0:

```
file       2304147 bytes, 0bd076969fd9ab78c74cb6a31972c892e67a2b0dcd7fd97721660fa2d58f27c3
function   12269 bytes at file offset 0xa7fc0, e4fc55bb0dc1b6afd6f1c7837dcef39623708933962591ba6349d2cea5fe6805
```

The edited version that was sold later has the same length and another hash for the file, but the same hash for this function [M].

---

## The five levels of the private archive

There are five levels. Each works without the ones after it. Sections 1 to 9 describe them as they are in the private archive, with all options, seeds and expected results.

| level | question | needs | time |
|---|---|---|---|
| 1 | Do the source texts give the original bytes? | executable, compiler, Wine, gcc (32 bit), Python 3 | 1 minute |
| 2 | Is the model of the compiler right? | the same | 1 minute (part of the same script) |
| 3 | Can the search be repeated? | CUDA card with 2 GB or more, `nvcc` | 2 to 4 minutes |
| 4 | What do the neural networks answer? | PyTorch, numpy | 1 minute |
| 5 | Do the original tools still run? | everything above, Python modules `numpy`, `capstone`, `pefile` | minutes to hours |

---

## 1. Not in the archive

For legal reasons neither the archive nor this edition contains the game or the compiler. They contain their hashes.

| file | bytes | SHA-256 |
|---|---:|---|
| `deep6.exe`, Wizards & Warriors v1.0 (reference) | 2,304,147 | `0bd076969fd9ab78c74cb6a31972c892e67a2b0dcd7fd97721660fa2d58f27c3` |
| `deep6.exe`, edited version sold later; **not** usable as reference (365 changed bytes) | 2,304,147 | `bff2964ab38c21f333486fdb6dc0319573d0a0f7756777c15df424ba124ecf6c` |
| Watcom C/C++ 10.6a: `binnt/wcc386.exe` (loader) | 9,216 | `b533dd0b4685cd6e1b32a4dcb2e83624a5bf36d61453af6d171527602c049d7e` |
| `binw/wcc386.exe` (compiler image) | 567,698 | `a257b6a25a95f02b404c4571839297af0a8cd941479f4dd19149ea949fd88c42` |
| `h/stddef.h stdio.h stdlib.h string.h` | | `verify/reference/toolchain.sha256` [private] |

The reference function itself is described in `verify/reference/function.json` [private] (address, size, hash) and `verify/reference/symbols.json` [private] (71 symbols with address and number of uses). The bytes are not included; every step that needs them reads them from the executable of the user.

Put the paths into the environment, or change `verify/config.sh` [private]:

```
export DEEP6_EXE=/path/to/deep6.exe
export WATCOM_106A=/path/to/watcom10.6a          # contains binnt, binw, h
```

---

## 2. Level 1 and 2: verification

The script and the source texts are private (`verify/` [private]). The table shows what a complete check of such a result should contain.

```
cd verify
./verify.sh
```

| step | what happens | expected |
|---|---|---|
| tools | hashes of the compiler files and of all sources and programs | identical |
| 1 | the function is found through the Watcom debug trailer of the executable; address, size, hash | 0x004b7bc0, 12,269, `e4fc55bb...` |
| 2 | both main texts are compiled under Wine (sandbox without network) and natively with the same compiler image | no message |
| 3 | the function is taken out of the object file (OMF) | |
| 4 | 431 link fields are filled in as a linker does it, with the addresses of the original symbols; every byte is compared, also 19 entries of the three jump tables | 0 of 12,269 different, four times |
| control | text A with two declarations exchanged | 36 bytes different |
| 6 | sixteen further texts | 16 of 16 identical |
| 7 | the compiler image is run with a trace of its name lists; the sorts are repeated by an independent program; avalanche experiment | all rows equal |
| end | | `ALL CHECKS PASSED` |

`verify.py` [private] uses only the standard library of Python and shares no code with the tools that found the texts. Section 10 describes how it works.

Log of a complete run: `verify/logs/` [private].

### By hand, without the scripts

On any system that runs the original compiler (Windows, Wine; `binw` also under DOS):

```
set WATCOM=<folder>
set INCLUDE=<folder>\h;<folder>\h\nt
cd sources\A_landed\actor
wcc386 -zq -bt=nt -mf -5r -ox -fp5 -fpi87 -s -zp4 -ot -oe=20 -oa -fo=combat.obj combat.c
```

Then compare `combat.obj` with `verify.py compare <deep6.exe> combat.obj` [private]. The object file under Wine had the hash `cfebbc63...` for A and `41cf69e7...` for B. The hash of an object file depends on paths and time stamps inside; only the comparison of the function counts.

### Why two ways of compiling

`host/host.c` [private] loads the compiler image `binw/wcc386.exe` (a 32-bit program for a DOS extender, W32RUN format) directly under Linux and answers its few DOS calls. It is not a new compiler; the machine code that runs is the original one. It is five times faster for single functions and lets a program read the internal lists. Every final result
was checked under Wine too. How to write such a host: [COMPILER_MODEL.md, section 16](COMPILER_MODEL.md#16-how-to-build-a-native-host-and-hooks).

---

## 3. Level 3: the search

The program and its tables are private (`verify/search/` [private]). The algorithm is described in [GPU_SEARCH.md, section 3](GPU_SEARCH.md#3-generation-3-soft-score-and-population-annealing-1241-to-1830).

```
cd verify
CUDA_VISIBLE_DEVICES=0 search/repeat.sh 3005
```

| expected with seed 3005 | |
|---|---|
| line of the search | `islands 18:13 20:3` |
| printed solutions | 40, all identical to `search/recorded/seed3005.txt` [private] |
| texts | 120 (three wordings of each) |
| byte-identical | 3 |
| time | 71 to 72 s on an RTX 3060 [M], about 36 s on an RTX 3090 [E, from 17.8 s for half the length], then 25 s for the real compiles |

The run is repeatable: each chain has its own random numbers and results do not depend on the order of the threads. It was the same on an RTX 3090 and an RTX 3060 [M]. Other cards were not tested; floating point functions (`exp`, `log`) of another CUDA version could change single decisions and so the whole run. Then use other
seeds; 3 of 3 seeds with these options had solutions in the original runs (3001, 3005, 3009).

For an older or newer card set `CUDA_ARCH` (`sm_86` = RTX 30 series).

---

## 4. Level 4: the networks

The weights are private (`verify/network/ask.py` [private]).

```
python3 verify/network/ask.py cpu
```

Expected: `1296:0.81 1297:0.07 1306:0.03` and `38:0.86 39:0.12`. Training again: [NEURAL_NETWORK.md, section 9](NEURAL_NETWORK.md#9-use). New training gives similar, not identical weights, because the seeds of the data came from the clock.

---

## 5. Level 5: the original tools

The original programs contain fixed paths. They are left as they were. `archive/workspace.py` [private] builds a working copy with changed paths:

```
export DEEP6_EXE=... WATCOM_106A=...
python3 archive/workspace.py /some/empty/folder
```

Tested that way [M]: the original comparison program calls text A and text B `EXACT` and gives cost 182 for `u1.c` [private]; the original text generator agrees with the new one for 700 states and 2,100 texts; `softn` built from the sources gives the recorded solutions.

---

## 6. Recorded environment

| | |
|---|---|
| system | Linux 7.3, x86-64 |
| processor, memory | Intel Core i9-12900K, 24 threads; 125 GB |
| cards | RTX 3090 24 GB, RTX 3060 12 GB; driver 620.85.02 |
| CUDA | 13.5, `nvcc` V13.5.79 |
| Wine, bubblewrap | 11.23, 0.13.1 |
| gcc | 16.2.1 20260810 (with 32-bit support) |
| Python | 3.14.10; numpy 2.5.4 (2.5.5 together with PyTorch), capstone 5.0.7, pefile 2024.8.26 |
| PyTorch | 2.16.0 |
| Open Watcom source, for reading only | repository open-watcom-v2, revision `8aa2fe306234448827fe73421f2f82823269e2c3`, fetched 2026-12-21 |

Needed for level 1: less than 1 GB of memory [E]. The original search used up to 24 GB of card memory for the training of the networks and little for the annealing.

---

## 7. Seeds

| run | seeds |
|---|---|
| first successful long runs (`lg1` [private]) | 2710, 2720, 2730, 2740, 2750, 2760 |
| `gn.log` [private] | 3001 - 3010; family 1 = 3001, 3005, 3009 |
| `cl.log` [private] | 31, 41, 51, 61 - 66 |
| control runs, 320 launches | 5001 - 5006 for each of five settings |
| control runs, 640 launches, RTX 3090 | 5101 - 5122 |
| control runs, 640 launches, RTX 3060 | 6001 - 6012, 6101 and following (`experiments/control_runs/runs.log` [private]) |
| networks | weights: `torch.manual_seed(1)`; test data 10^15; training data: clock, not recorded; data of inf3a and inf4a stored in the archive |
| enumeration programs | no random numbers |

---

## 8. Integrity of the archive

This section describes the private archive. This edition has no manifest.

```
sha256sum --quiet -c MANIFEST.sha256
```

`MANIFEST.sha256` [private] covers all files of this folder except itself and `verify/build`, `verify/logs`. 135 entries of `archive/original` are symbolic links to other files of the archive (`archive/checks/links.txt` [private]); they are not listed in the manifest.
At the end of the work all 26,519 files of the first snapshot were compared with their first hashes: no difference [M]. `archive/checks/` [private] contains the hashes of the first snapshot, taken before any document was written.

---

## 9. What is not reproducible

* The training data of inf1, inf2a and inf2b (seeds from the clock).
* The exact course of the investigation: it depended on decisions of people and language models.
* Runs whose logs were overwritten; they are marked [T] in the documents.
* The first training program of inf2a: the archive holds the version with one more output, written 12 minutes later ([NEURAL_NETWORK.md, section 3](NEURAL_NETWORK.md#3-structure)).

---

## 10. How the comparison works

*Added for the public edition.* Enough to write the comparison program again for another function of a program built with Watcom. A comparison of this kind has no masks, so a call of the wrong function or a wrong global variable is found.

### 10.1 Address and size of the function

The executable ends with a debug trailer of the Watcom linker. All numbers are little-endian.

* **Last 14 bytes of the file:** signature 0x8386 (2 bytes), version of the format 3 and 0 (1 byte each), two more version bytes, size of the list of languages (2), size of the list of segments (2), size of the whole debug information (4).
* **Start of the section** = length of the file - whole size + size of the languages + size of the segments. It begins with three 4-byte offsets, relative to this start: modules, symbols, addresses.
* **Module:** 20 bytes (places of the information about local variables, types and lines, empty in this game), length byte, name.
* **Symbol:** offset (4), number of the segment (2, counted from 1 = section of the PE file), number of the module (2), kind (1), length byte, name. Address = image base + start of the section + offset.

The size of a function is the distance to the next symbol without two things at the end: the padding, and the jump tables of the *next* function, which stand in front of that function and therefore look like the end of this one. Names of `static` functions and variables can occur several times; the number of the module decides (bit 0 of the kind marks them).

### 10.2 The object file

`wcc386` writes the 32-bit form of OMF. A record is: type (1 byte), length (2), contents, checksum (1). An index is one byte, or two bytes if the highest bit is set.

| type | record | needed for |
|---|---|---|
| 0x96 | list of names | names of segments |
| 0x98, 0x99 | segment | size, one buffer for each segment |
| 0x8C, 0xB4 | external names | targets of calls and global variables |
| 0x90, 0x91, 0xB6, 0xB7 | public names | start of the function in its segment |
| 0xA0, 0xA1 | data: segment, offset, bytes | contents |
| 0xA2, 0xA3 | repeated data | contents |
| 0x9C, 0x9D | relocations for the data record before | link fields |

In the relocations of this compiler only two kinds of places occur (9 and 13: 32-bit offsets), relative or absolute, with an external name or a segment as target.

### 10.3 Linking and comparing

```
for each relocation inside the function:
    addend = value that stands in the field + displacement of the relocation
    target = address of the external name in the original executable
             (a target in the code segment itself is a jump table: address of the function in the original - offset of the function in the segment)
    field  = target + addend                                      if absolute
    field  = target + addend - address of the byte behind the field     if relative
compare all bytes with the original, none is skipped
```

Jump tables of a `switch` stand in front of the function in the same segment. Each of their entries is a relocation of its own and is compared in the same way.

Three kinds of targets need more than the name:

* *String literals and constants* have no name. The address in the original is taken as it is, and the contents at this address are compared with the contents in the object file.
* *Uninitialised `static` variables inside a function* have no name and no contents. Such a field cannot be proven. The program counts it separately.
* *Imported functions of Windows* are found through the import table of the PE file. One function can have two entries there.

**Negative control.** The program must also be run with a text that is known to be wrong, here text A with two declarations exchanged. A comparison that cannot fail proves nothing.

### 10.4 The comparison as a program

Written for this edition from the description above, without use of the comparison programs of the project. Python 3.8 or later, no further packages.

```python
import struct
import sys


def u2(d, p): return struct.unpack_from('<H', d, p)[0]
def u4(d, p): return struct.unpack_from('<I', d, p)[0]
def text(d, p): return d[p + 1:p + 1 + d[p]].decode('latin-1')
def short(name): return '__imp_' + name[6:].lstrip('_').split('@')[0] if name.startswith('__imp_') else name


class Executable:
    """PE file with the debug trailer of the Watcom linker"""
    def __init__(self, path):
        d = self.d = open(path, 'rb').read()
        pe = u4(d, 0x3C)
        self.base, table = u4(d, pe + 52), pe + 24 + u2(d, pe + 20)
        self.sections = [struct.unpack_from('<IIII', d, table + 40 * i + 8) for i in range(u2(d, pe + 6))]
        assert u2(d, len(d) - 14) == 0x8386
        start = len(d) - u4(d, len(d) - 4) + u2(d, len(d) - 8) + u2(d, len(d) - 6)
        p, symbols, end = (start + u4(d, start + 4 * i) for i in range(3))
        modules, self.symbols = [], {}
        while p < symbols:                                      # 20 bytes, name
            modules.append(text(d, p + 20))
            p += 21 + d[p + 20]
        while p < end:                                          # offset, segment, module, kind (bit 0: static), name
            address = self.base + self.sections[u2(d, p + 4) - 1][1] + u4(d, p)
            self.symbols.setdefault(text(d, p + 9), []).append((address, modules[u2(d, p + 6)], d[p + 8] & 1))
            p += 10 + d[p + 9]
        self.starts = sorted({a for s in self.symbols.values() for a, _, _ in s})
        q = self.base + u4(d, pe + 128)                         # import table of the PE file
        while u4(self.at(q, 20), 12):
            names, _, _, _, addresses = struct.unpack('<5I', self.at(q, 20))
            i = 0
            while entry := u4(self.at(self.base + (names or addresses) + 4 * i, 4), 0):
                if not entry >> 31:
                    name = self.at(self.base + entry + 2, 80).split(b'\0')[0].decode('latin-1')
                    self.symbols.setdefault(short('__imp_' + name), []).append((self.base + addresses + 4 * i, '', 0))
                i += 1
            q += 20

    def at(self, address, size):
        for _, rva, raw_size, raw in self.sections:
            if raw and rva <= address - self.base < rva + raw_size:             # raw = 0: not initialised, not in the file
                return self.d[raw + address - self.base - rva:][:min(size, rva + raw_size - address + self.base)]
        return b''

    def address(self, name, module, wanted=None):
        """a static name can occur several times: own module first, then the public one; an import can have two entries"""
        found = self.symbols[short(name)]
        found = [a for a, m, _ in found if m == module] or [a for a, _, static in found if not static] or [found[0][0]]
        return wanted if wanted in found else found[0]


class Object:
    """32-bit OMF file of wcc386"""
    def __init__(self, path):
        d = open(path, 'rb').read()
        self.segments, self.external, self.public, self.fields, self.filled = [None], [None], {}, [], set()
        p = 0
        while p < len(d):
            kind, end = d[p], p + 2 + u2(d, p + 1)              # end = place of the checksum
            number, step = (u4, 4) if kind & 1 else (u2, 2)
            q = p + 3

            def index(q): return (d[q], q + 1) if d[q] < 0x80 else ((d[q] & 0x7F) << 8 | d[q + 1], q + 2)

            def block(q):                                       # repeated data, blocks inside blocks
                repeat, count, q = number(d, q), u2(d, q + step), q + step + 2
                if not count:
                    return d[q + 1:q + 1 + d[q]] * repeat, q + 1 + d[q]
                parts = b''
                for _ in range(count):
                    part, q = block(q)
                    parts += part
                return parts * repeat, q

            if kind & 0xFE == 0x98:                             # segment
                self.segments.append(bytearray(number(d, q + 1)))
            while kind in (0x8C, 0xB4) and q < end:             # external names
                self.external.append(text(d, q))
                q = index(q + 1 + d[q])[1]
            if kind in (0x90, 0x91, 0xB6, 0xB7):                # public names
                segment, q = index(index(q)[1])
                while q < end:
                    name, q = text(d, q), q + 1 + d[q]
                    self.public[name] = segment, number(d, q)
                    q = index(q + step)[1]
            if kind & 0xFC == 0xA0:                             # data
                segment, q = index(q)
                start, q = number(d, q), q + step
                self.filled.add(segment)
                contents = d[q:end] if kind < 0xA2 else b''
                while kind >= 0xA2 and q < end:
                    part, q = block(q)
                    contents += part
                self.segments[segment][start:start + len(contents)] = contents
            while kind & 0xFE == 0x9C and q < end:              # link fields of the data before
                assert d[q] & 0x80 and d[q] >> 2 & 15 in (9, 13) and not d[q + 2] & 0x88
                place, relative, fix = (d[q] & 3) << 8 | d[q + 1], not d[q] & 0x40, d[q + 2]
                q = index(q + 3)[1] if fix >> 4 < 3 else q + 3
                target, q = index(q)
                extra, q = (0, q) if fix & 4 else (number(d, q), q + step)
                extra += struct.unpack_from('<i', self.segments[segment], start + place)[0]
                self.fields.append((segment, start + place, relative, fix & 3, target, extra))
            p = end + 1


def compare(exe, obj, name, module):
    """(compared bytes, link fields, fields without proof, different bytes) of one function"""
    code, offset = obj.public[name]
    start = exe.address(name, module)
    table = {f[1] for f in obj.fields if f[0] == f[4] == code and not f[2] and f[3] != 2}
    end = offset + min([a for a in exe.starts if a > start][:1] + [1 << 32]) - start
    end = min([end, len(obj.segments[code])] + [o for s, o in obj.public.values() if s == code and o > offset])
    while end - 4 in table:                                     # jump tables of the next function
        end -= 4
    first = offset
    while first - 4 in table:                                   # jump tables of this function
        first -= 4
    original, new = exe.at(start - offset + first, end - first), bytearray(obj.segments[code][first:end])
    fields = [f for f in obj.fields if f[0] == code and first <= f[1] < end]
    unproven = 0
    for _, place, relative, kind, target, extra in fields:
        there = u4(original, place - first)
        behind = start - offset + place + 4 if relative else 0
        if kind == 2:                                           # external name
            value = exe.address(obj.external[target], module, there + behind - extra & 0xFFFFFFFF) + extra
        elif target == code:                                    # jump table, or a function of the same file
            value = start - offset + extra
            for n, (s, o) in obj.public.items():
                if s == code and o == extra:
                    value = exe.address(n, module)
        else:                                                   # data without a name: compare the contents
            value = there
            later = [f[5] for f in obj.fields if f[3] != 2 and f[4] == target and f[5] > extra]
            contents = obj.segments[target][extra:min(later + [len(obj.segments[target])])]
            if target not in obj.filled:                        # not initialised: nothing to compare
                unproven += 1
            elif exe.at(value, len(contents)) != contents:
                value ^= 0xFFFFFFFF
        struct.pack_into('<I', new, place - first, value - behind & 0xFFFFFFFF)
    different = sum(a != b for a, b in zip(original, new)) + abs(len(original) - len(new))
    return end - first, len(fields), unproven, different


if __name__ == '__main__':                                      # compare.py program.exe file.obj source.c [function ...]
    exe, obj = Executable(sys.argv[1]), Object(sys.argv[2])
    module, = {m for s in exe.symbols.values() for _, m, _ in s if m.split('\\')[-1].lower() == sys.argv[3].lower()}
    for name in sys.argv[4:] or sorted(n for n in obj.public if n.endswith('_')):
        print('%-32s %6d bytes, %4d link fields (%d without proof), %5d bytes different' % ((name,) + compare(exe, obj, name, module)))
```

Call and output for `SpellCollide_` (text A, text B, negative control) [M]:

```
$ python3 compare.py deep6.exe combat.obj combat.c SpellCollide_
SpellCollide_                     12348 bytes,  450 link fields (0 without proof),     0 bytes different
SpellCollide_                     12348 bytes,  450 link fields (0 without proof),     0 bytes different
SpellCollide_                     12348 bytes,  450 link fields (0 without proof),    36 bytes different
```

The 12,348 bytes are the 12,269 of the function, 3 of padding and 76 of its jump tables (19 entries).

The program was also run on all 186 object files of one complete build of the game [M]. Of 4,353 public functions 4,344 had no difference (1,567,858 bytes, 85,910 link fields, 36 of them without proof). The other 9 were all known as unfinished at that time. Sixteen more could not be compared: 15 small helper functions that exist only in the reconstruction, and one unfinished function that calls such a helper. The version of the program before this one had reported four finished functions as different: three because it counted the jump tables of the next function, one because of uninitialised data without a name. The description had left both cases out; they were added to it afterwards.

[private]: README.md#private-supporting-evidence
