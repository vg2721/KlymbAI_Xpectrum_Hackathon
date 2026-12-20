[README.md](https://github.com/user-attachments/files/36612017/README.md)
# Application Readiness Desk

> A first-pass scholarship application review workflow, built visually on **Xpectrum AI**.
> It finds contradictions, flags missing documents, asks only the questions needed to close gaps, and **never decides readiness without a human**.

Built for the **KlymbAI × Xpectrum hackathon** challenge *"Can you find the contradictions in a scholarship application?"*

All data in this repo is **fictional / synthetic**.

---

## What it does

A scholarship reviewer receives a form plus supporting documents. This workflow does the tedious first pass:

1. **Intakes** the form and uploaded files.
2. **Extracts text** and tags every excerpt with a **file ID** and a **location**.
3. **Treats unreadable uploads as extraction failures**, not as empty documents.
4. **Checks each published requirement** and marks it `met`, `missing` or `unclear`, citing supporting excerpts.
5. **Detects conflicts between files** (e.g. the form says one graduation year, the transcript says another).
6. **Asks targeted follow-up questions** only for specific gaps.
7. **Routes** incomplete or uncertain packets to a human reviewer and **pauses** for approval.
8. **Emits a fixed 7-key JSON output.**

The selection decision always stays with people. The workflow only helps reviewers find evidence and request what is missing.

---

## Workflow on the canvas

All trigger, decision and output logic lives on the Xpectrum visual canvas.

![Intake to routing](docs/screenshots/canvas-intake-to-routing.png)
![Review to output](docs/screenshots/canvas-review-to-output.png)

```
Application Intake (trigger)
      │
      ▼
Extract & Tag Text  (Python, failure handling, file_id + location per excerpt)
      │
      ▼
Gate 1: Unreadable File?  ── hasFailed is true ──► Flag Extraction Failure
      │ else                                         (sets extractionFailureDetected = true)
      ▼                                                        │
Check Requirements  ◄──────────────────────────────────────────┘
 (requirement check + contradiction finder)
      │
      ▼
Gate 2: Route Packet
   extractionFailureDetected is true
   OR text contains "unclear"
   OR text contains "missing"
      │
      ▼
Human Reviewer Desk  (human review / pause point)
      │
      ▼
Enforce Final Status  (deterministic reviewStatus)
      │
      ▼
Format Final Output  (the 7 required keys)
      │
      ▼
Final Output ──► Output
```

### Nodes

| Node | Type | Purpose |
|---|---|---|
| **Application Intake** | Trigger | Collects `form_graduation_year`, `transcript_file`, `proposal_file`, `reference_letter_file`, plus `simulate_reviewer_action` (select) and `reviewer_note` (paragraph) to simulate the human step. |
| **Extract & Tag Text** | Python | Reads each file, returns an excerpt object per file with `location` and `extractionStatus`. Failures are captured, not thrown away. |
| **Gate 1: Unreadable File?** | Branch | `hasFailed is true` goes to the failure flag; otherwise straight to requirement checks. |
| **Flag Extraction Failure** | Python | Sets `extractionFailureDetected = true` so the packet cannot look clean downstream. |
| **Check Requirements** | Core logic | Evaluates every published requirement and finds contradictions across files. |
| **Gate 2: Route Packet** | Branch | Sends anything failed, `unclear` or `missing` to review. |
| **Human Reviewer Desk** | Pause point | Takes the simulated reviewer action and note. |
| **Enforce Final Status** | Python | Sets `reviewStatus` deterministically so readiness cannot be reached without approval. |
| **Format Final Output** | Python | Builds the 7 required keys. |
| **Final Output / Output** | Output | Returns the JSON. |

---

## Output contract

```
requirements, missingItems, followUpQuestions,
riskFlags, reviewStatus, reviewerNote, evidence
```

Every follow-up question and every evidence excerpt links back to a **requirement ID** and a **file reference**.

### Requirement statuses

| Status | Meaning |
|---|---|
| `met` | Supported by at least one readable excerpt, with no conflict. |
| `missing` | No document or value supplied. |
| `unclear` | Evidence exists but conflicts, or cannot be confirmed. |

---

## Demo case (fictional)

| Item | Input | Expected result |
|---|---|---|
| Graduation year | Form says **2027**, transcript says **2028** | `unclear`, both records cited, risk flag raised |
| Project proposal | Attached and readable | `met` |
| Reference letter | Not attached | `missing` |
| Review status | n/a | Stays **pending** until a person reviews |

Expected follow-up questions:

1. Which graduation year is correct, 2027 or 2028?
2. Please upload the reference letter.

See [`examples/expected_output.json`](examples/expected_output.json).

### Scenarios covered

- **Complete packet** — all requirements met, still waits for human approval.
- **Missing document** — letter absent, flagged and requested.
- **Contradiction** — 2027 vs 2028, flagged and both sources cited.
- **Unreadable file** — treated as an extraction failure and routed to review.

---

## How to run

1. Open the **Application Readiness Desk** automation in your Xpectrum workspace.
2. Click **Run**.
3. Fill in the intake form (graduation year, the three files).
4. Choose a value for **Simulated Reviewer Action** and optionally add a **Reviewer Note**.
5. Read the 7-key JSON from the **Output** node.

---

## Design principles

- **Humans decide.** The workflow cannot mark a packet ready on its own.
- **Evidence over assertion.** No status without a cited excerpt, or an explicit absence.
- **Fail loudly.** An unreadable file is a failure, never a silent "no text".
- **Ask less.** Follow-ups target one specific gap each.
- **Deterministic finish.** Final status is enforced in code, not left to a model.

---

## Repo layout

```
.
├── README.md
├── JOURNAL.md                  # build log and decisions
├── docs/screenshots/           # canvas captures
└── examples/expected_output.json
```

## Hackathon scoring checks

All requirements covered · Correct status per requirement · Evidence matches source · Missing items identified · Conflicting records flagged · Targeted follow-up requests · Readiness waits for approval

---

## License

MIT. Fictional data only.
