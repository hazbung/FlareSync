# FlareSync

FlareSync is a patient-facing SMART on FHIR project for people tracking autoimmune symptoms. It brings a personal symptom journal and monthly flare chart together with a read-only health record.

## Demonstration and privacy

Use **only synthetic sandbox patients and made-up symptom entries**. This educational app is for testing. Never enter, upload or record real personal health information.

1. [Launch FlareSync](https://hazbung.github.io/FlareSync/launch.html) in a browser. Choose a patient in the SMART Health IT R4 sandbox and approve access.
2. Check the name, birth date and **Patient ID**. The sandbox can have several IDs for the same name and birthday. Return to the same ID to see the same saved journal.
3. Under **Symptom log**, try an example such as fatigue rated 4 out of 10. Select the flare checkbox only when you want to count that entry as a flare. **Overview** counts each marked date once.
4. Open **Health record** to review clinical data. Some patients have no matching results.
5. **Share** is optional. Only use it with synthetic records. The encrypted summary goes to a public demo server. It may include fields beyond what is visible on screen. Anyone with the link or QR code can access the summary, even after sign-out. Keep both out of public recordings. The symptom journal is excluded.

**Browser storage.** Saving is optional. Leave it off on a shared or work computer. By default entries disappear on refresh or sign-out. If enabled, entries stay in this browser profile under the server URL and patient ID. Anyone with access to that profile may read them. Uncheck **Save entries in this browser** to delete the saved copy. The app never writes journal entries to the FHIR server.

**Names.** The sandbox controls the login list. FlareSync uses the supplied title when building a name from FHIR fields. For SMART sample records with numeric endings on all given and family names, FlareSync shows a shortened first and last name. Choose **Full name in record** to see the exact source name. Searches and saved entries use the authorized patient ID. Sharing preserves the original Patient resource.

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

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
