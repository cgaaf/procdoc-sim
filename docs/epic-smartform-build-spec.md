# Epic Build Request — POCUS Procedure Documentation SmartForms

**Ticket type:** Build request (NoteWriter / SmartForm / SmartPhrase + SmartList)
**Requesting group:** Emergency Medicine — Point-of-Care Ultrasound (POCUS)
**Requested by:** cgaafary@gmail.com
**Date submitted:** 2026-06-03
**Priority:** Normal
**Epic applications involved:** ClinDoc / NoteWriter, SmartTool (SmartList + SmartText + SmartPhrase), Cogito (charge/CPT capture)

---

## 1. Summary

We have built and clinically validated an **interactive reference simulator** for our six
POCUS procedure-documentation smartforms. We are now asking the Epic analyst team to build
these six smartforms in Epic so that emergency clinicians can document POCUS studies and
generate a structured procedure note at the bedside.

**This is the single most important sentence in the ticket:** the live simulator *is* the
spec. It is a clickable, working model of the exact behavior, layout, option lists, and
generated note text we want. Rather than describing every interaction in prose, this document
pairs each requirement with a link to the live demo so you can click it and watch the note
build in real time.

> **Live reference simulator:** https://procdoc.gaafary.com
> (The root URL redirects to the FAST exam. Per-exam URLs are in each section below.)

The simulator's left pane is the data-entry form (what the clinician fills out). The right
pane is the **live-generated procedure note** — it updates on every click. The note in the
right pane is the target output the Epic build must reproduce.

---

## 2. How to use this document with the simulator

