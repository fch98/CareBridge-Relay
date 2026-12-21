# My Care Guide | Powered by ChartStride

[Open the app](https://fch98.github.io/CareBridge-Relay/) · [GitHub repository](https://github.com/fch98/CareBridge-Relay) · [Application source](./index.html)

My Care Guide helps a patient carry a clinical summary and a separate medication record between care settings. The app supports emergency transfers, specialist referrals, hospital discharge and continuing care. A reviewer can compare what the hospital sees with what the pharmacy receives.

**Educational prototype. Use synthetic records only.** No referral, prescription or appointment is sent. A screen selection does not establish that an encounter occurred.

## Launch instructions

Start at **[the repository’s published home page](https://fch98.github.io/CareBridge-Relay/)** in a browser with JavaScript enabled. The entry page is `index.html`. No manual patient ID or launcher configuration is needed.

### Test the SMART on FHIR connection

1. Change the default facility to **Regional SMART on FHIR R4 Sandbox (Live HL7 Evaluation Server)**. Select **Sign in to Patient Records**.
2. Choose a synthetic patient on the SMART Health IT sign-in screen. Complete the demo sign-in and select **Approve** when prompted. Do not enter personal credentials.
3. After the redirect, check the connected facility and **Selected Patient**. The patient should match your selection. A Mesa Valley label indicates the separate simulation.
4. Open **Clinical Summary → Care Transition Chart Details → Medical Conditions**. Look for dated entries or an empty-state message. Open **Social History & Needs** to compare. Counts depend on the patient.
5. Select **Emergency / EMT** and switch to **Return & Follow-Up**. The view should stay selected. Both stages use the same sandbox record. The app cannot infer a new discharge or medication change from this switch.

If authorization or retrieval fails, reopen the starting link and sign in again. **System health check** tests endpoint metadata only. It does not prove that patient access succeeded.

### Reproduce a medication change in Mesa Valley

1. Open the home page. Choose **Mesa Valley Rural Health Clinic** and **Sign in to Patient Records**.
2. Select **Dr. Sarah Jenkins**, click **Login**, choose **Robert Miller** and click **Approve**. This local simulation uses a prefilled password field and scripted records.
3. Choose **Emergency / Hospital Transfer → Transfer to Hospital**. Open **Pharmacy**. Find the simulated 20 mg furosemide request.
4. Select **Return & Follow-Up**. Check that the 40 mg request is active and the previous 20 mg request is stopped. These are fictional orders for a software test.
5. Follow [the sharing test](#6-kill-the-clipboard) to compare both stages in an external viewer.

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

For a routine primary care referral to cardiology, open **Referral Details** and compare **Referral to Specialist** with **Specialist Feedback**. A missing consultation report remains unconfirmed. Changing the stage does not retrieve a specialist’s response.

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

The five searches use `client.request()`. The app reads the returned entries without following every next-page link. The observation request asks for up to 50 recent records per page. A missing reading may exist outside the retrieved results.

## 3. SMART workflow and settings

| Setting | Value used by the home page |
|---|---|
| Launch | Patient standalone using the SMART Health IT R4 simulator |
| Issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/eyJrIjoiMSJ9/fhir` |
| Client ID | `chartstride_my_care_guide` |
| Redirect | Current origin and pathname. Starting at the home page returns to `https://fch98.github.io/CareBridge-Relay/` |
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
    P->>A: Generate both handoff codes
    loop Clinical summary and pharmacy handoff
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

The four views organize the display. They do not enforce role-based access. The demo pharmacy is a default and does not establish a patient preference. The public client uses no embedded client secret. The browser handles session state. The app clears session storage on its logoff path and includes an inactivity timer.

Sharing sends encrypted files to `api.vaxx.link`. The viewer URL contains key material in its fragment. Treat the QR code and complete link as sensitive. Clearing a QR from the screen does not revoke a previously shared link. Do not commit or record credentials, tokens, redirect query strings, readable QR codes or complete sharing URLs. Mask them in the recorded demo.

## 6. Kill the Clipboard

A patient can share existing information instead of retyping a history or medication list. The clinical link carries a broader International Patient Summary (IPS) document. The pharmacy link carries patient details, allergy information and selected medication requests for review.

1. In **Clinical Summary**, scroll to **Clinical Summary & Pharmacy Handoff**. Select **Generate Clinical & Pharmacy Handoff QR Codes**.
2. Open each link separately or scan each code with a phone. Check the patient name and birth date in both viewer results.
3. For Robert Miller, compare the two stages below. Generate fresh codes after changing stages. Open the newly generated links.

| Simulated stage | Clinical summary | Pharmacy handoff |
|---|---|---|
| Transfer to Hospital | Furosemide 20 mg among the listed medications | 20 mg active |
| Return & Follow-Up | Furosemide 40 mg among the listed medications | 40 mg active and 20 mg stopped |

The pharmacy bundle intentionally contains a narrower list in this scenario. Opening a viewer demonstrates that it can display the shared data. It does not establish formal IPS conformance, EHR import, receipt by a care team or authorization to dispense.

### Files and references

| File | Purpose |
|---|---|
| [index.html](./index.html) | Home page, SMART sign-in, simulation, chart views, bundle generation and sharing |
| [README.md](./README.md) | Launch guide and reviewer checks |

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
