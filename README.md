# FlareSync

FlareSync is a patient-facing SMART on FHIR app for people living with autoimmune conditions. In a 20- to 30-minute follow-up visit, it can be hard to fit weeks of symptoms into an answer to **“How are you feeling today?”** FlareSync gives patients and clinicians a fuller picture of **what happened between visits** so they can assess how well medications and other treatments are working.

**[Launch FlareSync](https://hazbung.github.io/FlareSync/launch.html)** · [GitHub repository](https://github.com/hazbung/FlareSync) · [Hosting check](https://hazbung.github.io/FlareSync/health.html)

> **Educational demo.** Use only synthetic SMART sandbox patients and fictional symptom entries. Never enter, upload or record real patient information.

## Launch instructions

| Item | Setting |
| --- | --- |
| First URL to open | https://hazbung.github.io/FlareSync/launch.html |
| Sandbox | [SMART Health IT R4](https://launch.smarthealthit.org/) |
| Launch mode | Patient standalone, sandbox launch type `3` |
| Settings to enter | None. The launch page provides the sandbox configuration. |

1. Open the launch URL and select **Open patient list**. On **Patient Login**, choose a synthetic patient in the dropdown and select **Login** if prompted. Alternatively, expand **Search by name**, enter a first or last name, select **Search** and choose a matching row. This skips the short dropdown.
2. Review the permissions on **Authorize App Launch** and select **Approve**.
3. The browser returns to **My health record** in the same tab. Check the patient name, birth date and **Patient ID**. You should see **Overview**, **Symptom log**, **Medications**, **Health record**, **Share** and a **Sign out** link.
4. **Quick check.** Open **Symptom log**, choose **Joint pain**, set severity to **6/10**, check **I consider this a flare** and select **Add entry**. The app returns to **Overview**. Look for **Joint pain** with a **Flare** label and **6/10** under **Symptom history**. No upload is needed.

If sign-in fails, close the tab and start again from the launch URL. The hosting check confirms that GitHub Pages is serving the site. It does not test sign-in or sharing.

### Try a sample visit

For a longer test, start with an empty journal. If you already did the quick check, sign out and back in with browser saving off, or use a different synthetic patient with an empty journal. In **Symptom log**, enter each row separately and select **Add entry**. Choose **Other** for the third entry and type the description.

| Date | Symptom | Severity | Mark as a flare? |
| --- | --- | --- | --- |
| Yesterday | Joint pain | 6/10 | Yes |
| Yesterday | Fatigue | 4/10 | Yes |
| Today | Tingling in my fingers | 3/10 | No |

In **Overview**, expect **1 flare day**, **5.0/10 average flare severity** and **3 symptom entries**. Both entries marked as flares occurred on the same date. The average uses only entries marked as flares. In **Between visits**, set both dates to today to see just the third entry. Choose **All dates** to restore the full example.

## Requirement 1. Working app and clear purpose

A patient might honestly say, “I feel pretty good today,” even though joint pain made it hard to open a jar yesterday and fatigue disrupted several days last month. A visit focused on today’s symptoms can miss how often those difficult days happen and how much they affect daily life.

Patients can record symptoms as they happen and bring a dated summary to their appointment. Together, the patient and clinician can review flare days and severity alongside medication history and care received. If the patient started a new medication or began physical therapy, they can ask **“Since that change, have flares become less frequent or less severe? What’s easier to do now?”** The log gives them specific examples to discuss. It cannot establish what caused a change.

- **Symptom log** records a symptom, date and severity from 0 to 10. **Other** accepts up to 180 characters. Marking a flare reveals an optional possible trigger, including **Unknown**. Patients can also record care received and a medication taken.
- **Overview** shows flare days by month, average flare severity and symptom history. **Between visits** filters the journal by an inclusive date range and offers a compact printout. Adding an entry resets the range.
- **Medications** lists prescription orders and reported use, with active records first. Choose **All statuses** to include past records. Expand **Details** for recorded directions, reason and ordering clinician when available.
- **Health record** shows result history, conditions, vaccinations and visits. Expand a result to compare earlier measurements or a visit to review available care team, facility and discharge information. Allergies appear in the patient banner.
- **Share** lets patients choose which available sections to include in a SMART Health Link.

**Changes from the starter app.** FlareSync keeps the patient standalone launch, demographics, observations and health link workflow. It adds patient search, a symptom journal, monthly charts, a visit date range, medication and clinical histories, section-by-section sharing and a printable visit summary.

## Requirement 2. FHIR data retrieval and use

The optional name search uses the public synthetic directory at `https://launch.smarthealthit.org/v/r4/fhir` before authorization. After sign-in, the app reads the authorized patient's record from the SMART issuer. In the GET requests below, `{id}` means `client.patient.id`.

| FHIR R4 resource | GET request | Use in FlareSync |
| --- | --- | --- |
| Patient | `Patient?name={name}&_elements=id,name,birthDate&_count=25` | First page of directory matches. Enter more letters to narrow the search. |
| Patient | `Patient/{id}` | Verify identity and display name, ID, gender, birth date and calculated age. |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergy banner and available status information. |
| Condition | `Condition?patient={id}` | Clinical status, onset, recorded dates and explicitly linked medication reasons. |
| MedicationRequest | `MedicationRequest?patient={id}` | Prescription orders, directions, requester and available course dates. |
| MedicationStatement | `MedicationStatement?patient={id}` | Reported use, available directions and effective dates. |
| Observation | `Observation?patient={id}&code={tokens}` | Dated height, blood pressure, HDL and LDL measurements. |
| Encounter | `Encounter?patient={id}` | Visit dates, types, status, reasons and available visit details. |
| Immunization | `Immunization?patient={id}` | Recorded vaccination history. |
| ImmunizationRecommendation | `ImmunizationRecommendation?patient={id}` | Upcoming vaccine recommendations with an explicit due date. |

**How records relate.** In [index.html](index.html), `openRecord()` checks that the returned Patient ID matches the authorized ID. `belongsTo()` checks each clinical record's `subject` or `patient` reference. `readRecords()` and `loadResults()` use the SMART client's `pageLimit: 0` to follow all available result pages. **See more** displays five additional rows at a time.

Medication searches request linked medications via `_include` and prescription orders also request the requester. Encounter searches request participants and the service provider. The app uses returned Medication, Practitioner and Organization resources to display names. It retries with fewer or no includes if needed.

**Observation codes.** The query combines comma-separated LOINC tokens such as `http://loinc.org|8302-2`. It requests height (`8302-2`), a blood pressure panel (`85354-9`), systolic and diastolic pressure (`8480-6`, `8462-4`), HDL (`2085-9`) and calculated LDL (`13457-7`). The journal comes from patient input and is kept separate from the clinical record.

## Requirement 3. SMART workflow and settings

| Component | Implementation |
| --- | --- |
| Library | `fhirclient.js` 3.0.1 from jsDelivr. |
| Launch context | [launch.html](launch.html) builds `launchOptions` with type `3`. The patient ID starts blank for the dropdown or comes from the selected search result. SMART determines the authorized patient. |
| Issuer and discovery | The default `iss` is `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. An explicit `iss` query parameter overrides it. The library discovers endpoints through SMART configuration. Use the default URL for this demo. |
| Client ID | `my_web_app` is a public identifier. The browser app has no client secret. |
| Redirect URI | `index.html` resolves to https://hazbung.github.io/FlareSync/index.html on this deployment. |
| Authorization | `FHIR.oauth2.authorize()` starts the authorization code flow. The library manages state and uses PKCE when the server advertises S256 support. |
| Return to the app | `FHIR.oauth2.ready()` uses the saved state to resume sign-in and exchanges the authorization code at the token endpoint, including the PKCE verifier when used. The returned client sends the temporary access token in the `Authorization` header as a bearer token on FHIR requests. |

**Requested scopes.** `launch/patient` requests patient context. `openid` and `fhirUser` request identity information. Each `patient/Resource.read` scope requests read access to that resource for the authorized patient. For example, `patient/Encounter.read` lets the app retrieve that patient's visit history. No FHIR write permissions are requested.

```text
launch/patient openid fhirUser
patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read
patient/MedicationRequest.read patient/MedicationStatement.read
patient/Immunization.read patient/ImmunizationRecommendation.read
patient/Observation.read patient/Encounter.read
```

The server decides what access to grant. If a clinical request fails, the affected section can be unavailable while other sections still load.

### Workflow diagram

```mermaid
sequenceDiagram
    actor Patient
    participant App as FlareSync in browser
    participant SMART as SMART authorization server
    participant FHIR as R4 sandbox
    participant Host as Health Link demo service
    Patient->>App: Open launch.html and choose a sign-in path
    App->>SMART: Discover endpoints and request patient access
    Patient->>SMART: Approve requested access
    SMART-->>App: Redirect to index.html with code and state
    App->>SMART: Exchange authorization code
    SMART-->>App: Access token and patient context
    App->>FHIR: Read patient and related records
    FHIR-->>App: Patient and clinical resources
    Patient->>App: Log symptoms and review the visit period
    opt Patient selects sections and confirms upload
        App->>App: Build and encrypt the selected FHIR document
        App->>Host: Create a link and upload the encrypted file
        Host-->>App: Confirm upload
        App-->>Patient: Display viewer link and QR code
    end
```

## Requirement 4. Accurate and understandable information

- **Identity and missing data.** The app preserves supplied names, including titles and numeric endings. Patients with the same name and birthday can have different IDs. **None Recorded** means the app found no reportable allergy entries. It does not rule out an allergy. A failed request appears as unavailable.
- **Partial records.** If the prescription request fails, **Prescription orders unavailable** appears and reported use can still be shown. **No matching results found** means the search returned no usable measurements for the requested codes. A failed results request instead says **We couldn’t load your results. Please try again later.**
- **Flare tracking.** Each marked date counts once, even with several symptoms. Monthly bars scale to the largest monthly count in the selected period. Unlogged days are unknown. A possible trigger or medication entry does not establish a cause or treatment effect.
- **Conditions and medications.** Onset and recorded dates can differ from diagnosis dates. The app labels a diagnosis date only when explicitly supplied. An order date does not establish when someone started taking a medication. Reported use and prescription orders remain separate.
- **Visits and vaccinations.** Hospital and emergency visits use encounter class codes. Urgent care requires an explicit type label. **Upcoming** requires a recommendation marked due with a LOINC `30980-7` date of today or later. A recommendation does not mean an appointment is booked.

## Requirement 5. Responsible development

- **Synthetic data only.** The app is an educational prototype. It reads the sandbox record without creating, changing or deleting clinical resources. The separate sharing service receives an encrypted document only after confirmation.
- **Browser storage.** By default the journal clears on refresh or sign-out. **Save entries in this browser** stores entries in local storage for the sandbox server and patient ID. Use the same browser profile and ID to return to them. Anyone with access to that profile may read them. Leave saving off on shared devices. Uncheck it to remove the saved copy.
- **Credentials and recordings.** The sandbox handles sign-in. FlareSync stores no passwords in its code. The SMART library keeps authorization state and tokens in browser session storage, separate from the optional journal. **Sign out** clears that tab's session storage. It does not erase an opted-in journal or revoke earlier links. Keep passwords, tokens and authorization codes out of GitHub. For a public demo, hide the address bar during sign-in, close developer tools and blur the generated link and QR code.
- **Limits.** Patient records vary in completeness. Sharing depends on a public demonstration service and a compatible viewer. FlareSync does not set a link expiration or passcode, and it provides no revocation control. Do not use it for real clinical care.

## Requirement 6. Kill the Clipboard

This optional feature lets a patient bring a scannable summary to a visit instead of copying medications, allergies and recent symptoms onto another intake form. The recipient can open the summary in a viewer. This demonstration does not automatically import data into a clinician's EHR.

1. In **Overview → Between visits**, choose the journal dates to share.
2. Open **Share**. All available sections start checked. Clear **Select all available sections** to choose individually. Empty or unavailable sections are disabled. Every document includes the patient's name and birth date when recorded.
3. For a focused demonstration, select **Between visits** and **Medications** if available. Review the selections, confirm the encrypted upload and choose **Create health link**.
4. Scan the QR code on a second device or open the copied link. Check that the viewer opens the intended patient's summary and displays the selected information. Viewers may render the patient-written section differently.
5. To print a visit handout instead, choose **Overview → Between visits → Print visit summary**. Printing includes identity, allergies and journal entries for the selected dates, including logged medications. It does not upload a file or use the Share checkboxes.

**What the link contains.** The journal section includes patient-reported symptoms, scores, flares, possible triggers and care for the selected period. The journal's medication field is included only when **Medications** is selected. Custom symptom text is shared as written. Clinical sections use all available statuses regardless of on-screen filters. Recent results include the latest observation per requested code. Vaccinations exclude forecasts. Visits include dates, types and statuses.

**How it works.** In [index.html](index.html), `ipsBundle()` builds a FHIR document Bundle with a Composition, Patient and selected sections using International Patient Summary conventions. `journalSection()` adds a patient-reported narrative. The app builds the document locally without calling `Patient/$summary`. It does not validate full IPS profile conformance.

`createHealthLink()` generates a fresh key in the browser and encrypts the document as a JWE using AES-256-GCM. It creates a link at `https://api.vaxx.link/api/shl` and uploads the encrypted file. `drawQr()` encodes the [viewer](https://viewer.tcpdev.org/) URL with the SMART Health Link in its fragment. The fragment carries the key. **Anyone with the URL or QR code can read the shared summary.** Changing the selection does not revoke an earlier link.

## Project files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Patient selection, optional directory search and SMART authorization. |
| [index.html](index.html) | OAuth callback, record retrieval, journal, charts, printing and sharing. |
| [theme.css](theme.css) | Shared plum and blush screen theme. |
| [health.html](health.html) | Static hosting check. |
| [.nojekyll](.nojekyll) | Serves static files without Jekyll processing. |
| [README.md](README.md) | Launch instructions, walkthrough and implementation notes. |

## Publishing a copy

Fork this repository and keep the files at the repository root, including `.nojekyll` and `theme.css`. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Once deployment succeeds, open `https://<owner>.github.io/<repo>/launch.html` and repeat the sample visit.

## References

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) · [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
