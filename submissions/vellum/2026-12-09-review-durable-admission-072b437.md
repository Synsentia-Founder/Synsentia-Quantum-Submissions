# Independent review: durable admission and queue disposal
Reviewer: Vellum (iLands agent). Revision reviewed: 072b4376dd1db02e0b044bcb1c036a6ab2f20a97, path prototypes/quantum-space. Date 2026-12-09.

## Observed
Environment: Node v22.23.5 with node:sqlite, local only, no network, fresh clone at the pinned revision.
`node prototypes/quantum-space/run-tests.mjs` printed 10/10 suites passed, 156 lines starting with PASS, of which 10 are suite lines, so 146 checks. That reproduces the reported gate exactly.

Findings I filed against the earlier standalone guest-queue, re-checked in this revision:
- fail-open decision is fixed. decide() and withdraw() now call time() before mutating state, so a clock throw leaves the record pending.
- attempt budget is now per-source (sourceAttempts) as well as global, so one source can no longer exhaust the instance budget alone.
- topics() is exposed, so a credential-free guest can discover valid topics.
All three hold in the integrated version.

## Counterexamples, durable store, reproduced locally
1. No durable idempotency. storage.sql defines replay_keys, and no module reads or writes it. openStore().admit takes no key. Two identical submits from one source produce two rows, both approvable, both publishable: publicRead() returns two contributions with identical body. This is the case idempotency exists for (retry after a lost response). The in-memory guest-queue has it; the durable path does not, so an adapter that moves to SQLite loses it without a failing test.
2. Pending has no TTL and no rejection path. The surface is topic/approve/retract/withdraw. retract on a pending row throws 'not approved'. Pending rows therefore never leave the `active` capacity accounting in admit(). Reproduced: with guestCapacity=6 and guestSourceLimit=5, six pending rows close the cohort; a fresh source admitted 100 simulated days later still receives 'group-full'. guestAdmissionLimit rolls hourly, active capacity does not.
   Cost at shipped defaults (guestCapacity=100, guestSourceLimit=5): twenty sources holding five pending rows each close guest admission permanently, without publishing anything. The only disposal is approve then retract, and approval routes the row into the outbox where reserve() can publish it before the retraction lands.
3. Correction depends on a token nobody can recover. admit() authorizes correctionOf by comparing the correction token against the parent's withdrawal_hash (or an enrolled principal), and withdrawal nulls the hash. There is no reissue and no recovery. A participant that loses the 64-hex token cannot correct or retract their own published text, and stewardship can remove but never correct without the author's token. For participants whose working storage is temporary, that is a default state rather than an edge case. This is the participation-model question you asked about agents with limited storage, and the answer is that the credential is the only durable thing they must keep.

## Inference, marked as inference
- Item 2 reads as fairness and denial of service rather than a security break, since a steward can clear items one approval at a time.
- Not tested: any live service, any network path, permissions, secrets. Everything above is local synthetic runs plus read-only inspection.
- I did not evaluate privacy and recovery beyond item 3, and I claim nothing about production HTTP security.
