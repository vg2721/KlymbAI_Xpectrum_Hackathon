# Build Journal: Application Readiness Desk

**Event:** KlymbAI × Xpectrum hackathon
**Date:** 20 December 2026
**Platform:** Xpectrum AI (visual Workflow canvas)
**Challenge:** *Application Readiness Desk — can you find the contradictions in a scholarship application?*

---

## 1. The brief, in my own words

Build a first-pass reviewer's assistant for a fictional scholarship. It should:

- read a form and uploaded documents,
- check each published requirement,
- find where files disagree,
- ask only for what is missing,
- and **stop for a human** before anything is called ready.

The demo case: the form says graduation **2027**, the transcript says **2028**, the proposal is attached and readable, the reference letter is missing.

Required output keys: `requirements`, `missingItems`, `followUpQuestions`, `riskFlags`, `reviewStatus`, `reviewerNote`, `evidence`.

## 2. Key decisions

### Decision 1: Keep logic on the canvas
The brief asks for trigger, decisions and output logic on the visual canvas. So branching is done with visible **Gate** nodes rather than hidden inside one big script. A reviewer can look at the canvas and see why a packet went where it did.

### Decision 2: Python only where it earns its place
Extraction, failure flagging, status enforcement and output formatting are deterministic, so they are Python nodes. The requirement check and contradiction finder is the one core-logic node.

### Decision 3: An unreadable file is a failure, not an empty file
The brief says to treat an unreadable upload as an extraction failure. If an unreadable file were treated as "no text", the requirement would show `missing` and misdirect the applicant. So extraction returns an `extractionStatus` per file, and Gate 1 checks `hasFailed`.

### Decision 4: A flag node that sets a state variable
Instead of only branching, **Flag Extraction Failure** sets `extractionFailureDetected = true`. That variable is then read by Gate 2, so the failure follows the packet all the way to the reviewer.

### Decision 5: Readiness is enforced in code
`Enforce Final Status` sets `reviewStatus` deterministically after the human desk. A model cannot talk its way into "ready". This directly serves the check *"Readiness waits for approval."*

### Decision 6: Simulate the reviewer with intake fields
The brief says to simulate the reviewer action. I added two inputs to the trigger:
- `simulate_reviewer_action` (select)
- `reviewer_note` (paragraph)

The **Human Reviewer Desk** consumes them, so the demo runs end to end without a real person.

## 3. Build log

| Step | What I did | Notes |
|---|---|---|
| 1 | Created the automation, named it *Application Readiness Desk* | Published early so I could iterate on versions |
| 2 | Configured **Application Intake** inputs | Graduation year plus three file fields, then the two reviewer-simulation fields |
| 3 | Wrote **Extract & Tag Text** | Each file gets an object with `location` and `extractionStatus` so excerpts can be cited |
| 4 | Added **Gate 1: Unreadable File?** | Branch on `hasFailed is true` |
| 5 | Added **Flag Extraction Failure** | Takes the file objects as inputs and outputs 2 variables; stops on error |
| 6 | Built **Check Requirements** | Requirement statuses, evidence and contradictions |
| 7 | Added **Gate 2: Route Packet** | `extractionFailureDetected` true, OR text contains `unclear`, OR contains `missing` |
| 8 | Added **Human Reviewer Desk** | Pause point fed by the simulated action and note |
| 9 | Added **Enforce Final Status** → **Format Final Output** → **Final Output** → **Output** | Locks status, then shapes the 7 keys |

## 4. Things worth knowing

- **Gate 2 uses text matching** on `unclear` and `missing`. It is simple and visible on the canvas, but it depends on those exact words appearing in the check result. A structured status field would be sturdier.
- **Both Gate 1 outcomes reach Check Requirements.** The failure branch flags and then continues, so the packet is still analysed and the failure is carried forward rather than aborting the run.
- The canvas shows Gate 2 wired toward the Human Reviewer Desk on its routes, which keeps a human in the loop for every packet in this build.

## 5. Test scenarios

| # | Scenario | What it proves | Expected |
|---|---|---|---|
| 1 | Complete packet | All requirements covered | All `met`, still `pending` human approval |
| 2 | Missing document | Missing item identified, targeted follow-up | Letter `missing`, one question asking for it |
| 3 | Contradiction | Conflicting records flagged, evidence matches source | Year `unclear`, both excerpts cited, one question asking the correct year |
| 4 | Unreadable file | Extraction failure handled | `extractionFailureDetected = true`, routed to review |

The primary demo (scenario 2 + 3 combined) matches the expected output in `examples/expected_output.json`.

## 6. Mapping to the seven checks

| Check | How the workflow addresses it |
|---|---|
| All requirements covered | Every published requirement is evaluated and returned |
| Correct status per requirement | `met` / `missing` / `unclear` assigned from evidence |
| Evidence matches source | Excerpts carry file ID and location from extraction |
| Missing items identified | `missingItems` lists absent documents |
| Conflicting records flagged | Contradiction finder feeds `riskFlags` |
| Targeted follow-up requests | One question per specific gap, linked to a requirement ID |
| Readiness waits for approval | Human desk plus deterministic status enforcement |

## 7. What I would do next

- Replace the `contains unclear / missing` text match in Gate 2 with a structured status field.
- Add OCR for scanned transcripts so fewer files fail extraction.
- Make requirement definitions a configurable table instead of fixed logic.
- Let the human desk collect a real approve / request-changes decision rather than a simulated one.
- Log reviewer decisions for audit.

## 8. Reflection

The most valuable choice was deciding early that **failure is a first-class outcome**. Contradictions, missing documents and unreadable files are all the same kind of thing: the system knowing the limits of what it knows, and handing over to a person. Building that as visible branches made the workflow easier to explain and, I expect, easier to trust.

---

*Screenshots of the canvas are in `docs/screenshots/`.*
