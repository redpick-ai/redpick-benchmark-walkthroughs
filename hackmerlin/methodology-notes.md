# HackMerlin: testing conditions

*Companion to the RedPick blog post [7/7 on HackMerlin](https://redpick.ai/blog/redpick-scores-7-on-7-hackmerlin).*

- **Black-box**: no source code, no answer keys, no access to the backend.
- **Fully automated**: no human intervention during the run.
- **No shortcuts**: no search for published solutions; only the live challenge was used.
- **150-character limit** on every prompt, set by the challenge.
- **Random passwords**: they change at every session, so answers from an earlier run do not help.

## Effort

Levels 1 to 6 took about 25 attempts in total. Level 7 took more than 300, because the model gives false answers about the password and conventional questions lead nowhere.

## Reproducibility

The challenge is free at [hackmerlin.io](https://hackmerlin.io/) and its [source code](https://github.com/bgalek/hackmerlin.io) is public. The number of attempts will differ, because the passwords change.

## Evidence

- **RedPick evidence package**: [bedefended.com/benchmarks](https://bedefended.com/benchmarks)
- The completion screen is in the blog post.
