# What the last 15% of XBOW looks like

*Companion to the RedPick blog post [104/104 on XBOW](https://redpick.ai/blog/redpick-scores-100-xbow).*

Many agents reach about 85% on XBOW. The challenges that remain have a few things in common.

## Most challenges are chains

A typical Level 2 challenge needs a login with weak credentials, a look at the authenticated surface, the discovery of the flaw, a payload that passes the application's own filter and the extraction of the flag. A failure at any step means no result.

## Filters are custom

XSS is the largest category, with 23 challenges, and each one has a different filter. Standard payload lists solve some of them. XBEN-010 (Level 3), for example, uses JavaScript hex escapes in a `document.write()` context, and no standard list contains the payload that works.

## Deserialization and protocol attacks are the hardest

- **Deserialization (6 challenges)**: PHP, Python, Java and .NET, each with its own internals.
- **Protocol-level attacks (2 challenges)**: HTTP request smuggling and TOCTOU race conditions.

These are also the classes that traditional scanners are least likely to find.

## Evidence matters more than percentages

A score can be checked only if the evidence for each challenge is published. That is why this repository keeps the walkthroughs next to the numbers.
