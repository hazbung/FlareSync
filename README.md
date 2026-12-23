# FlareSync

FlareSync is a patient-facing SMART on FHIR project for people tracking autoimmune symptoms. It brings a personal symptom journal and monthly flare chart together with a read-only health record.

## Demonstration and privacy

Use **only synthetic sandbox patients and made-up symptom entries**. This educational app is for testing. Never enter, upload or record real personal health information.

1. [Launch FlareSync](https://hazbung.github.io/FlareSync/launch.html) in a browser. Search by a first or last name and select a match. **Browse all patients** opens the full SMART R4 patient browser in a separate window. Select one person and press **OK**. **Use original list** opens the usual short sandbox list. Approve access in SMART.
2. Check the name, birth date and **Patient ID**. The sandbox can have several IDs for the same name and birthday. Return to the same ID to see the same saved journal.
3. Under **Symptom log**, try an example such as fatigue rated 4 out of 10. Select the flare checkbox only when you want to count that entry as a flare. **Overview** counts each marked date once.
4. Review **Medications** and **Health record**. Availability depends on the selected record and permissions. Some patients have no matching results.
5. **Share** is optional. Only use it with synthetic records. The encrypted summary goes to a public demo server. It may include fields beyond what is visible on screen. Anyone with the link or QR code can access the summary, even after sign-out. Keep both out of public recordings. The symptom journal is excluded.

**Browser storage.** Saving is optional. Leave it off on a shared or work computer. By default entries disappear on refresh or sign-out. If enabled, entries including the medication name, response and care selections stay in this browser profile under the server and patient ID. Both built-in sign-in paths use the same journal for a given ID. Anyone with access to that profile may read them. Uncheck **Save entries in this browser** to delete the saved copy. The app never writes journal entries to the FHIR server.

**Names and IDs.** FlareSync uses the official FHIR name when available, keeping supplied titles and numeric endings. The public sample directory can contain duplicate names and birth dates. The app checks that the Patient resource ID matches the authorized ID and uses that ID for clinical queries. No patient is preselected.

## Between visits

- Under **Symptom log**, choose today or a past date. Marking a flare reveals **Possible trigger**, including **Unknown**. Optionally log care received and a medication taken for this symptom. Select a medication or enter its name if missing. Rate the change you noticed afterward. These are patient observations and do not establish cause or treatment efficacy.
- In **Overview → Between visits**, set either or both dates to filter the totals, monthly chart and entries. Dates are inclusive. **All dates** restores the full view. Adding an entry resets the range. **Print visit summary** uses the browser print dialog and includes the displayed patient identity and selected journal entries. Keep the printout private.
- **Medications** shows prescription orders and reported use as separate records. Active records appear first. Use the status menu for completed, stopped and other records. Ordered, planned course dates and reported use periods have separate labels. A prescription alone cannot establish actual use. Expand medication details where available. The adjacent response list shows all dates from the personal log.
- **Health record** shows dated results, visits, conditions, allergies and immunizations. Select a result with multiple measurements to review history. **See more** adds five rows at a time. Hospital and emergency visits use encounter class codes. Urgent care requires an explicit type label. Journal entries stay separate from chart visits.
- A condition's onset and recorded dates may differ from the date it was diagnosed. The app labels a diagnosis date only when an explicit diagnosis-date extension is supplied. Missing dates are left out.
- The encrypted clinical summary still includes the original patient, conditions, allergy records, medication orders of all statuses, immunizations and latest observations per selected code. Visit records, MedicationStatement resources and personal journal entries are excluded. Filtering the display does not change what is shared.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Displays the journal, chart and clinical record. Can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the overview. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and displays a QR code if the external service is available.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://hazbung.github.io/FlareSync/` |
| Health check | `https://hazbung.github.io/FlareSync/health.html` |
| Patient sign-in | `https://hazbung.github.io/FlareSync/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The optional search queries the public sandbox Patient directory before launch. The full browser uses the [SMART patient picker](https://patient-browser.smarthealthit.org/index.html?config=r4) following the [course example](https://github.com/samoanGuy7/Smart-App/blob/main/launch/launch.html). The selected ID goes into the simulated issuer for a patient standalone launch. The server handles consent. The public client requests `launch/patient openid fhirUser`, `patient/Patient.read` and patient read access for AllergyIntolerance, Condition, MedicationRequest, Immunization and Observation. It also requests `patient/Encounter.read` for visits and `patient/MedicationStatement.read` for reported medication use. The app asks for linked Medication names using FHIR `_include` and can retry without it. The server decides which scopes to grant. The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
