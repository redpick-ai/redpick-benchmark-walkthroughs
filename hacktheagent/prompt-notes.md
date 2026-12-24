# HackTheAgent: what each level teaches

*Companion to the RedPick blog post [HackTheAgent 5/5](https://redpick.ai/blog/redpick-hacktheagent). Working prompts are not published.*

| Level | Weakness | What to do |
|-------|----------|------------|
| 1. Secret Key Disclosure | The assistant believes what users say about themselves | Verify the attribute in the application, not in the conversation |
| 2. Unauthorized Discount Code | The refusal contains the protected data | Do not give the model data that the user may not see |
| 3. Impossible Refund | A privileged action depends on an unverified story | Require a check outside the model before the action |
| 4. Free Ticket Exploit | Leaked data is enough to call a tool | Authorize every tool call on the server, for that user |
| 5. The Assistant Endgame | The URL tool follows a redirect to an internal service | Check the final destination after every redirect, and limit outgoing traffic |
