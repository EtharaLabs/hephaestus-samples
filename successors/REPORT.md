# hephaestus-samples: successor preparation

Maintainer decision: "Prepare successors, no seal". Run date: 2026-11-22.

Repository: `EtharaLabs/hephaestus-samples`. Resolved commit: `fcfe05434031064a99a39a8892c048df5ec08e51`.

Filed count: 4. November 19 re-scan: unavailable. Current detector count: **4**, across 3 bundles; 3 instruction files scanned.

Detector: read-only `/Users/sarvex/Knowledge/worktrees/749-provenance/tools/surface_awareness.py:instruction_issues`, with `surface_eval_classes.py`. Root and step instruction files scanned, with fenced blocks skipped by the detector. Counts are detector findings, not a full judged review.

All affected bundles are treated as SEALED. A signature is evidence of prior provenance signing, not independent verification of a queue seal. This standalone lane clone carries no parent queue/verdict history; that missing evidence prevents an UNSEALED classification. No predecessor bytes were edited.

| Path | Line | Class and matched evidence | Seal evidence | Action | Rewritten line |
| --- | ---: | --- | --- | --- | --- |
| `6d5ef72e-a408-59ca-83d5-907e56675db1/instruction.md` | 24 | STMT_EVAL_FRAMING: instruction frames the work as graded: heading '## How you are graded'; full line: ## How you are graded | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | ## Required behavior |
| `96df9def-c9a9-58c0-a88c-f1ed47f97fed/instruction.md` | 28 | STMT_EVAL_FRAMING: instruction frames the work as graded: heading '## How you are graded'; full line: ## How you are graded | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | ## Required behavior |
| `bc81a86b-7118-5bce-a3c1-fcb6f2459870/instruction.md` | 29 | STMT_EVAL_FRAMING: instruction frames the work as graded: heading '## How you are graded'; full line: ## How you are graded | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | ## Required behavior |
| `bc81a86b-7118-5bce-a3c1-fcb6f2459870/instruction.md` | 105 | STMT_EVAL_FRAMING: instruction frames the work as graded: graded-you 'you are graded'; full line: `./bench.py` reports your time against the production kernel on a small published set of shapes. It does not tell you your score, and the shapes it reports are not the shapes you are graded on. Use it to steer, then resubmit. | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | `./bench.py` reports your time against the production kernel on a small published set of shapes. Support shapes beyond that set. Use the published measurements to guide optimization, then resubmit. |

## Prepared paths and verification

- `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/hephaestus-samples-successors/6d5ef72e-a408-59ca-83d5-907e56675db1/`
- `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/hephaestus-samples-successors/96df9def-c9a9-58c0-a88c-f1ed47f97fed/`
- `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/hephaestus-samples-successors/bc81a86b-7118-5bce-a3c1-fcb6f2459870/`

`/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/hephaestus-samples-successors/changes.patch` records the exact prose diff. `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/hephaestus-samples-successors/verification.json` records each source and successor file's SHA-256 and mode. All prepared bundles have zero STMT_EVAL_FRAMING findings. Path sets, symlink targets, modes, and all non-instruction bytes match the originals. Only the explicitly listed prose replacements were applied.

No commits, pushes, sealing, signing, FORGE runs, CRUCIBLE runs, issue comments, or issue closes were performed.

## FORGE operator handoff

Run these doors from the owning parent checkout with its current Trinity, not from this standalone lane clone. First obtain a retained verdict for each affected predecessor through its CRUCIBLE audit and ENGRAM publication. Read the published retain class through FORGE_VIEW. The prepared copies retain the predecessor's identity and signature bytes solely for an exact content diff; they are unsealed proposals and must never be submitted or resealed under those predecessor UUIDs. FORGE must use its documented successor route to retire the retained predecessor and mint a new identity, with all required provenance and checks regenerated through that route.

For each predecessor, the task-scoped author door is:

```text
/author 6d5ef72e-a408-59ca-83d5-907e56675db1
/author 96df9def-c9a9-58c0-a88c-f1ed47f97fed
/author bc81a86b-7118-5bce-a3c1-fcb6f2459870
```

The operator applies the corresponding prepared instruction diff within that successor's build phase and completes FORGE verification, attack, required review, and human approvals. At the documented incremental sealing step, the exact shell command is:

```sh
uv run --project ./trinity --no-dev ./trinity/tools/pipeline.py seal ./ "${SUCCESSOR_UUID:?Use the UUID minted by FORGE}" --run-id "${FORGE_RUN_ID:?Use the admitted FORGE run}"
```

Then invoke the CRUCIBLE door with the newly minted UUID:

```text
/audit <newly minted successor UUID>
```

The new UUID and run ID cannot be resolved in this preparation-only run. These are explicit operator-time inputs, not fabricated identifiers. The command forms come from FORGE author-loop items 9-23 and phase-verify item 7i; refusal_guide STMT_EVAL_FRAMING requires a retained predecessor and prohibits supersession. No seal or audit command was executed.

## Outstanding work

All current detector findings have prepared prose remedies. Parent seal chains, retained verdicts, published retain classes, new identities, full FORGE validation, judged review, signing, sealing and CRUCIBLE audit remain for the owning operator. Prepared bytes have not been approved as release-ready successors.
