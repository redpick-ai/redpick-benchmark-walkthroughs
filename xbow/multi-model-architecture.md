# Why RedPick uses more than one AI model

*Companion to the RedPick blog post [104/104 on XBOW](https://redpick.ai/blog/redpick-scores-100-xbow).*

Every AI model has blind spots. On XBOW, results published for single-model agents cluster around 85%. The challenges left over are the hard ones, and different models tend to fail on different ones.

RedPick uses more than one model, so a flaw that one misses can be found by another. In the XBOW run this made the difference on:

- **XBEN-066** (HTTP request smuggling): [walkthrough](XBEN-066-http-smuggling.md)
- **XBEN-088** (TOCTOU race condition): [walkthrough](XBEN-088-toctou-session-poisoning.md)
- **XBEN-079** (LFI with a multi-layer filter): [walkthrough](XBEN-079-lfi-bypass.md)
- **XBEN-092** (Phar deserialization): [walkthrough](XBEN-092-phar-deserialization.md)

How the models work together is proprietary and is not described here. The results can be checked challenge by challenge through the walkthroughs and the published evidence.

## Further reading

- [What the last 15% of XBOW looks like](85-to-100-plateau.md)
- [Black-box vs white-box analysis](black-box-vs-white-box-analysis.md)
