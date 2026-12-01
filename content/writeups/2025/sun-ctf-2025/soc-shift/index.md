---
title: "SUN CTF 2025: SOC Shift"
description: "Filtering 10,000 rows of SIEM logs down to Malaysian traffic, spotting a sign-in brute force, and decoding the base64 hidden in a User-Agent."
slug: soc-shift
date: 2025-10-07T01:45:49Z
image: img-01.png
categories:
  - SUN CTF 2025
tags:
  - Forensics
  - SIEM
  - Log Analysis
  - CyberChef
draft: false
---

## The challenge

**SOC Shift** (Forensics) hands you a `siem-logs.csv` export of web traffic to an
`accounts.` sign-in page: client IP, country code, method, status code, path and
User-Agent. Roughly 10,000 rows, and somewhere in them is the flag.

## Approach

**1. Cut the noise first.** Ten thousand rows is too many to read, so I opened the
CSV in Excel, turned it into a table and filtered the **Country ISO Code** column
to `MY`. That leaves a much smaller set of requests to look at.

**2. Look for a pattern, not a needle.** The Malaysian traffic tells a story on its
own: a long run of `POST /signin` requests from the same `203.106.11x` address, each
answered with **429 Too Many Requests**, each with a different User-Agent. That is
a brute-force attempt being rate-limited, with the attacker rotating User-Agent
strings to look like different browsers.

![Filtered SIEM log: repeated POST /signin requests answered with 429](img-01.png)

**3. Read the field the attacker controls.** Rotating User-Agents are exactly where
something can hide, so I read them instead of skimming. One of them ends in a
string that isn't part of any real browser signature:

```
Mozilla/5.0 (compatible; MSIE 9.0; Windows NT 6.0; Trident/5.0; c3VuY3RmMjV7UzFFTV9iNHMxY3NfZjByX2wwZ180bjRMeXMxcyF9)
```

**4. Decode it.** The character set and `=`-free ending suggested base64. CyberChef's
**From Base64** turned it straight into the flag.

![CyberChef From Base64 decoding the User-Agent payload](img-02.png)

## Flag

```
sunctf25{S1EM_b4s1cs_f0r_l0g_4n4Lys1s!}
```

## Takeaways

- Filter before you read: one column (country) cut the dataset to something a human
  can scan.
- A wall of 429s on a sign-in endpoint is a brute force being throttled. That is the
  first thing a SOC analyst should notice, flag or no flag.
- Attacker-controlled fields like the User-Agent are worth reading in full, because
  that is where payloads and beacons tend to hide.
