# My Care Guide | Powered by ChartStride

[Launch My Care Guide](https://fch98.github.io/My-Care-Guide/) · [GitHub repository](https://github.com/fch98/My-Care-Guide) · [View the app code](./index.html)

## Start here

Use synthetic data only. Open the link above in a browser with JavaScript enabled. The starting page is `index.html`. No setup, real account or patient ID is needed.

### Test the SMART Health IT R4 connection

1. Select **Connect to My Health Records**.
2. Choose a synthetic patient in the sandbox. Complete sign-in and approve access if prompted.
3. Check that the welcome screen names the patient you selected. Choose **My Health Information → My Conditions**. Look for condition names and dates or a message about unavailable data. The patient and results can vary.
4. Select **Back to Home → Share My Information → Share with my doctor or hospital**. Open **Review details**, then select **Generate Clinical QR Code**.
5. Select **Open IPS in SMART Health Link Viewer** or scan the code. Check that the International Patient Summary (IPS) displays the same patient. Compare one condition or medication with the app. This test requires internet access and the external sharing and viewing services.

### Try a repeatable example without signing in

From the starting page select **Try a Demo → My Medications**. Robert Miller’s initial Mesa Valley record lists furosemide 20 mg. Select **Back to Home → Demo controls → Discharge record**, then reopen **My Medications**. Look for 40 mg active and 20 mg stopped. These are two fictional records. Switching between them illustrates a documented change. It does not update a hospital chart or test SMART authorization.

## 1. Who this helps

Imagine arriving at a hospital far from home and being asked which medicines changed at your last visit. My Care Guide lets you bring up the available record, prepare questions and share a summary with the receiving team.

The project extends the basic SMART sign-in and record display with a patient dashboard, a question checklist in **My Care Journey**, an editable emergency Medical ID and two ways to share. A hospital can review a broader summary. A pharmacy can review a narrower medication and allergy summary. The patient can check the contents before creating a code.

## 2. How the app uses FHIR R4

The SMART client gets the selected patient ID from the authorized session. Replace `{id}` below with that ID. Each request is relative to the issuer in section 3.

| Example request | What the patient sees |
|---|---|
| `GET Patient/{id}` | Name on the dashboard and identifying details in the summary |
| `GET Condition?patient={id}` | Conditions, recorded status and dates. Identified social history appears separately in the app. |
| `GET AllergyIntolerance?patient={id}` | Recorded allergies and reactions in health, medication and emergency views |
| `GET MedicationRequest?patient={id}` | Active requests and documented changes, with directions when supplied |
| `GET Immunization?patient={id}` | Vaccines and dates in My Health Information |
| `GET Observation?patient={id}&_sort=-date&_count=50` | Dated measurements and other results in Vitals & Results |

The app uses `client.patient.read()` for identity and `client.request()` for searches. It checks individual observations and grouped components. For missing readings it can search by code, for example `GET Observation?patient={id}&code=8867-4&_sort=-date&_count=10` for heart rate. For missing heart rate or oxygen saturation it can also try `GET Observation?patient={id}&category=vital-signs&_count=50&_sort=-date`.

## 3. SMART workflow and settings

| Setting | Value used by the home page |
|---|---|
| Launch | Patient standalone using the SMART Health IT R4 simulator |
| Issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/eyJrIjoiMSJ9/fhir` |
| Client ID | `chartstride_my_care_guide` |
| Redirect | Current origin and pathname. Starting at the home page returns to `https://fch98.github.io/My-Care-Guide/` |
| Library | [FHIR JavaScript client](https://github.com/smart-on-fhir/client-js) loaded from jsDelivr without a pinned version |
| Context and identity | `launch/patient` requests patient context. `openid fhirUser` requests identity information. |
| Requested patient reads | `patient/Patient.read`, `patient/Observation.read`, `patient/AllergyIntolerance.read`, `patient/MedicationRequest.read`, `patient/Condition.read`, `patient/Immunization.read` |
| Additional requested reads | `patient/DiagnosticReport.read` and `patient/FamilyMemberHistory.read` are requested but unused in this retrieval path. Removing them would narrow the permissions. |

`FHIR.oauth2.authorize()` starts authorization with the selected issuer. The sandbox handles patient sign-in and consent. On redirect, `FHIR.oauth2.ready()` completes the authorization-code exchange and returns a client that sends the access token with authorized requests. The server controls which permissions it grants.

The app leaves Proof Key for Code Exchange (PKCE) to the client library. To verify it during a test launch, check the authorization request for `code_challenge_method=S256`. With PKCE, the library sends a challenge at sign-in and the matching verifier during the code exchange. Keep these requests out of recordings.

### Diagram 1. How the patient gets a record

Read from top to bottom. Each column is a participant. Arrows show who asks for something and who responds. The app column includes the SMART library running in the browser.

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant A as My Care Guide
    participant S as SMART sign-in
    participant F as R4 FHIR server
    P->>A: Connect to My Health Records
    A->>S: Request patient access
    P->>S: Select a test patient and approve if prompted
    S-->>A: Redirect with authorization code
    A->>S: Exchange code for access
    S-->>A: Access token and patient context
    A->>F: Read the selected patient and search their records
    F-->>A: Available resources and search results
    A-->>P: Show health information, dates and gaps
```

**Try a Demo** uses local sample records and skips this sign-in sequence.

## 4. Reading incomplete records

- **Allergies.** Unavailable allergy information means the app cannot establish the patient’s allergies. Confirm with the care team.
- **Dates.** A vital sign may be years old. Unavailable means no usable reading was found in the results checked. The app displays up to 15 additional result rows.
- **Coverage.** Searches use returned pages without following every next-page link. Counts describe the retrieved records. If sign-in fails, retry the connection. A failed search leaves a gap, even if another section loads successfully.
- **Medication status.** An active request cannot establish current use, pharmacy receipt or dispensing. The clinical summary can include stopped requests, so its count can exceed the active list.
- **Emergency information.** Review any suggested Medical ID details before use. An entry marked active may be historical. The app does not configure a phone’s lock screen.

## 5. Responsible use

Both the SMART sandbox and Mesa Valley use synthetic data. The app requests read access to FHIR records. Generating a QR code separately uploads one encrypted document to an external service. Anyone with the complete link or a readable QR code can potentially open it.

The SMART library obtains the access token at runtime. The app leaves that token out of the shared document and QR code. Keep credentials, tokens, browser storage and authorization redirects out of GitHub and recordings. Cover working QR codes and full viewer URLs in a public video. Show the opened synthetic summary instead.

Personal checklist questions and custom Medical ID fields stay out of both QR summaries. The app signs out after five minutes of inactivity. Leaving the screen or signing out does not revoke shared links or erase saved images and printouts.

## 6. Kill the Clipboard | Optional patient sharing workflow

A patient can show the receiving team a dated record instead of reconstructing medication names and doses from memory. The team can check the details with the patient. Staff may still need to enter information into their own system.

### Diagram 2. What happens when a patient shares

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant A as My Care Guide
    participant H as Link service
    participant V as Recipient viewer
    P->>A: Review contents and generate a code
    A->>A: Build and encrypt the selected FHIR Bundle
    A->>H: Create a SMART Health Link
    H-->>A: Link ID and upload credential
    A->>H: Upload the encrypted file
    H-->>A: Confirm upload
    A-->>P: Display QR code and viewer link
    alt Doctor or hospital
        P->>V: Show clinical QR to open the IPS viewer
    else Pharmacy
        P->>V: Show pharmacy QR to open the standard medication viewer
    end
    V->>H: Retrieve the shared encrypted document
    H-->>V: Return encrypted content
    V->>V: Decrypt and display the summary
```

The browser uses `jose` to encrypt the document with A256GCM. It creates a link with `POST https://api.vaxx.link/api/shl` and uses the returned management token for `POST /api/shl/{id}/file`. This credential is separate from the SMART access token. The viewer link carries the retrieval information and decryption key in its URL fragment. The QR represents that link.

### What the receiving team can do

| Open this | What happens |
|---|---|
| Clinical QR or **Open IPS in SMART Health Link Viewer** | The independent viewer displays the shared IPS. Scanning does not import a record into an EHR. |
| **Open Clinical Portal · Demo** | A separate [clinical demo](./clinical.html) illustrates identity checks, review, simulated import and a preset acknowledgment. Keep the original patient tab open in the same browser to try the reply. No hospital messaging service is connected. |
| Pharmacy QR, copied medication link or **Open medication summary in standard viewer** | The standard viewer opens the medication summary. Check the patient and medication requests. The shared file includes available allergy information. |
| **Open Pharmacy Portal · Demo** | The separate [pharmacy view](./pharmacy.html) opens the same file for manual review. It cannot authorize dispensing. |

### Demo walkthrough for Robert Miller

1. Select **Try a Demo → Demo controls → Discharge record**.
2. Choose **Share My Information → Share with my pharmacy**. Leave **Review all requests in this handoff** selected so both doses are included.
3. Select **Generate Pharmacy QR Code**. Scan the code or choose **Open medication summary in standard viewer**. Check Robert’s name and medication list.
4. Return to the original tab and select **Open Pharmacy Portal · Demo**. Point out the active 40 mg furosemide request and the stopped 20 mg request.

Both views use the same discharge record. A pharmacist can review the documented change. Automated comparison with an independent pharmacy record is future work. The separate missing-prescription exercise simulates follow-up. No prescription or message is sent.
