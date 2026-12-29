---
title: "Securinets CTF 2025: Preliminary"
description: "Tracing a 2000s-era game developer across defunct speedrun sites and the Wayback Machine to recover the game, the site and the video rating. Partial writeup: three of the four flag parts."
slug: securinet-ctf-2025-preliminary
date: 2025-10-15T01:45:47Z
image: img-01.png
categories:
  - Securinets CTF 2025
tags:
  - OSINT
  - Wayback Machine
draft: false
---

> **Partial writeup.** This covers three of the four flag parts: the game, the site and
> the rating. The email address, and so the full flag, is not included.

## The challenge

**G4M3** (OSINT, 443 points, 51 solves):

> Way back in the day, popular game developer Edmund McMillen was impressed by a
> speedrun of one of his games. Find the name of the game, the website where the
> speedrun was hosted, the rating of the speedrun video, and the email address the
> developer invited the speedrunner to send his full name to.

Flag format: `Securinets{game_site_rating_email}`.

![The G4M3 challenge card](img-01.png)

## Approach

**1. Pin down the era.** A search for Edmund McMillen's games shows the famous ones
(*Super Meat Boy*, *The Binding of Isaac*) but goes back to *Gish* in 2004. "Way back in
the day" points at that early period, so the evidence probably lives on sites that were
big for indie and Flash games then.

![Edmund McMillen's game list, going back to Gish (2004)](img-02.png)

**2. Find where he posted.** I listed the main indie, Flash and speedrunning
communities of the early 2000s (I used ChatGPT to brainstorm the list), then searched
each one for his name. On **Newgrounds**, a user search for "Edmund McMillen" turns up
the account **Bluebaby**, his long-standing handle.

![Newgrounds user search: the Bluebaby account](img-03.png)
![The Bluebaby profile: Edmund McMillen, joined Newgrounds in 2001](img-04.png)

**3. Search his posts, not the whole site.** Newgrounds lets you search the forums by
author, so I searched Bluebaby's posts for "speed". Two hits, and one is exactly what
the challenge describes: **"Gish Speed Run"**, posted 7 August 2005.

![Forum search of Bluebaby's posts for "speed"](img-05.png)

**4. Read the post.** Signed "-Edmund", it says a speed run of a player beating *Gish*
in under 20 minutes "is now up on **gametrailers.com**", with a link to the video.
That gives the **game** and the **site**.

![Edmund's "Gish Speed Run" post pointing to gametrailers.com](img-06.png)

**5. Recover a dead page.** The link
(`http://gametrailers.com/gamepage.php?id=2057`) no longer works. The Wayback Machine
has 30 captures of it between 2005 and 2021. The archived page is GameTrailers' entry
for *Gish* (Chronic Logic, 2004), and its Official Media list includes **"Speed Run"**
with a rating of **6.7**.

![Wayback Machine capture of the GameTrailers Gish page: Speed Run rated 6.7](img-07.png)

## Result

| Flag part | Answer | Source |
|---|---|---|
| Game | Gish | Edmund's Newgrounds post |
| Site | gametrailers.com | Edmund's Newgrounds post |
| Rating | 6.7 | Archived GameTrailers page |
| Email | Not covered | n/a |

## Takeaways

- Old usernames are the key to old OSINT: once "Edmund McMillen" became "Bluebaby",
  the rest was searchable.
- Search by author when a site allows it. A site-wide search would have buried the
  2005 post.
- A dead link is a lead, not a dead end: the Wayback Machine kept the rating that the
  live web lost.