1. Open the demo URL for the exam you are building (e.g. https://procdoc.gaafary.com/fast).
2. Read that exam's section in this document to get the element list, option values,
   selection behavior, conditional logic, and a sample of the generated note.
3. In the demo, click buttons and watch the right-hand note pane change. That is the
   behavior to replicate.
4. Use the **"Normal …" preset buttons** and the **Reset** control in the demo to quickly
   see how a fully-normal study reads versus a positive study.

Each finding in the simulator maps cleanly to an Epic build object. The mapping is summarized
in §8 (Glossary). The short version:

| Simulator concept | Epic build object |
|---|---|
| Single-select button group / tri-state finding | **single-response SmartList** |
| Multi-select button group | **multiple-response SmartList** |
| Per-finding free-text "comment" (the document icon) | **`***` free-text SmartList / wildcard** appended in parentheses |
| Boilerplate paragraphs (consent, advisory, attestation) | **SmartText** |
| A whole exam form | **SmartPhrase** (or NoteWriter macro / SmartForm) that assembles the SmartLists + SmartText |
| "Normal" preset buttons | **SmartPhrase defaults** or a one-click "normal" SmartPhrase variant |
| Auto-calculated interpretation, conditional show/hide, auto "Views obtained" | **SmartForm logic** (see §3.7 / §8 for feasibility notes) |

---

## 3. Global conventions (apply to all six smartforms)

These behaviors are shared across every exam. Build them once and reuse.

### 3.1 Display label vs. stored value vs. note output — read this first

This is the most common source of confusion, so it is called out up front. For many findings
there are **three distinct strings**:

1. **Button label** — what the clinician sees and clicks (e.g. `No Effusion`).
2. **Stored value** — the internal selection (e.g. `Negative`).
3. **Note output text** — what actually prints in the note (e.g. `negative for pericardial effusion`).

In Epic SmartList terms: the **choice display name** = button label, and the **output text**
of that choice = note output text. The per-exam tables below give all three where they differ.

### 3.2 Selection types

- **Single-select** — exactly one choice; clicking the selected choice again clears it.
- **Multi-select** — any number of choices; toggle on/off independently.
- **Tri-state finding** — a special single-select rendered as three (sometimes four) equal
  buttons in this fixed order: **[Negative/absent] [Positive/present] [Indeterminate] [N/A]**.
  Only the studies that list an N/A option get the fourth button (e.g. "Not obtained",
  "Not visualized").

### 3.3 Exclusive options within a multi-select

Some multi-select lists contain choices that are mutually exclusive with the rest. Selecting
an exclusive choice clears all others; selecting any normal choice clears the exclusive ones.
Example (FAST hemithorax): `Normal Lung Slide`, `Not obtained`, and `Indeterminate` are
exclusive — you cannot have "Normal Lung Slide" **and** "Pleural effusion" at the same time.
Exclusive choices are listed per element below.

### 3.4 Per-finding free-text comment

Almost every finding has an optional free-text comment (the small document icon next to it).
When present, the comment is appended to that finding's note line in parentheses, e.g.
`LV Function: Reduced (EF ~35%, regional wall motion abnormality)`. In Epic, model this as a
free-text wildcard (`***`) attached to that finding, rendered only when filled.

### 3.5 Required vs. optional sections

Every form's **first section is "Indication" and is Required.** Soft Tissue additionally
requires **Body Part**. Findings sections are optional — clinicians document only the windows
they obtained.

### 3.6 Section suppression (conditional rendering of the note)

A findings section only appears in the generated note when at least one finding in it has been
documented. If the clinician documents only cardiac windows, the note shows only the Cardiac
section (and only the cardiac CPT). This drives CPT capture too (see §3.8). In Epic this is the
"don't print empty sections" behavior — typically handled with SmartForm conditional sections
or by leaving unselected SmartLists empty so their lines collapse.

### 3.7 Auto-calculated / derived content

Several forms derive content automatically from the findings:

- **Interpretation** (FAST, DVT) is auto-selected from the findings (see each exam's
  interpretation rules). The clinician can still override.
- **"Views obtained"** (FAST) and **"Side"** (DVT) are derived from which findings were filled.
- **Conditional reveal** (Cardiac/Lung, OB) — some elements only appear after a parent
  selection (e.g. pericardial effusion *size* only shows once "Pericardial Effusion = Present").

> **Feasibility note for the build team:** auto-calculation and conditional reveal are the only
> behaviors that may not map 1:1 to a plain SmartPhrase. They are straightforward in a
> **SmartForm** with conditional logic, or can be approximated with NoteWriter buttons /
> multiple SmartPhrase variants. If full auto-calc is not feasible in the first build, the
> acceptable fallback is to make Interpretation a **manual single/multi-select SmartList** with
> the same option list, and to always show conditional elements. Please flag in §10 which
> approach you'll take so we can confirm it's clinically acceptable.

### 3.8 CPT / charge capture

Each documented region drives a CPT code. The codes are listed per exam. The note prints the
CPT line(s) only for regions actually documented, plus a modifier reference block. Please
coordinate with Cogito/charge capture on whether these should also drop charges or are
reference-only text. **Today they are reference text in the note.**

### 3.9 Limitations

Every form ends its findings with a **multi-select "Limitations"** list. If none selected, the
note prints `Limitations: none`. Each exam has its own limitations option list (some share a
common base). Lists are given per exam.

### 3.10 Repeat procedure (FAST, Cardiac/Lung, Soft Tissue, Gallbladder, OB)

These forms expose a "repeat procedure" toggle. When set, the clinician picks **same physician**
(CPT modifier **-76**) or **different physician** (modifier **-77**) and optional reasons
(e.g. "Clinical status change", "Assess effectiveness of resuscitation"). This adds a
"Repeat procedure …" line and the appropriate modifier. **DVT does not offer repeat procedure.**

### 3.11 Provider / header / attestation boilerplate

Every note opens with:

```
Ultrasound - Point of Care   (bold title)

Performed by: <Performing provider>
Authorized by: <Authorizing provider>
```

…and (when any findings exist) closes with an attestation block:

```
Images obtained and saved.

<Performing provider>
Emergency Medicine
<MM/DD/YYYY h:mm AM/PM>
```

Default provider value in the demo is `Emergency, Attending Physician, MD`; in Epic these pull
from the logged-in user / authorizing provider. The date/time defaults to "now" but is editable.

### 3.12 Consent / Standard Precautions / Time-out block

The engine supports a **"Consent and Standard Precautions"** block (verbal/implied consent
paragraph, standard-precautions paragraph, and a time-out paragraph). **It is currently turned
OFF for all six exams**, so the live demo does not display it, and the first Epic build should
match the demo (omit it). The full text is provided in §4.5 as a reusable SmartText in case the
group later wants to enable it per-exam.

---

## 4. Reusable boilerplate (build as shared SmartText)

These blocks are identical across exams — build each once as a SmartText and reference them.

### 4.1 Title
```
Ultrasound - Point of Care
```
(bold; the Cardiac/Lung exam appends ` — Cardiac/Lung`)

### 4.2 Provider block
```
Performed by: <performing provider>
Authorized by: <authorizing provider>
```
(DVT adds a third line: `Comments: Lower Extremity Venous Thrombosis Evaluation`)

### 4.3 Modifier reference (printed under CPT lines when findings exist)
```
Relevant modifier reference:
-26: Professional component (interpretation and report)
-TC: Technical component (equipment and supplies)
```
Append when repeat procedure: `-76: Repeat procedure, same physician` **or**
`-77: Repeat procedure, different physician`.

### 4.4 Attestation block
```
Images obtained and saved.

<performing provider>
Emergency Medicine
<date time>
```

### 4.5 Consent and Standard Precautions block (currently disabled — see §3.12)
```
Consent and Standard Precautions

Consent was obtained verbally from the patient or appropriate guardian. In emergent
situations where the patient was unable to provide consent, implied consent was utilized.
Informed them of alternatives to comprehensive imaging, limitations of study, possibility of
follow up studies required, and possibilities of referral.

Standard precautions of appropriate PPE and cleaning of the probes per the AIUM and ACEP EUS
Guidelines for Infection Control were maintained during the procedure and following its
conclusion.

A time out was performed prior to initiation and all available imaging was done at the bedside
and interpreted by the performing clinician. Patient was identified via their wrist band and
verbal acknowledgement.
```

### 4.6 Note output transformation rules for tri-state findings

For most tri-state findings the note line is built from the view/finding label plus the
selection:

| Selection | Note phrasing |
|---|---|
| Negative / absent | `<View> view negative for <finding>` (or `<Label>: <Absent text>`) |
| Positive / present | `<View> view positive for <finding>` (or `<Label>: <Present text>`) |
| Indeterminate | `<View> view indeterminate for <finding>` |
| N/A (Not obtained / Not visualized) | `<View> view not obtained` |

The exact phrasing per finding is in each exam's table. **When in doubt, click it in the demo
and copy the right-pane text verbatim.**

---

## 5. FAST / E-FAST exam

> **Demo:** https://procdoc.gaafary.com/fast — this is the **canonical reference** for layout,
> styling, and behavior. When building any exam, match the FAST patterns.

### 5.1 CPT codes (printed per region documented)

| Region documented | CPT | Description |
|---|---|---|
| Cardiac | 93308 | Transthoracic echocardiography, limited |
| Abdominal | 76705 | Ultrasound, abdominal, limited |
| Thoracic / lungs | 76604 | Ultrasound, chest |

Plus the §4.3 modifier block. Repeat procedure adds -76 / -77.

### 5.2 Elements

**Indication** (Required) — multi-select, commentable:
`Blunt Trauma` · `Penetrating Trauma` · `Abdominal Pain` ·
`Concern for pathologic free fluid in abdomen and/or pericardium`

**Cardiac** — tri-state findings (commentable via finding comment):

| Label | Stored values | Note phrasing |
|---|---|---|
| Subxiphoid (buttons: No Effusion / Pericardial Effusion / Indeterminate / Not obtained) | Negative / Positive / Indeterminate / Not obtained | `Subxiphoid view negative\|positive\|indeterminate for pericardial effusion`; `Subxiphoid view not obtained` |
| Parasternal Long (same buttons) | Negative / Positive / Indeterminate / Not obtained | `Parasternal long view …` (same pattern) |

**Abdominal** — tri-state findings, buttons: **No Free Fluid / Free Fluid / Indeterminate / Not obtained**:

| Label | Stored values | Note phrasing |
|---|---|---|
| RUQ (Morrison's Pouch) | Negative / Positive / Indeterminate / Not obtained | `RUQ (Morrison's Pouch) view negative for free fluid`, etc. |
| LUQ (Splenorenal) | same | `LUQ (Splenorenal) view …` |
| Bladder (Suprapubic) | same | `Bladder (Suprapubic) view …` |

**Thoracic** — multi-select per side, commentable. Left Hemithorax and Right Hemithorax each:
`Normal Lung Slide` · `Negative lung sliding` · `Pleural effusion` · `Not obtained` · `Indeterminate`
- Exclusive choices: `Normal Lung Slide`, `Not obtained`, `Indeterminate`.
- Note: `Left hemithorax: normal lung sliding` (values are lower-cased; `Normal Lung Slide` →
  `normal lung sliding`; if only `Not obtained` → `Left hemithorax view not obtained`).

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Subcutaneous emphysema` ·
`Suboptimal acoustic windows` · `Technical difficulties` · `Bowel gas`

### 5.3 Auto-derived content

- **Views obtained** line is assembled from which windows were documented: any cardiac →
  `Subxiphoid` and/or `Parasternal long`; abdominal → the respective view names; lungs with
  substantive findings → `Left hemithorax` / `Right hemithorax`.
- **Interpretation** is auto-selected:

| Condition | Interpretation output |
|---|---|
| Any positive finding | `Positive – <list of positive findings>` (e.g. `pericardial effusion`, `intraperitoneal free fluid (RUQ, LUQ)`, `bilateral negative lung sliding`, `left pleural effusion`) |
| Any indeterminate (no positives) | `Indeterminate FAST – technically limited study (<sites>)` |
| Cardiac negative + abdomen all negative + both lungs normal sliding | `E-FAST Negative x 5 – no pericardial effusion, no intraperitoneal free fluid, normal bilateral lung sliding` |
| Cardiac negative + abdomen all negative (lungs not normal) | `FAST Negative x 4 – no pericardial effusion, no intraperitoneal free fluid` |
| Cardiac not obtained + abdomen all negative | `FAST Negative x 3 – no intraperitoneal free fluid (cardiac view not obtained)` |

### 5.4 Presets (one-click normalizers)

`Normal Cardiac`, `Normal Lung`, `Normal Abdomen`, `Normal FAST` (cardiac+abdomen negative),
`Normal E-FAST` (cardiac+abdomen negative, both lungs normal sliding). Presets fill empty
findings only (they don't overwrite existing selections).

### 5.5 Sample generated note (Normal E-FAST, indication "Blunt Trauma")

```
Ultrasound - Point of Care

Performed by: Emergency, Attending Physician, MD
Authorized by: Emergency, Attending Physician, MD

CPT 93308  Transthoracic echocardiography, limited
CPT 76705  Ultrasound, abdominal, limited
CPT 76604  Ultrasound, chest

Relevant modifier reference:
-26: Professional component (interpretation and report)
-TC: Technical component (equipment and supplies)

Indication: Blunt Trauma

Views obtained: Subxiphoid, RUQ (Morrison's Pouch), LUQ (Splenorenal), Bladder (Suprapubic), Left hemithorax, Right hemithorax

Findings

Cardiac:
Subxiphoid view negative for pericardial effusion

Abdominal:
RUQ (Morrison's Pouch) view negative for free fluid
LUQ (Splenorenal) view negative for free fluid
Bladder (Suprapubic) view negative for free fluid

Thoracic:
Left hemithorax: normal lung sliding
Right hemithorax: normal lung sliding

Limitations: none

Interpretation: E-FAST Negative x 5 – no pericardial effusion, no intraperitoneal free fluid, normal bilateral lung sliding

Images obtained and saved.

Emergency, Attending Physician, MD
Emergency Medicine
06/03/2026 1:46 PM
```

---

## 6. DVT (lower-extremity venous) exam

> **Demo:** https://procdoc.gaafary.com/dvt

### 6.1 CPT codes

| Study extent | CPT | Description |
|---|---|---|
| Bilateral | 93970 | Duplex scan of extremity veins, complete bilateral study |
| Unilateral / limited | 93971 | Duplex scan of extremity veins, unilateral or limited study |

Provider block includes `Comments: Lower Extremity Venous Thrombosis Evaluation`.
No repeat-procedure option for this exam.

### 6.2 Elements

**Indication** (Required) — multi-select, commentable:
`Leg Pain` · `Leg Swelling` · `Leg Erythema` · `Suspected DVT` · `Suspected PE`

**Left Lower Extremity** and **Right Lower Extremity** — each has three **single-select**,
commentable vessel lists. All three use the same choices:
`Completely compressible` · `Incompletely compressible` · `Clot seen within the vein` ·
`Not obtained` · `Indeterminate`

| Element | Note label | Note phrasing |
|---|---|---|
| Common Femoral | Common Femoral Vein | `Common Femoral Vein: <value lower-cased>` |
| Femoral | Femoral Vein | `Femoral Vein: <value lower-cased>` |
| Popliteal | Popliteal Vein | `Popliteal Vein: <value lower-cased>` |

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Edema limiting visualization` ·
`Overlying dressing or cast` · `Prior DVT in the same extremity` ·
`Calf veins not evaluated (protocol limitation)` · `Technical difficulties`

### 6.3 Auto-derived content

- **Side** is derived: vessels documented on left only → `Left lower extremity`; right only →
  `Right lower extremity`; both → `Bilateral lower extremities` (this also picks the CPT).
- **Protocol line:** `Extended compression ultrasound (ECUS) with color flow Doppler was utilized for evaluation.`
- **Interpretation** auto-selects:

| Condition | Interpretation output |
|---|---|
| Any vessel "Incompletely compressible" or "Clot seen within the vein" | `Positive for DVT – <abnormal vessels listed>` |
| All documented vessels "Completely compressible" | `Negative for DVT – complete compressibility of all examined vessels, no intraluminal echogenic material` |
| Mixed/ambiguous (manual) | `Indeterminate – technically limited study, recommend formal vascular duplex ultrasound` |

### 6.4 Always-on advisory block (when any vessel documented)

A **"High-Risk Patient Advisory"** SmartText always prints for DVT studies. Build verbatim from
the demo (two paragraphs covering the ~20% miss-rate caveat and the lovenox/repeat-sonography
counseling). There is also an optional "formal follow-up ordered" line.

### 6.5 Presets

`Normal Left`, `Normal Right`, `Normal Bilateral` (set the corresponding vessels to
"Completely compressible").

---

## 7. Cardiac / Lung exam

> **Demo:** https://procdoc.gaafary.com/cardiac-lung

### 7.1 CPT codes

| Region | CPT | Description |
|---|---|---|
| Cardiac | 93308 | Transthoracic echocardiography, limited |
| Lung | 76604 | Ultrasound, chest |

### 7.2 Elements

**Indication** (Required) — multi-select, commentable:
`Dyspnea` · `Chest Pain` · `Hypotension` · `Hypoxia` · `Cardiac Arrest` · `Tachycardia` ·
`Syncope` · `Suspected PE` · `Trauma` · `Volume Assessment`

**Cardiac:**

| Element | Type | Choices |
|---|---|---|
| Views Obtained | multi-select | `Parasternal Long` · `Parasternal Short` · `Apical 4-Chamber` · `Subxiphoid` · `IVC` |
| Cardiac Activity | tri-state | buttons **Present / Absent / Indeterminate** (stored: Present / Absent / Indeterminate) |
| LV Function | single-select, commentable | `Normal` · `Hyperdynamic` · `Reduced` · `Severely reduced` · `Indeterminate` |
| RV Dilation | tri-state | **Normal / Dilated / Indeterminate** |
| Pericardial Effusion | tri-state | **Absent / Present / Indeterminate** |
| Pericardial Effusion Size | single-select, commentable | `Small` · `Moderate` · `Large` — **only shown when Pericardial Effusion = Present** |
| Tamponade Physiology | tri-state | **Absent / Present / Indeterminate** — **only shown when Pericardial Effusion = Present** |
| IVC | single-select, commentable | `Normal` · `Collapsing` · `Plethoric` · `Indeterminate` |

**Advanced Cardiac** (section starts collapsed):

| Element | Type | Choices |
|---|---|---|
| Wall Motion | tri-state | **Normal / Abnormal / Indeterminate** |
| Valvular Abnormality | tri-state | **Absent / Present / Indeterminate** |
| EPSS | single-select, commentable | `Normal (<7mm)` · `Abnormal (≥7mm)` · `Indeterminate` |
| TAPSE | single-select, commentable | `Normal (≥17mm)` · `Abnormal (<17mm)` · `Indeterminate` |
| MAPSE | single-select, commentable | `Normal` · `Abnormal` · `Indeterminate` |

**Lung** (Left then Right, then a shared pattern element):

| Element | Type | Choices / notes |
|---|---|---|
| Left Zones Imaged | multi-select | `Upper anterior (zone 1)` · `Lower anterior (zone 2)` · `Upper lateral (zone 3)` · `Lower lateral (zone 4)` |
| Left Lung Sliding | tri-state | **Present / Absent / Indeterminate** |
| Left Lung | multi-select, commentable | `A-lines (normal)` · `B-lines (≥3 per field)` · `Pleural Effusion` · `Consolidation` · `Indeterminate` — exclusive: `A-lines (normal)`, `Indeterminate` |
| Right Zones Imaged | multi-select | (same four zones) |
| Right Lung Sliding | tri-state | **Present / Absent / Indeterminate** |
| Right Lung | multi-select, commentable | (same as Left Lung; same exclusive choices) |
| B-lines Pattern | single-select, commentable | `Diffuse B-lines` · `Focal B-lines` · `No B-lines` — **only shown when Left Lung OR Right Lung includes "B-lines (≥3 per field)"** |

> Note on sliding tri-states: the clinically abnormal state ("Absent") is the "present/positive"
> stored value internally. Match the demo button labels exactly.

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Suboptimal acoustic windows` ·
`Technical difficulties` · `Subcutaneous emphysema` · `Mechanical ventilation artifact`

### 7.3 Interpretation — manual multi-select

`echo_interp` is a multi-select list (not auto-calculated):
`Normal cardiac and lung exam` · `Reduced LV systolic function` · `RV dilation/strain` ·
`Pericardial effusion` · `Cardiac tamponade` · `Cardiac standstill` · `Pulmonary edema` ·
`Pleural effusion` · `Pneumothorax` · `Consolidation` · `Volume depletion` · `Volume overload` ·
`Indeterminate`
- Exclusive choices: `Normal cardiac and lung exam`, `Cardiac standstill`, `Indeterminate`.

### 7.4 Conditional behavior (important)

- `Pericardial Effusion Size` and `Tamponade Physiology` appear **only** when
  `Pericardial Effusion = Present`. If the clinician changes pericardial effusion away from
  Present, those two fields are cleared.
- `B-lines Pattern` appears only when either lung has `B-lines (≥3 per field)` selected.

### 7.5 Presets

`Normal Cardiac`, `Normal Lung`, `Normal Cardiac & Lung`, `Pulmonary Edema`, `Reduced LV`.

---

## 8. Soft Tissue exam

> **Demo:** https://procdoc.gaafary.com/soft-tissue

### 8.1 CPT
`CPT 76882 — Ultrasound, extremity, non-vascular, limited`

### 8.2 Elements

**Indication** (Required) — multi-select, commentable:
`Abscess` · `Cellulitis` · `Foreign Body` · `Mass` · `Swelling`

**Body Part** (Required) — multi-select, commentable:
`Head/Neck` · `Chest` · `Back` · `Abdomen` · `Upper extremity - shoulder/arm` ·
`Upper extremity - forearm/hand` · `Lower extremity - hip/thigh` ·
`Lower extremity - leg/foot` · `Groin/perineum`
→ prints as `Body part examined: <list>`

**Soft Tissue Findings** — tri-state:

| Label | Buttons | Stored values |
|---|---|---|
| Fluid Collection | No Fluid Collection / Fluid Collection / Indeterminate | Absent / Present / Indeterminate |
| Foreign Body | Not Visualized / Visualized / Indeterminate | Not visualized / Visualized / Indeterminate |
| Cobblestoning | Absent / Present / Indeterminate | Absent / Present / Indeterminate |

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Suboptimal acoustic windows` ·
`Technical difficulties` · `Wound dressing in place` · `Overlying edema`

### 8.3 Interpretation — manual single-select
`Normal` · `Abscess identified` · `Cellulitis without abscess` ·
`Discrete fluid collection seen (not characterized as abscess)` · `Foreign body identified` ·
`Indeterminate`

### 8.4 Presets
`Normal`, `Abscess`, `Cellulitis`.

---

## 9. Gallbladder exam

> **Demo:** https://procdoc.gaafary.com/gallbladder

### 9.1 CPT
`CPT 76705 — Ultrasound, abdominal, limited`

### 9.2 Elements

**Indication** (Required) — multi-select, commentable:
`RUQ Pain` · `Epigastric Pain` · `Nausea/Vomiting` · `Suspected Cholecystitis` · `Jaundice`

**Gallbladder findings:**

| Element | Type | Choices |
|---|---|---|
| Gallstones | single-select, commentable | `No stones` · `Present` · `Sludge only` · `Stones and sludge` · `Indeterminate` |
| Wall Thickening | tri-state | **Normal (≤3 mm) / Thickened (>3 mm) / Indeterminate** |
| Pericholecystic Fluid | tri-state | **Absent / Present / Indeterminate** |
| Sonographic Murphy's | tri-state | **Negative / Positive / Indeterminate** |
| CBD | tri-state + N/A | **Normal / Dilated / Indeterminate / Not visualized** (stored: `Normal (≤6 mm)` / `Dilated (>6 mm)` / `Indeterminate` / `Not visualized`) |

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Suboptimal acoustic windows` ·
`Technical difficulties` · `Bowel gas` · `Non-fasting patient` · `Post-cholecystectomy`

### 9.3 Interpretation — manual single-select
`Normal` · `Cholelithiasis without cholecystitis` · `Acute cholecystitis` · `Indeterminate`

### 9.4 Presets
`Normal`, `Cholelithiasis`, `Cholecystitis`.

---

## 10. OB / Pelvic exam

> **Demo:** https://procdoc.gaafary.com/obstetric

### 10.1 CPT
`CPT 76815 — Ultrasound, pregnant uterus, limited`

### 10.2 Elements

**Indication** (Required) — multi-select, commentable:
`Vaginal Bleeding` · `Pelvic Pain` · `Pregnancy Confirmation` · `Abdominal Pain` ·
`Suspected Ectopic`

**Uterus:**

| Element | Type | Choices |
|---|---|---|
| IUP | single-select, commentable | `Definite IUP` · `No IUP visualized` · `Indeterminate` |
| Fetal Heart Activity | single-select, commentable | `Present` · `Absent` · `Not applicable` · `Indeterminate` |
| Fetal Number | tri-state | **Singleton / Multiple Gestation / Indeterminate** (stored: `Singleton` / `Multiple gestation` / `Indeterminate`) |

**Pelvis:**

| Element | Type | Choices |
|---|---|---|
| Free Fluid | single-select, commentable | `Absent` · `Small amount` · `Present` · `Large amount` · `Indeterminate` |
| Adnexal Mass | tri-state | **Not Visualized / Visualized / Indeterminate** |

**Fetal Biometry** (section starts collapsed; both elements appear **only when IUP = "Definite IUP"**):

| Element | Type | Choices |
|---|---|---|
| Trimester | single-select, commentable | `First` · `Second` · `Third` |
| Measurements Used | multi-select, commentable | `CRL (crown-rump length)` · `BPD (biparietal diameter)` · `FL (femur length)` · `AC (abdominal circumference)` · `HC (head circumference)` |

**Limitations** (multi-select):
`Body habitus` · `Patient unable to cooperate` · `Suboptimal acoustic windows` ·
`Technical difficulties` · `Early gestation (< 6 weeks)` · `Retroverted uterus` · `Bowel gas`

### 10.3 Interpretation — manual single-select
`IUP confirmed` · `No IUP identified` · `Ectopic pregnancy concern` · `Indeterminate`

### 10.4 Presets
`IUP Confirmed`, `No IUP`, `Ectopic Concern`.

---

## 11. Glossary — simulator concept → Epic build object

| Simulator term | Meaning | Epic build object |
|---|---|---|
| Findings group / section | A titled group of findings (e.g. "Cardiac") | SmartForm section / labeled block in the SmartPhrase |
| Button group (single-select) | Pick exactly one | Single-response SmartList |
| Button group (multi-select) | Pick any number | Multiple-response SmartList |
| Exclusive option | Choice that clears others in a multi-select | SmartList choice configured to clear the rest (or a separate single-select); document in build notes |
| Tri-state finding | Negative/Positive/Indeterminate (+optional N/A) | Single-response SmartList of 3–4 choices, each with its own output text |
| Comment (document icon) | Per-finding optional free text | Free-text `***` wildcard appended in parentheses |
| Helper text | Italic instructions atop the findings | Static text / SmartText note to the user |
| Preset ("Normal …") | One click fills empty findings | "Normal" SmartPhrase variant or NoteWriter macro defaults |
| Interpretation | Summary line (auto or manual) | SmartList (manual) or SmartForm logic (auto) |
| Views obtained / Side | Derived from documented findings | SmartForm logic, or a manual SmartList fallback |
| Limitations | Multi-select of limiting factors | Multiple-response SmartList; empty → "none" |
| Repeat procedure | -76/-77 modifier capture | NoteWriter button / SmartList + SmartText |
| Section suppression | Empty sections don't print | SmartForm conditional sections / collapse empty SmartList lines |

---

## 12. Acceptance criteria (Definition of Done)

For each of the six exams, the Epic build is accepted when:

1. All elements, option lists, and option *spellings/casing* match this spec and the demo.
2. Single-select, multi-select, and exclusive-option behavior matches the demo.
3. Required sections (Indication everywhere; Body Part for Soft Tissue) are enforced.
4. The generated note text matches the demo's right-hand pane for at least these scenarios:
   - a fully-normal study (use the relevant "Normal" preset), and
   - one representative positive study.
5. CPT line(s) print only for documented regions, with the correct codes and modifier block.
6. Limitations render correctly (including `Limitations: none` when empty).
7. Conditional elements (Cardiac/Lung pericardial size & tamponade, B-lines pattern; OB
   fetal-biometry) and the auto-derived content behave as in §3.7 — or per the agreed fallback.
8. Provider/header and attestation boilerplate render as in §4.
9. Consent/Standard-Precautions/Time-out block is **omitted** in v1 (match the demo).

---

## 13. Open questions for the build team

1. **CPT capture:** should the CPT lines also drop charges via Cogito, or remain reference text
   in the note (current demo behavior)?
2. **Auto-calculation vs. manual:** are auto-interpretation (FAST, DVT), auto "Views obtained"
   (FAST), and auto "Side" (DVT) feasible in your chosen build object, or should they be manual
   SmartLists in v1? (See §3.7.)
3. **Conditional reveal:** confirm the approach for show/hide elements (SmartForm conditional
   sections vs. always-shown). 
4. **Provider/date sourcing:** confirm the performing/authorizing provider and date/time pull
   from Epic context rather than free text.
5. **Build object preference:** SmartForm vs. NoteWriter macro vs. SmartPhrase-with-SmartLists —
   which do you recommend given the conditional logic, and do you want one build pattern across
   all six?
6. **Consent block:** keep disabled (v1), or enable per-exam now?

---

*Everything in this document is demonstrated live at https://procdoc.gaafary.com. When this
document and the demo disagree, the demo is authoritative — please flag the discrepancy back to
the requesting group.*
