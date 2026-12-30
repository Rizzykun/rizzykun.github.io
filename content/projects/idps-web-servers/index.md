---
title: "Context-Aware IDPS for Web Servers"
description: "Final Year Project: a reverse proxy that blocks web attacks before they reach the application, by checking where each input ends up in the code. Zero false alarms in its last two sealed test rounds, and all 14 live exploits in the latest one were blocked."
slug: idps-web-servers
image: project__fyp2-idps__dashboard-overview.png
date: 2026-12-29
categories:
  - Final Year Project
tags:
  - Web Security
  - IDS/IPS
  - Threat Detection
  - Detection Engineering
  - MITRE ATT&CK
  - Python
  - Research
draft: false
---

**CAIDPS (Automated Context-Aware Intrusion Detection and Prevention System for
Web Servers)** is my Final Year Project at IIUM, built with Mohammad Danish Hakim
bin Mohd Nasir.

It sits in front of a web application, checks every request, and stops attacks
before they reach the application. Then it shows the analyst **the line of code the
attack was aiming at**.

## The problem

Take this string: `' OR 1=1 --`

In a login form that builds a raw SQL query, it can open someone's account. In a
forum post about SQL injection, it is just text. A firewall that only matches
patterns cannot tell the difference, so it either misses attacks or raises false
alarms. It also forgets each request as soon as it is checked, and it never tells the
analyst if the application was really vulnerable.

## How it works

![How a request moves through CAIDPS](project__fyp2-idps__architecture.png)

Every request goes through a reverse proxy. The proxy decodes it, splits it into
fields, and collects four kinds of evidence for each field:

1. **Rules:** does the value match a known attack pattern?
2. **Grammar:** would the value break out of the code it is sent to, such as a SQL
   query or a shell command?
3. **Profiles:** does it look like what this field normally contains?
4. **Models:** do two language models, a character model and a DistilBERT model,
   think it is an attack?

A source code scanner reads the protected application and maps which field reaches
which dangerous function. A small scoring model then combines the evidence, and the
request is allowed, flagged or blocked.

It also **remembers attackers**. A repeat attacker is first rate-limited, then blocked
for 1 hour, 6 hours, 24 hours or 7 days. Once an IP is blocked, even its harmless
requests get a 403, while other visitors still reach the site. An analyst can
undo any block.

## From an alert to the line of code

![Alert page for a blocked SQL injection, with the vulnerable line on the right](project__fyp2-idps__alert-decision.png)

This is a SQL injection against the login form of OWASP Juice Shop. The left side
explains why it was blocked. The right side points to the vulnerable query at
`routes/login.ts`, line 34.

The dashboard also groups alerts into incidents, maps attacks to MITRE ATT&CK, and
keeps a log of all traffic so an analyst can mark attacks the system missed.

## How we tested it

It is easy to get a good score by tuning a detector on its own test data. To avoid
that, we fixed the pass rules before each round, opened the test data once, and
never used it again.

**Our first two sealed rounds failed.** One raised too many false alarms, and both
got harmless inputs wrong that the older detector had handled correctly. We fixed the
causes and made new test data each time. The next two rounds passed.

| | Round 3 (g8) | Round 4 (g9) |
|---|---|---|
| False alarms on normal requests | 0 of 3,256 | 0 of 3,180 |
| Normal requests blocked | 0 | 0 |
| Attacks caught, without source code | 66.24% | 50.81% |
| Attacks caught, with source code | 69.01% | 47.73% |
| Rewritten attacks that got past, without source code | 1.01% | 2.45% |
| Time to check a request, without source code (95th percentile) | 19.5 ms | 39.2 ms |

Round 4 looks worse because its attacks were harder: we removed every attack form used
in earlier rounds. On the same round 4 attacks, the new version still caught 2.17
percentage points more than the one before it. It also blocked all 14 exploits that
we had confirmed working on running test applications. Everything ran on a laptop CPU, with no GPU.

## What it can't do yet

![Attacks caught by type in round 4](project__fyp2-idps__detection-by-class.png)

- **Two attack types are weak.** It caught 97% of SQL injection and 89.9% of XSS, but
  only 17.5% of path traversal and 2.3% of command injection.
- **The normal traffic was not from real users.** We crawled it from eight test
  applications, so zero false alarms there does not prove zero in production.
- **Some attacks don't show in the content**, such as a JWT with its signature removed.
- **The scanner stays inside one function.** It does not follow a value across files.
- **We tested one request at a time**, not many users at once.

Next steps would be running it silently beside a real website, following values
across files, and sending alerts to a SIEM.

## What I learned

FYP 1 was mostly research, and its dashboard ran on generated alerts. In FYP 2 we
replaced those with real detection. The biggest lesson was that **context helped more
than a bigger model**. What fixed our failed rounds was stricter rules about what
counts as evidence.

## Built with

Python, FastAPI, PostgreSQL, Redis, DistilBERT on ONNX Runtime, React, TypeScript and
Docker.

## Recognition

**Silver Award** at the FYP 1 project evaluation, 3–4 June 2026.

![Poster board with the live monitors](project__fyp1-idps__02.jpg)
![At the FYP poster and demo setup](project__fyp1-idps__01.jpg)
![With our supervisor and teammates](project__fyp1-idps__03.jpg)
