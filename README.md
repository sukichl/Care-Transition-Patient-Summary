# Care Transition Patient Summary

A patient-facing SMART on FHIR app. It shows a patient the essential clinical information a community care team needs after a hospital stay, and lets the patient choose which sections to include in a summary and share it with their provider by QR code or link.

| | |
| --- | --- |
| **App (start here)** | https://sukichl.github.io/Care-Transition-Patient-Summary/launch.html |
| **Repository** | https://github.com/sukichl/Care-Transition-Patient-Summary |

All data is **synthetic** (SMART Health IT sandbox).

---

## Launch instructions

| Setting | Value |
| --- | --- |
| First URL to open | https://sukichl.github.io/Care-Transition-Patient-Summary/launch.html |
| Sandbox | SMART Health IT R4 sandbox (launch.smarthealthit.org) |
| Launch mode | Patient standalone launch |

**Steps:**

1. Open the first URL above. `launch.html` sends you to the sandbox automatically.
2. On the sandbox screens, choose a patient, then log in and provide the required permissions.
3. You return to the app (`index.html`). **Success looks like:** the heading "My health summary", a Patient card (name, gender, birth date, age), sections for hospital stays, care plan, medications, allergies, problems, immunizations, results and procedures, and a "Share with your care team" card at the bottom.
4. **Try this:** use the switch on each section to choose whether it is included in the shared summary ("Included in shared summary" or "Not included"). The patient section is always included. Then, in the Share card, click **Create QR code and link**, then scan the QR code with a phone (or click **Copy link** and open it in a browser).

If a section shows "Error:", sign out and sign in again from `launch.html`.

---

## Requirement 1: Working app and clear purpose

- **Who:** a patient moving from hospital (acute care) to community care. The shared summary is read by the receiving clinician.
- **Problem:** clinical information and discharge instructions may not reach the next provider in time before the patient's first post-discharge visit, leading to manual follow-up and a fragmented patient experience.
- **What the user can do:** see their essential clinical information on one page, filter problems by category, choose which sections to share, and create a QR code or link.

**Changes from the starter app:**

The starter app read five resource types without filtering and shared everything in the summary. This app adds Encounter, CarePlan and Procedure data, trims and de-duplicates each section for a handover, shows results as a Test / Result / Unit table, and adds category pills and a filter for problems. The patient now chooses which sections to share with a switch on each one, and every section has its own loading, empty and error message.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4. All requests are read-only `GET`s.

**Correct patient:** every search uses `patient=` set from `client.patient.id`, which the SMART library fills in from the launch context after sign-in. The id is never hardcoded.

| Resource | Example request | What the app does with it |
| --- | --- | --- |
| Patient | `Patient/{id}` (via `client.patient.read()`) | Name, gender, birth date, age |
| Encounter | `Encounter?patient={id}&class=IMP,ACUTE,NONAC,EMER&_sort=-date` | Admission and discharge details (3 most recent) |
| CarePlan | `CarePlan?patient={id}&status=active` | Care plan, goals named in it, activities |
| MedicationRequest | `MedicationRequest?patient={id}&status=active` | Current medications and directions |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&clinical-status=active` | Allergies, reactions, criticality |
| Condition | `Condition?patient={id}&clinical-status=active` | Active problems with category pills |
| Immunization | `Immunization?patient={id}&_sort=-date` | One line per vaccine |
| Observation | `Observation?patient={id}&code=http://loinc.org\|8302-2&_sort=-date&_count=5` (one search per test) | Results table: newest by date, value from `valueQuantity` |
| Procedure | `Procedure?patient={id}&status=completed&_sort=-date` | Procedures, one line each |

All resources point back to the Patient. The app does not follow other references (for example prescribers). The code is in `loadResults()`, `loadSection()` and the `refine…()` / `describe…()` functions in `index.html`, each commented in plain language.

---

## Requirement 3: SMART workflow and settings

