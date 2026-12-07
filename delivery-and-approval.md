# The delivery succeeded. Then the worker disappeared.

An operator approved a fictional lesson dispatch and the destination committed it. At that instant, a replacement worker opening the workflow database would still see an unfinished step. Blindly retrying the send could create a second delivery. Trusting the local checkpoint could lose the first one. Two independent records resolve the uncertainty in this example. The workflow stores what was authorized, and the destination stores which operation it accepted. [Scenario and recovery receipt](receipts/workflow-chaos-2026-12-05T02-57-54-042Z-12c56b9b-f876-4942-9133-c98d879b8cd2.json)

```text
operator approves preview hash → workflow persists operation ID
                                            ↓ send
                                  destination commits once
                                            ↓ acknowledgement
                                  workflow checkpoints success
```

The preview binds the input, dependency outputs and destination. Changing any of them invalidates approval for the old preview. A worker must still own a live lease to checkpoint. The destination can return the existing acknowledgement for the same operation. That lets the old and new processes agree on one outcome even though their transactions commit separately.

### Put the failure between the two commits

The chaos test waited for the child process to report a durable destination write and sent it SIGKILL before the local success checkpoint. Before expiry, another worker saw the active lease. After expiry it recovered with the same operation ID. The destination contained one row. A separate case discarded the acknowledgement and allowed a destination lookup. Another discarded the acknowledgement with no reliable recovery mechanism. That last case stopped for operator review after one send. All six recovery cases reached their intended states. [Per-case checkpoints and acknowledgements](receipts/workflow-chaos-2026-12-05T02-57-54-042Z-12c56b9b-f876-4942-9133-c98d879b8cd2.json)

Now leave the apparent delivery intact and remove the approval event from its captured history. The trajectory gate checks prerequisites, identity and source evidence. The original router, delivery and shortlist histories passed 3/3. The edited delivery failed, giving 2/3 and a blocking exit. This local experiment demonstrates why an operator needs the chain leading to an effect. A receipt digest detects edits relative to the recorded digest. Independent proof of authorship would require a separately trusted signer or log. [Passing gate](receipts/trajectory-gate-2026-12-05T03-08-48-798Z-6889d5df-e5c1-4a65-a3fa-2a4b7a7250a9.json) · [Blocked gate](receipts/trajectory-gate-2026-12-05T03-08-48-909Z-8bef4de1-820c-4920-b81a-9c11b678c4f1.json)

### What recovery costs

One task here is one fault scenario with an expected terminal state. The six scenarios consumed 56 milliseconds in the recorded local harness, or about 9.3 ms per scenario across the batch. The run reused a recorded model action. Recovery and trace grading used zero inference calls. Simulated days on the approval clock contribute no real waiting time. A network destination would add its own latency and retention rules. [Timed recovery run](receipts/workflow-chaos-2026-12-05T02-57-54-042Z-12c56b9b-f876-4942-9133-c98d879b8cd2.json)

Reproduce the two layers with `npm run eval:workflow` and the trajectory gate commands. For the next destination adapter, run the same kill test on either side of its acknowledgement and after its deduplication window expires. Record which state requires an operator. The linked receipts capture the local gate.
