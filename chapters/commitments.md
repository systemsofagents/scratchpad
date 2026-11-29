# Commitments

**Status: proposed.** Give work that must outlive a conversation an explicit owner and a way to reach resolution. A human or an agent can own a commitment. The harness keeps track of what needs to happen next, even when nobody is talking.

## Make the promise explicit

Record the promised outcome, who accepted ownership, the source decision and current constraints, the next trigger or due time, and what would count as done. At acceptance, say what evidence will establish that outcome and where to check for it. Give the record a stable ID. A proposal or an assignment is not yet an accepted commitment; a person can decline or renegotiate it. Changing the outcome or owner updates the same record without erasing the earlier decision.

The record is separate from a chat summary or the turn that created it. A [shared session](shared-session.md) can surface the commitment to the group, and an [uncapped session](uncapped-session.md) can recover the original discussion. Neither needs to replay the conversation to know what's still open. Use [facts and assumptions](facts-and-assumptions.md) to distinguish evidence that supports the work from premises that still need checking.

## Have the harness drive follow-through

1. **Wake the right owner.** Persist the next check, dependency, or deadline. Start an agent attempt when due; notify a human only when they need to act or decide. Keep work visible when it's blocked, overdue, or waiting on someone.
2. **Act on the current version.** A correction or cancellation invalidates queued work that no longer fits. The commitment ID survives; each [execution attempt](../CONCEPTS.md#activation) has its own ID. A replaced attempt may not post a result or initiate a new external action. Recheck current [authority](agent-identity-and-delegation.md) before any effect. A commitment does not grant permission.
3. **Resolve with evidence.** Check the promised result, not just the last step the agent took. When closing as fulfilled, attach an evidence reference to the current version and record what it verifies and when. A later wake should be able to explain the resolution or see what still needs checking. If an external write times out, reconcile before retrying or claiming success. If the evidence is unavailable, keep the work open or blocked with a next check or escalation. Record cancellation and failure separately.

Use a commitment when someone is counting on follow-through. Routine conversational requests that finish in one turn need no separate record.

## Match the evidence to the promise

- **Edit or publish.** Permission to edit does not show the edit happened. Read back the intended document revision to verify an edit. For a promise to publish, check that revision at the live destination; a push or a successful build is only an intermediate step.
- **Send or deliver.** A generated chart shows that the artifact exists. A service receipt can show it accepted the right attachment for the intended conversation. Track delivery and read acknowledgment separately, and claim them only when the service or recipient confirms them.
- **Repeat.** For an hourly report, attach evidence to each occurrence. A successful send resolves that occurrence, not the standing commitment. Keep future wakes until the agreed stop condition is met or the commitment is canceled.

## First study

Compare a transcript-only workflow against a commitment record with durable triggers. In a shared workflow, a human agrees to supply a document and an agent agrees to submit it once approved. Restart between steps, revise the request while an attempt is queued, and simulate a connector timeout after submission. Check that the right owner is prompted, the current instruction wins, and the submission is verified without being duplicated. A successful push that never reaches the live destination must not close a publication promise. The first confirmed send of a recurring report must not stop later wakes. Measure timely resolutions, commitments left open or lost, unsupported completion claims, and unnecessary interruptions.
