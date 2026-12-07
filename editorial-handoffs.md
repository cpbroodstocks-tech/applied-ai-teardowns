# Who can veto a working shortlist?

An editor wanted an importable JavaScript module that selects up to two sharp frames, applies a minimum rating, and orders ties consistently. That provides three independent questions. Did the researcher read the right frames? Does the generated module carry out the policy? Does the reviewer accept the tested implementation? The three answers can disagree. [Assignment and accepted module](receipts/swarm-2026-12-05T03-20-15-122Z-838449b6-4a67-4f97-8106-b420030c99da.json)

```text
catalog → MiMo reads frame evidence → Qwen 9B writes a typed selection policy
                                              ↓ compile into JavaScript
human output ← decision and receipt ← reviewer ← source and six executable checks
                                         ↓ revision request
                                   bounded second round
```

The researcher copies evidence from the supplied captions. The coder returns a validated policy, which the compiler turns into a small module. A sandbox exercises that module on six inputs. The reviewer receives the assignment, policy, source digest and test results. SQLite checkpoints each handoff. At the privacy boundary, the vault replaces recognized identifiers with scoped tokens and also inspects returned text and error records. Original values stay available only for an authorized human view.

### A useful disagreement

Gemma 12B requested changes even though the module passed all six tests. It raised concerns about blur filtering and tie order. Showing it the generated source in a second run also ended in rejection at the two-round limit. Those vetoes stayed in the record. A false objection is valuable evidence about the reviewer, and a finite revision budget makes the cost of that objection visible. Both Gemma and Qwen 4B judged three isolated controls correctly. In the full handoff, Qwen 4B accepted the tested module in one round. [First veto](receipts/swarm-2026-12-05T03-09-56-034Z-aaa0cf24-c7fa-41a9-b50c-d88e4cf190f2.json) · [Source-visible veto](receipts/swarm-2026-12-05T03-16-56-979Z-8ac76797-cbb8-403c-8e62-dba3fed84eee.json) · [Reviewer controls](receipts/reviewer-eval-2026-12-05T03-17-09-036Z-6ac63501-fc30-4961-8c5b-a9b2417539bb.json)

### What one module cost

The accepted cycle used 1,387 input and 178 output tokens across three model calls. Its 293-byte module selected `cart` and `dock`. All six executable checks ran locally. Repeating the task with the privacy boundary enabled also produced that selection. A separate nine-case test verified the configured masks, denials and authorized rehydration, including a local model round-trip with an opaque token. [Accepted cycle](receipts/swarm-2026-12-05T03-20-15-122Z-838449b6-4a67-4f97-8106-b420030c99da.json) · [Protected cycle](receipts/swarm-2026-12-05T03-27-56-878Z-a10abef1-b2d0-4c86-837c-3f4fa53c02be.json) · [Privacy checks](receipts/privacy-check-2026-12-05T03-26-15-909Z-0cee8f1c-27e0-4158-a87c-1327f8ab357e.json)

Run `npm run demo:swarm -- --live` on the configured local models. For the next brief, change the tie rule and include a plausible candidate that only fails an unseen case. Compare reviewer acceptance on correct work with rejection of that candidate. A reviewer who merely approves every green report would be easy to expose.
