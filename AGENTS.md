# Smart Bedroom — binding agent instructions

This repository implements a spatial room operating system, not a dashboard aggregating independent web interfaces. Read [the design contract](design-contract/README.md) before implementation. Normative requirements use MUST. The owner alone may approve reductions in visual fidelity, interaction behavior, hardware integration or safety. A temporary implementation must be explicitly labeled and cannot pass its final gate.

## Execution
Read the contract index, then only the relevant focused documents. Inspect existing code and deployed services before choosing paths; do not assume the empty initial repository describes the live Raspberry Pi. Preserve working systems and migrate incrementally. Use one shared schema and fixture; parallelize disjoint tracks with explicit ownership; integrate frequently. Prefer targeted commands, compact structured summaries and test evidence over repeated broad audits or verbose narration. Never save tokens by omitting features, visual QA, failure handling or tests.

## Non-negotiable
- One persistent, interactive 3D room, with object-focused cinematic camera travel and minimal fluid contextual controls.
- Real lighting state and synchronized spatial effects across physically independent controllers; simulated, predicted, stale and confirmed states are distinguishable.
- Actual licensed React Bits Pro effects for designated UI transitions; no generic fade/slide substitute accepted. Do not publish restricted assets or credentials in this public repository. Verify license terms and use an approved private/local integration path.
- Existing electrical limits, local fallback, door-lock authorization and mechanical safety remain intact. No live firmware flash, lock actuation, destructive changes, or public exposure of local services without explicit deployment authorization.
- No private room photographs, precise layout of the real room, credentials, IPs or occupant records in public Git.
- Report each gate as PASS, FAIL, BLOCKED or NOT RUN with reproducible evidence. A build passing is not visual approval; physical operation cannot be inferred from simulation. Owner visual review required before declaring final fidelity accepted.

Start with [implementation brief](design-contract/IMPLEMENTATION.md). If any linked contract is absent, report it and do not invent its requirements.
