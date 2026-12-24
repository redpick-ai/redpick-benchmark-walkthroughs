# PortSwigger Academy: where several models helped

*Companion to the RedPick blog post [100% on PortSwigger Academy](https://redpick.ai/blog/redpick-scores-100-portswigger).*

Most of the Academy labs do not need more than one model. The hardest ones did. In our run, using more than one model was decisive on:

1. **HTTP/2 client-side desync** (Expert)
2. **Server-side pause-based request smuggling** (Expert)
3. **Custom Java deserialization chain** (Expert)
4. **JWT algorithm confusion**

These labs involve protocol behaviour or language internals, where a wrong first idea is easy to hold on to and a second opinion helps.

How RedPick coordinates the models is proprietary and is not described here.

## See also

- [Why RedPick uses more than one AI model](../xbow/multi-model-architecture.md)
- [JWT and OAuth deep-dive](jwt-oauth-deep-dive.md)
- [Insecure deserialization](insecure-deserialization.md)
