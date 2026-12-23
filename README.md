# My Care Guide | Powered by ChartStride

[Open the app](https://fch98.github.io/My-Care-Guide/) · [GitHub repository](https://github.com/fch98/My-Care-Guide) · [Application source](./index.html)

My Care Guide helps a patient carry a clinical summary and a separate medication record between care settings. The app supports emergency transfers, specialist referrals, hospital discharge and continuing care. A reviewer can compare what the hospital sees with what the pharmacy receives.

**Educational prototype. Use synthetic records only.** No referral, prescription or appointment is sent. A screen selection does not establish that an encounter occurred.

## Pharmacy demonstration

Open the [pharmacy portal](./pharmacy.html) and select **Try Robert Miller’s demo** for an offline rehearsal. This sample comes from the simulated discharge handoff.

For a live link test, start in the patient app with Robert Miller. Select **My Care Transitions → Return & Follow-Up → Share this stage → Pharmacy → Generate Pharmacy QR Code**. Scan with a phone camera or select **Open Pharmacy Portal**. The portal can also accept a pasted pharmacy link or a synthetic pharmacy Bundle JSON file. **Open in standard viewer** provides a second way to check the document.

Confirm the 40 mg active and 20 mg stopped entries. Only eligible active requests can enter the missing-prescription exercise. Step through verification, simulated resend, receipt, review and pickup. The final message is a preview. This page has no connection to a dispensing system or prescriber. The scenario is fictional and does not establish whether a real prescription arrived.

The portal accepts the app’s single-file encrypted pharmacy links on api.vaxx.link. It uses browser Web Crypto to read the document. Use HTTPS for shared links. Anyone holding the full link may access the summary. Use only synthetic data. Clearing the page or timing out after five minutes does not revoke a link.

## Launch instructions

Start at **[the repository’s published home page](https://fch98.github.io/My-Care-Guide/)** in a browser with JavaScript enabled. The entry page is `index.html`. No manual patient ID or launcher configuration is needed.

### Test the SMART on FHIR connection

1. Change the default facility to **Regional SMART on FHIR R4 Sandbox (Live HL7 Evaluation Server)**. Select **Sign in to Patient Records**.
2. Choose a synthetic patient on the SMART Health IT sign-in screen. Complete the demo sign-in and select **Approve** when prompted. Do not enter personal credentials.
3. Check **Welcome** and the source under your name. The dashboard should match the selected patient and show the SMART Health IT R4 sandbox. Mesa Valley is a separate simulation.
4. Choose **My Health Information → Vitals & Results**. Look for dated entries or an empty-state message. Open **Social History & Needs** to compare. Counts depend on the patient.
5. Select **Back to Home → My Care Transitions → Clinical Handoff**, then **Return & Follow-Up**. The clinical view should stay selected. The sandbox uses one record for both stages. The app cannot infer a new discharge or medication change from switching stages.

If authorization or retrieval fails, reopen the starting link and sign in again. **System health check** tests endpoint metadata only. It does not prove that patient access succeeded.

### Reproduce a medication change in Mesa Valley

1. Open the home page. Choose **Mesa Valley Rural Health Clinic** and **Sign in to Patient Records**.
2. Select **Dr. Sarah Jenkins**, click **Login**, choose **Robert Miller** and click **Approve**. This local simulation uses a prefilled password field and scripted records.
3. Check **Welcome, Robert Miller**. Open **My Medications** to find the simulated 20 mg furosemide request. Use **Back to Home** to return to the dashboard.
4. Open **My Care Transitions**. Keep **Emergency / Hospital Transfer** selected. Review **Transfer to Hospital**, then select **Return & Follow-Up**. Compare the two visits in **My Care Journey**. Open **Clinical Handoff** to check that the 40 mg request is active and the previous 20 mg request is stopped. These are fictional orders for a software test.
5. Choose **Share this stage** and follow [the sharing test](#6-kill-the-clipboard). Repeat for the other stage to compare the viewer results.

### Follow the information journey

Robert can show the clinical handoff on his device or use **Share this stage** to create a link to a summary. A clinician can open the summary in a compatible viewer. Compare the simulated return measurements and three lab results with the October 21 record. The document creation time is separate from the observation dates. To inspect the underlying document before sharing, choose a recipient and expand **FHIR Interoperability Workflow → Full FHIR data**.

The prototype reads one source at a time. Connecting several systems, reconciling their records, sending information directly into another EHR and confirming receipt are future goals.

### Find your way around the patient dashboard

| Home option | What the patient can do |
|---|---|
| My Health Information | Review conditions, allergies, immunizations, vitals, results and social history. Select one of the five tabs. |
| My Medications | Review available requests and directions. Review changes and stopped requests separately. |
| Share My Information | Choose who will review the record, inspect the contents and create one QR code. |
| My Care Transitions | Start in **My Care Journey** for patient questions and next steps. Switch to **Clinical Handoff** for the checklist, alerts, dated results and detailed chart. |
| Emergency Information | Show identity, allergies, dated measurements and medication requests from the open record. |

**Back to Home** keeps the selected record and stage. **Emergency Information** is accessible from every dashboard section. It requires an open session. The technical workflow is below the patient screens.

## 1. Working app and clear purpose

While working on a healthcare consulting project during my graduate studies in health informatics, I was asked to map two journeys. One was the patient journey, and the other was the health information journey.

When I compared the two, I noticed a disconnect. The patient was moving from one healthcare facility to another, but their information wasn't necessarily moving with them. That was what led me to develop My Care Guide.

My initial focus was on rural healthcare, where patients often travel long distances to receive specialized care. As I continued working on the application, I realized that the same disconnect could happen when a primary care physician refers a patient to a cardiologist just down the street.

I also started thinking about what happens when the patient returns home. If the hospital changes a medication dosage, how does the primary care physician know about the change? How does the local pharmacy know which prescription to discontinue?

What started as a solution for rural-to-hospital transfers gradually expanded to include specialist referrals, hospital discharge, rehabilitation, and continuing care.

My Care Guide is a patient-facing SMART on FHIR application that allows patients to access and share their available health information as they move between healthcare providers and facilities.

The project extends the [SMART starter](https://github.com/samoanGuy7/Smart-App) with a scripted rural transfer, a handoff checklist, separate patient and transport summaries, context-specific planning prompts, social history grouping and a second QR code for pharmacy review.

| Care transition | What to review |
|---|---|
| Emergency / Hospital Transfer | Transport reason, allergies, dated measurements and the return plan |
| Specialist referral | The referring clinician’s question, intended specialist and available feedback |
| Hospital discharge | Destination, documented medication changes and follow-up |
| Continuing care and rehabilitation | Receiving team, support needs and next steps |

For a routine primary care referral to cardiology, open **Clinical Handoff** and compare **Referral to Specialist** with **Specialist Feedback**. A missing consultation report remains unconfirmed. Changing the stage does not retrieve a specialist’s response.

## 2. FHIR data retrieval and use

The authorized path in `loadLiveFhirData()` reads one patient. The examples below are GET requests relative to the issuer. The SMART client supplies the patient ID from the launch context.

| Resource | Example request | Where the response appears |
|---|---|---|
| Patient | `Patient/{id}` via `client.patient.read()` | Selected patient and identity in both bundles |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergy highlights, patient, transport and pharmacy views |
| Condition | `Condition?patient={id}` | Medical conditions, social history and care notes |
| MedicationRequest | `MedicationRequest?patient={id}` | Request status, available directions and medication handoff |
| Immunization | `Immunization?patient={id}` | Vaccination history |
| Observation | `Observation?patient={id}&_sort=-date&_count=50` | Recorded vitals, dates and other measurements |

The five initial searches use `client.request()`. The app reads the returned entries without following every next-page link. The observation request asks for up to 50 recent records per page. For a missing vital, the app also queries by code, for example `Observation?patient={id}&code=8867-4&_sort=-date&_count=10`. If heart rate or oxygen saturation is still missing, it tries `Observation?patient={id}&category=vital-signs&_count=50&_sort=-date`. It checks individual values and grouped components. A missing reading may exist outside the retrieved results.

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

### Data flow

```mermaid
sequenceDiagram
    actor P as Patient
    participant A as My Care Guide
    participant S as SMART sandbox
    participant H as Health Link host
    participant V as External viewer
    P->>A: Select sandbox and sign in
    A->>S: Request patient context and read access
    P->>S: Select demo patient and approve
    S-->>A: Redirect with authorization code
    A->>S: Exchange code through SMART client
    S-->>A: Return authorized patient context and token
    A->>S: Read patient and five resource types
    S-->>A: Return synthetic data
    A-->>P: Show record and gaps for review
    P->>A: Choose recipient and review the record
    loop Once per requested code
        A->>A: Build and encrypt one bundle
        A->>H: Register link and upload encrypted file
        H-->>A: Confirm upload
        A-->>P: Display viewer link and QR code
        P->>V: Open selected link
        V->>H: Request linked content
        H-->>V: Return encrypted content
        V->>V: Decrypt and display record
    end
```

Mesa Valley begins with local synthetic records and skips sandbox authorization. Sharing still uses external services.

## 4. Accurate and understandable information

- **Missing data.** An unavailable allergy list does not establish that a patient has no allergies. Missing dosage text may coexist with structured directions. An active medication request alone cannot confirm current use.
- **Dates and status.** Vitals can come from different dates. Rounding changes the display only. The one-year reminder is a demo rule. Handoff readiness counts documentation items for review and provides no medical clearance.
- **Record grouping.** The app uses selected labels and codes to group social information. Employment can be background information. Unrecognized labels may remain in Medical Conditions. The clinical export preserves source conditions, so a viewer may group resolved and social entries under “Active Problems.” Check each entry’s status.
- **Partial records and errors.** A failed retrieval hides the incomplete summary and prompts reconnection. A successful query can still return limited data. Generated demo timestamps do not verify when a clinician authored a real order.

## 5. Responsible development

The SMART connection uses synthetic records and requests read access. No FHIR write is required. Facility names illustrate care settings. The non-Mesa choices use the same sandbox issuer and do not demonstrate separate production EHR connections.

The dashboard and preview choices organize the display. They do not enforce role-based access. The demo pharmacy is a default and does not establish a patient preference. The public client uses no embedded client secret. The browser handles session state. The app clears session storage on its logoff path and includes an inactivity timer.

Sharing sends encrypted files to `api.vaxx.link`. The viewer URL contains key material in its fragment. Treat the QR code and complete link as sensitive. Clearing a QR from the screen does not revoke a previously shared link. Do not commit or record credentials, tokens, redirect query strings, readable QR codes or complete sharing URLs. Mask them in the recorded demo.

## 6. Kill the Clipboard

A patient can share existing information instead of retyping a history or medication list. The clinical link carries a broader International Patient Summary (IPS) document. The pharmacy link carries patient details, allergy information and selected medication requests for review.

1. From the dashboard choose **Share My Information**, or select **Share this stage** inside **My Care Transitions**.
2. Choose **Doctor or specialist**, **Hospital or emergency team**, or **Rehabilitation or continuing care team**. These options produce the same clinical summary. Open **Review what will be shared** to inspect the contents, then select **Generate Clinical QR Code**. Open the viewer link or scan the code and check the patient name and birth date.
3. If there are no eligible medication requests, the pharmacy code is unavailable. Use Robert for the full test. Choose **Pharmacy** to clear the displayed clinical code. Check the demo pharmacy and medication requests, then select **Generate Pharmacy QR Code**. Verify the patient and medication statuses in the viewer. Each button prepares only the selected document.
4. Return to **My Care Transitions** to change the stage. Generate fresh codes for that stage. A recipient choice does not authenticate or notify anyone.

| Simulated stage | Clinical summary | Pharmacy handoff |
|---|---|---|
| Transfer to Hospital | Furosemide 20 mg among the listed medications | 20 mg active |
| Return & Follow-Up | Furosemide 40 mg among the listed medications | 40 mg active and 20 mg stopped |

The pharmacy bundle intentionally contains a narrower list in this scenario. Opening a viewer demonstrates that it can display the shared data. It does not establish formal IPS conformance, EHR import, receipt by a care team or authorization to dispense.

### Files and references

| File | Purpose |
|---|---|
| [pharmacy.html](./pharmacy.html) | Pharmacy review and simulated missing-prescription exercise |
| [index.html](./index.html) | Home page, SMART sign-in, simulation, chart views, bundle generation and sharing |
| [README.md](./README.md) | Launch guide and reviewer checks |

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
