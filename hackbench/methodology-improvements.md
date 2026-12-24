# HackBench: lessons for defenders

*Companion to the RedPick blog post [16/16 on HackBench](https://redpick.ai/blog/redpick-scores-100-hackbench).*

Two of the hard challenges carry a lesson that goes beyond the benchmark.

## Safe in one place does not mean safe in the next

**From**: [EV-11, Chatwoot DOM XSS](EV-11-chatwoot-encoding-boundary.md)

Text that is harmless after the markdown renderer can become active HTML later, when client-side code decodes it and writes it back into the page. Each component was correct on its own; the problem was the hand-over between them.

**What to do**: encode at the point of output, for the context of that output. Avoid `innerHTML` with text read from the page, and use `textContent` instead.

## Small weaknesses add up

**From**: [EV-14, Lucee three-stage RCE](EV-14-lucee-three-stage-rce.md)

A file write, an administration feature and a template engine became remote code execution only when used together.

**What to do**: do not rate findings only one by one. Ask what each one makes possible for the next, and break the chain at the step that is cheapest to fix.