SDK: [`fhirclient`](https://github.com/smart-on-fhir/client-js) 3.0.1.

| Setting | Value |
| --- | --- |
| Launch type | Standalone patient launch, started from `launch.html` |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir`<br>The SMART Health IT R4 sandbox. The `/sim/…` part tells the sandbox to simulate a patient standalone login. The library reads `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints. |
| Client ID | `my_web_app`<br>Tells the server which app is asking to sign in. It is a public name, not a client secret (a private password for the app) and not an access token (issued only after sign-in), so it is safe to keep in the code. |
| Scopes | `launch/patient`: ask the server for the patient chosen at sign-in.<br>`openid fhirUser`: identify who signed in.<br>`patient/Patient.read`: read the patient's name, birth date and sex.<br>`patient/AllergyIntolerance.read`: read allergies.<br>`patient/<Resource>.read` (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, Procedure, Encounter, CarePlan): read that resource type for this patient, for the matching section of the summary.<br>Requests outside the granted scope: the server rejects the request and the app shows an "Error:" message in that section only. Other sections still load. |
| Redirect URI | `index.html` (full address: `https://sukichl.github.io/Care-Transition-Patient-Summary/index.html`)<br>The page the sandbox sends the browser back to after sign-in, carrying a one-time authorization code. It must match the address the app registered, so the code can only be returned to this app. |
| `authorize()` | `FHIR.oauth2.authorize()` in `launch.html`<br>Starts sign-in. It finds the server's authorization and token addresses, then redirects the browser to the sandbox sign-in page. |
| `ready()` | `FHIR.oauth2.ready()` in `index.html`<br>Finishes sign-in. It exchanges the code for an access token and returns the `client` that adds the token to every FHIR request, including `client.patient.read()`. |

Note: all scopes are read-only, with no write access.

**Flow:** `authorize()` → sandbox sign-in and approval → redirect to `index.html?code=…` → `ready()` swaps the code for an access token (the library adds a PKCE challenge when the server declares support for it) → the searches above run with the token and the patient id.

---

## Requirement 4: Accurate and understandable information

- The app uses plain labels, and every number is shown with its unit and date. Blood pressure shows both the systolic and the diastolic value.
- When a name, gender or date is missing, the app shows "Not recorded". When a test result has no number, the app leaves that test out instead of showing a blank.
- Each section has its own empty message, for example "No active allergies recorded". This means the server returned no matching records, and it does not establish that the patient has none.
- When the patient switches off the allergy, medication or problems section, the shared summary marks it as "withheld by the patient" and never as "none". 
- When a request fails, the app shows "Error:" in that section only. While a switched-on section has failed to load, the share button is blocked and gives the reason.

---

## Requirement 5: Responsible development

- **Synthetic data:** all patients come from the SMART Health IT sandbox. No real patient data is used anywhere.
- **Secrets:** the repository contains none. The client ID is public and there is no client secret, password or API key. The access token is held by `fhirclient` in the browser's session storage, never in the code, repository, shared summary or recording, and sign-out clears it.
- **Read-only:** only `.read` scopes and `GET` requests to the FHIR server.
- **Limitations:**
  - The sandbox has no discharge instructions, appointments or follow-up tasks, so the app does not show them.
  - Patient sign-in only; no caregiver access.
  - "Active" filtering is requested from the server, not re-checked.
  - The sharing service is a public demo: anyone with the link or QR code can read the summary.

---

## Requirement 6: Kill the Clipboard

**Applies:** the app is for patients and shares an International Patient Summary by SMART Health Link and QR code.

- **What it shares:** the patient's details plus only the sections the patient switched on (default: hospital stays, care plan, medications, allergies, problems).
- **How it works:** the app builds an [IPS](https://hl7.org/fhir/uv/ips/) document from the data on screen, encrypts it in the browser, uploads the encrypted file to a public demo server, and builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) shown as a QR code and a link. Changing a switch removes any QR code already made.
- **What the recipient sees:** scanning the code or opening the link shows the chosen sections in the SMART Health Links viewer.
- **Reduces repeated data entry:** the patient does not have to fill in the same medications, allergies and problems on a clipboard form at each new service. The summary is built from the record the hospital already holds and is shared in the standard International Patient Summary format, so the next team can read it in one scan instead of asking for it again. The patient decides which sections go into it.
- **Works now:** choosing sections, creating the code and link, viewing it. **Planned:** a hosted sharing service with expiry and a passcode, and import into the receiving clinician's system.

**Files**

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in with `FHIR.oauth2.authorize()` and requests the scopes. This is the first page to open. |
| `index.html` | The page after sign-in. It calls `FHIR.oauth2.ready()`, reads the FHIR data, shows the summary and creates the QR code and link. All styles and scripts are inside this file. |
| `health.html` | Health-check page that confirms the static hosting works. |
| `launch/launch.html` | Starter patient-choice page from the original repository. This app does not link to it. |
| `prompts/observations-and-ui.md` | Starter prompt from the original repository. It is not part of the running app. |
| `.nojekyll` | Empty file that tells GitHub Pages to serve the files as they are. |

**References**

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [International Patient Summary (IPS)](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://docs.smarthealthit.org/smart-health-links/)
