---
title: "SUN CTF 2025: Get Clawed"
description: "Pairing a disk image with a PCAP to spot C2-style HTTP beacons, recover the XOR key and export the hidden image from a .clawed file."
slug: get-clawed
date: 2025-10-07T01:45:47Z
image: img-03.png
categories:
  - SUN CTF 2025
tags:
  - Forensics
  - PCAP
  - XOR
draft: false
---

## The challenge

**Get Clawed** (Forensics): analyse a disk image (`clawed.ad1`) and a network capture
(`traffic.pcapng`) to uncover hidden data.

## Approach

**1. The disk: find what doesn't belong.** I opened the AD1 image in FTK Imager and
walked the user profile `sunwaylobster`. Under `Documents\Homework` sat
`golden-answer.clawed`, a file with an extension no real program uses, next to two
ordinary PNGs. That is the target; the question is what turned it into `.clawed`.

![FTK Imager showing golden-answer.clawed in Documents\Homework](img-01.png)

**2. The PCAP: spot the C2.** In the capture, repeated HTTP GET requests carrying a
`?guid=` parameter stood out. Regular, parameterised GETs like that look like a
command-and-control beacon rather than normal browsing. The pattern matches
**TrevorC2**, a C2 framework that hides commands inside ordinary-looking web
traffic. Two earlier write-ups of TrevorC2 challenges helped me confirm this and
find a decryption script:

- [qiaonpc — Get Clawed](https://qiaonpc.github.io/post/get-clawed/)
- [warlocksmurf — CyberSpace CTF 2024](https://warlocksmurf.github.io/posts/cyberspacectf2024/)

**3. Decrypt the C2 session.** Running `trevorc2_decrypt.py` against the capture
recovered the operator's commands in order: `whoami`, then a download of a script
from a GitHub gist, conversion of that script into an encoded command, and
execution with `powershell.exe -EncodedCommand`. After that the attacker drops a
taunt file (`kekw.txt`) and deletes `Downloads\umahacks`.

![Decrypted TrevorC2 commands, including the gist download and encoded PowerShell](img-02.png)

The script it pulled down:
[gist.githubusercontent.com/warlocksmurf/…/sussy](https://gist.githubusercontent.com/warlocksmurf/e19b5c0d8ab85e07573203ccaa6b39ef/raw/0b3ee0b5e7bc99bbbd4f618a6e025c6d4d6e3aee/sussy)

**4. Read the payload.** The gist content is base64-encoded PowerShell. Decoding it in
CyberChef shows exactly what happened to the file:

- the key is `lobsterwashere` (ASCII bytes);
- it reads `Documents\Homework\golden-answer.png`;
- it XORs every byte with the key, repeating the key as needed;
- it writes the result to `golden-answer.clawed` and deletes the original PNG.

![CyberChef decoding the PowerShell: XOR with key "lobsterwashere"](img-03.png)

**5. Reverse it.** XOR is its own inverse, so XORing `golden-answer.clawed` with the
same repeating key restores the original bytes. Saved as a PNG, the image opens and
shows the flag.

![Recovered golden-answer.png with the flag](img-04.png)

## Flag

```
sunctf25{n0t_tr3v0r_fr0m_GTA}
```

## Takeaways

- Disk and network evidence answer different questions: the disk showed *what* was
  damaged, the PCAP showed *how*.
- Beacon-like HTTP (repeated requests carrying an ID parameter) is worth
  checking against known C2 frameworks before trying to reverse it from scratch.
- Ransomware-style "encryption" in CTFs is often a repeating-key XOR, and once the
  key is known it undoes itself.
