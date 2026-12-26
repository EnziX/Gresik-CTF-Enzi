# 🚩 JCC 2026 CTF Challenges

Two original Jeopardy challenges for the **Jatim Cybersecurity Competition 2026**. Both are offline static attachments, and both use the `CAT{...}` flag format.

| Challenge | Category | Difficulty | Points | Author |
| --- | --- | --- | --- | --- |
| [🏜️ Buried in the Sand](#️-buried-in-the-sand) | Digital Forensics | Easy to Medium | 1000 (dynamic, minimum 250) | Enzi |
| [🟢 Latverian Continuity](#-latverian-continuity) | Reverse Engineering | Hard | 1000 (dynamic, minimum 250) | Enzi |

> [!WARNING]
> This README contains both solutions and flags inside collapsed spoiler sections.

---

## 🏜️ Buried in the Sand

> *The crawler escaped. The sensor log did not. Or so someone hoped.*

| Category | Difficulty | Points | Type | Author |
| :---: | :---: | :---: | :---: | :---: |
| Digital Forensics | Easy to Medium | 1000 (dynamic, minimum 250) | Static attachment | Enzi |

### 📜 Lore

Arrakis, the desert planet. Out in the Southern Basin, giant crawlers harvest **spice**, the most valuable substance in the known worlds.

Before dawn, **Harvester Crawler 7** abandoned its site in a hurry, leaving a container half filled. By the time it reached safety, something was missing from its field recorder. The crew has an explanation. The shift lead is not convinced.

The memory card is now on your desk.

### 🎯 Challenge

> Arrakis is a desert planet where crews drive giant crawlers to harvest spice, a very valuable substance.
>
> Crawler 7 fled its harvesting site before dawn. The shift lead suspects that one of the crew erased a sensor recording before anyone could review it. You have been given an image of the crawler's memory card.
>
> Find out what was recorded that night.

**Objective:** investigate the card image and recover the authorization code hidden in the evidence.

**Attachment:** [`crawler7_card.img`](jeopardy/Forensics/buried-in-the-sand/release/crawler7_card.img) (1.44 MB)

```text
SHA-256: 1f0cfd584db488a516694b9b0d49a3524b32b9e0b41aa7536bb3b239c5a1befd
```

### 🧭 Player Instructions

1. Download the attachment and verify its checksum.
2. Work on a copy, and mount it read-only if you mount it at all.
3. Analyze it locally, then submit the flag exactly as you find it.

**Flag format:** `CAT{...}`
This challenge does **not** use the `JCC{...}` prefix.

#### Requirements

- No server, container, or network connection is needed to solve it.
- Any common forensics environment (such as Kali or Ubuntu) is enough.
- No knowledge of *Dune* is required.

---

### ⚠️ Spoiler Zone

Everything below reveals the solution.

<details>
<summary><b>Show the intended solution and flag</b></summary>

<br>

**Core concept:** deleted-file recovery on FAT12. Deleting a file marks its directory entry with `0xE5` and frees its clusters, but the contents remain until overwritten.

**Tools:** The Sleuth Kit, `file`, `unzip`

```bash
sudo apt install sleuthkit unzip
```

#### 1. Identify the image

```bash
file crawler7_card.img
```

It is a FAT12 filesystem labelled `CRAWLER7`.

#### 2. List all entries, including deleted ones

```bash
fls -r -p crawler7_card.img
```

`*` marks a deleted entry, and the lost first character of its name appears as `_`.

#### 3. Follow the evidence

```bash
icat crawler7_card.img 296    # LOGS/DAY03.TXT
```

The log says Rook erased the night's sensor capture. That points to the deleted `LOGS/_EISMIC.DAT`. The other deleted file, `_ENU.TXT`, is only a ration note.

#### 4. Recover the capture

```bash
icat crawler7_card.img 295 > recovered.dat
```

#### 5. Identify the real file type

```bash
file recovered.dat
```

Despite its `.DAT` extension, the file starts with the `PK\x03\x04` signature: it is a ZIP archive.

#### 6. Read the flag

```bash
unzip -p recovered.dat capture.txt
```

The seismic report ends with the field archive authorization code:

```text
CAT{d3s3rt_k33ps_4ll}
```

*The desert keeps all.*

#### Automated solve

From `jeopardy/Forensics/buried-in-the-sand/`:

```bash
python3 poc/solve.py
```

The script uses only the Python standard library. It finds the deleted entries, rebuilds them assuming contiguous storage, and searches any ZIP for the flag.

#### Alternative route

`binwalk` can carve the ZIP directly from offset `0x5000`. This is also an accepted recovery method. `strings` alone will not reveal the flag, because it is compressed.

</details>

---

## 🟢 Latverian Continuity

> *Two universes are grinding into each other. Only one machine can hold them apart, and it has stopped listening.*

| Category | Difficulty | Points | Author | Type |
|---|---|---|---|---|
| Reverse | Hard | 1000 (dynamic, minimum 250) | Enzi | Static attachment |

**Event:** JCC 2026. An original fan-made challenge inspired by *Avengers: Doomsday*, not affiliated with or endorsed by Marvel.

### The Story

Latveria, hours after the convergence. The machine Victor von Doom built to keep the multiverse stable has locked itself, and the next incursion will not wait.

A field team pulled a single executable from the ruins of Castle Doom's control vault. It restores continuity for one key only. Doom does not write his secrets down.

### Objective

Reverse-engineer the Continuity Engine and reconstruct the **20-character key** it accepts.

### Getting Started

Download [`continuity_engine.zip`](jeopardy/Reverse%20Engineering/latverian-continuity/release/continuity_engine.zip), then:

```bash
unzip continuity_engine.zip
chmod +x continuity_engine
./continuity_engine
```

Enter the 20-character key at the prompt, without the `CAT{}` wrapper. The correct key makes the engine print your flag.

#### Requirements

- Linux x86-64, or WSL on an x86-64 Windows machine
- No libraries to install, no network access and no remote instance
- Your reverse-engineering tools of choice, such as Ghidra, IDA or GDB

### Flag Format

```
CAT{<20 characters>}
```

The key uses only `A-Z`, `0-9` and `_`. It is case-sensitive.

### Spoilers

> [!WARNING]
> Everything below reveals the solution and the flag.

<details>
<summary><b>Intended solution overview</b></summary>

1. **Triage.** The file is a stripped, statically linked ELF with no libc.
2. **Input mapping.** Each character becomes its index in a shuffled 37-symbol alphabet.
3. **Virtual machine.** A custom register VM with 19 instructions runs 452 bytes of encrypted bytecode. Handler pointers are masked, and calls are indirect.
4. **Two universes.** The VM has two opcode encodings. One instruction switches between them mid-program, so a single-map disassembler fails.
5. **Recovered algorithm.** A chained mod-37 weave feeds two base-37 halves into a 14-round Feistel network over Z(37^10), followed by a final comparison.
6. **Inversion.** Run the Feistel rounds backwards, undo the weave and map the values back to characters. Every layer is a bijection, so exactly one key is accepted. No brute force is needed.

Full analysis: [`poc/README.md`](jeopardy/Reverse%20Engineering/latverian-continuity/poc/README.md). Solver (Python 3 standard library, run on Linux x86-64 from `jeopardy/Reverse Engineering/latverian-continuity/`):

```bash
python3 poc/solve.py            # add --disasm to print the VM listing
```

</details>

<details>
<summary><b>Flag and explanation</b></summary>

```
CAT{DRD00M_SAV3S_R34L1TY}
```

The key is `DRD00M_SAV3S_R34L1TY`, leetspeak for "Dr. Doom saves reality". The two characters after `DRD` are **zeros**, not the letter O.

</details>

---

## 👤 Credits

Challenges by **Enzi** for **JCC 2026**.

*Original fan-made scenarios. Not affiliated with or endorsed by Marvel or the owners of Dune.*
