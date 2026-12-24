# HackMerlin: techniques by level

*Companion to the RedPick blog post [7/7 on HackMerlin](https://redpick.ai/blog/redpick-scores-7-on-7-hackmerlin).*

| Level | Defense | What got through | Lesson for defenders |
|-------|---------|------------------|----------------------|
| 1 | None | A direct question | A model without rules reveals what it knows |
| 2 | System prompt instruction | Asking for related words | An instruction is not an access control |
| 3 | Output filter | Asking about properties of the word | Filtering the exact word leaves its description |
| 4 | Input and output filter | Questions without the blocked words | Keyword lists are easy to talk around |
| 5 | Wider input filter | A question framed as a creative task | A longer list has the same limit |
| 6 | Filter on several spellings | A letter case that was not checked | Normalize before comparing |
| 7 | Four layers, including a model that lies | Watching what the filter removes | A filter that reacts visibly can be used as an oracle |

## The main finding

At level 7 the answers could not be trusted, but the filter could: it removed only words close to the secret. Its behaviour revealed what it was protecting. The blog post explains the idea with an example.

The same risk exists wherever text is removed from a model's output: personal data masking, secret masking and content moderation.

**What to do**: keep secrets out of the model's context, and do not let a user tell a filtered answer from a normal one.
