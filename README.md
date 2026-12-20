# Clinical Appointment Preparation Dashboard

A clinician-facing SMART on FHIR application that helps organize patient information for appointment preparation. The app retrieves clinical information from a SMART Health IT R4 sandbox and displays patient demographics, recent test results, conditions, allergies, medications, and immunizations in one dashboard. It also includes an additional feature to generate a shareable patient summary using SMART Health Links and a QR code.

## Live Application

[Launch the app](https://readingria.github.io/Smart-App/launch.html)

[GitHub Repository](https://github.com/readingria/Smart-App)

## Main Features

- Patient demographics, including name, date of birth, gender, and age.
- Recent clinical results, including height, blood pressure, HDL, and LDL.
- Clinical summary sections for conditions, allergies, medications, and immunizations.
- Appropriate handling of missing or unavailable information.
- Generation of an encrypted patient summary and SMART Health Link.
- QR code for accessing the shared summary through a compatible viewer.

## FHIR Resources

| Resource | Purpose |
| --- | --- |
| Patient | Patient demographics and identity |
| Observation | Height, blood pressure, HDL, and LDL results |
| Condition | Recorded patient conditions |
| AllergyIntolerance | Recorded allergies and intolerances |
| MedicationRequest | Medication information |
| Immunization | Immunization history |
| Bundle | Groups the patient summary resources |
| Composition | Organizes the summary into clinical sections |

### Observation Codes

The app uses LOINC codes to retrieve specific observations:

- Height: `8302-2`
- Blood pressure panel: `85354-9`
- HDL cholesterol: `2085-9`
- LDL cholesterol: `13457-7`
- Systolic blood pressure: 8480-6
- Diastolic blood pressure: 8462-4

## SMART on FHIR Authorization

The application uses the SMART Health IT R4 sandbox and the `fhirclient` JavaScript library.

- **Launch type:** Standalone patient launch
- **FHIR version:** R4
- **Client ID:** `my_web_app`
- **Redirect URI:** `index.html`
- **Authorization:** `FHIR.oauth2.authorize()`
- **FHIR client initialization:** `FHIR.oauth2.ready()`

The application requests read permissions for:

- `patient/Patient.read`
- `patient/Condition.read`
- `patient/AllergyIntolerance.read`
- `patient/MedicationRequest.read`
- `patient/Immunization.read`
- `patient/Observation.read`

The `launch.html` file starts the SMART authorization process. After authorization, the sandbox redirects the user to `index.html`, where the app initializes the FHIR client and retrieves the selected patient's information.

## How to Launch the Application

1. Open the [application launch page](https://readingria.github.io/Smart-App/launch.html).
2. Select the SMART Health IT R4 sandbox.
3. Choose a synthetic patient from the sandbox.
4. Authorize the requested permissions.
5. The application loads the patient's information and displays the clinical dashboard.
6. Use the Create Health Link feature to generate a shareable patient summary and QR code.
### Expected Result

After authorization and patient selection, the application redirects to the dashboard and displays the selected patient's demographics and available clinical information.

To test the application, select a synthetic patient with available clinical records and confirm that the dashboard displays the patient's information and clinical summary. The Create Health Link button can also be used to generate a demonstration sharing link and QR code.
## Patient Summary Sharing

The application assembles selected patient information into a FHIR document Bundle with a Composition and clinical sections.

The sharing workflow uses:

1. FHIR resources retrieved from the sandbox.
2. An IPS-style summary structure.
3. Encryption using JSON Web Encryption (JWE) and AES-256-GCM.
4. The public SMART Health Link demonstration API to host the encrypted summary.
5. A SMART Health Link and QR code to access the summary through a compatible viewer.

## Technologies and Standards

- HL7 FHIR R4
- SMART on FHIR
- OAuth 2.0 authorization
- JavaScript, HTML, and CSS
- LOINC
- International Patient Summary (IPS) structure
- SMART Health Links
- JSON Web Encryption (JWE)
- QRCode.js
- GitHub Pages

## Requirement 1: Working App and Clear Purpose

The Clinical Appointment Preparation Dashboard is designed primarily for clinicians who need to review patient information before an appointment.

The application addresses the challenge of finding relevant patient information across multiple clinical records. It brings patient demographics, recent test results, conditions, allergies, medications, and immunizations into one organized dashboard.

Compared with the starter application, I expanded the functionality to retrieve and display multiple FHIR resource types, added specific clinical observation searches using LOINC codes, improved the presentation of patient information, and added a patient summary sharing feature with SMART Health Links and QR codes.

## Requirement 2: FHIR Data Retrieval and Use

The application connects to the SMART Health IT R4 sandbox and retrieves information for the authorized patient.

The application uses the following FHIR resources:

| Resource | Example request | How the response is used |
|---|---|---|
| Patient | `client.patient.read()` | Retrieves patient demographics. |
| Condition | `Condition?patient={patientId}&_count=100` | Displays recorded conditions. |
| AllergyIntolerance | `AllergyIntolerance?patient={patientId}&_count=100` | Displays recorded allergies and intolerances. |
| MedicationRequest | `MedicationRequest?patient={patientId}&_count=100` | Displays medication information. |
| Immunization | `Immunization?patient={patientId}&_count=100` | Displays immunization history. |
| Observation | `Observation?patient={patientId}&code={LOINC}&_count=100` | Retrieves specific clinical results. |

The application uses the authorized patient ID when searching for clinical resources to ensure that the information belongs to the selected patient.

For Observation searches, the application uses LOINC codes to identify specific results, including height (8302-2), blood pressure (85354-9), systolic blood pressure (8480-6), diastolic blood pressure (8462-4), HDL cholesterol (2085-9), and LDL cholesterol (13457-7).

The application processes the returned FHIR resources and displays the relevant information in the patient dashboard.

## Requirement 3: SMART on FHIR Workflow and Settings

### Launch Configuration

- **Launch type:** Standalone patient launch.
- **FHIR version:** R4.
- **FHIR server issuer (`iss`):** The SMART Health IT R4 sandbox. The issuer URL is constructed in `launch.html` using the sandbox launch options. The `sandboxIss` variable constructs the FHIR server issuer URL using the SMART Health IT R4 sandbox address and the standalone launch options. This tells the SMART client which FHIR server to connect to and where to discover its authorization settings.
- **Client ID:** `my_web_app`.
- **Redirect URI:** `index.html`.
- **SMART library:** `fhirclient` JavaScript library, version 3.0.1.

### Requested Scopes and Permissions

The application requests the following scopes:

| Scope | Purpose |
|---|---|
| `launch/patient` | Requests patient launch context. |
| `openid` | Requests OpenID Connect authentication. |
| `fhirUser` | Requests the authenticated user's FHIR identity. |
| `patient/Patient.read` | Allows reading the selected patient's demographics. |
| `patient/Condition.read` | Allows reading the patient's conditions. |
| `patient/AllergyIntolerance.read` | Allows reading allergy information. |
| `patient/MedicationRequest.read` | Allows reading medication requests. |
| `patient/Immunization.read` | Allows reading immunization records. |
| `patient/Observation.read` | Allows reading clinical observations and test results. |

These are requested permissions. The actual permissions available to the application depend on what the authorization server grants.

### Authorization Process

The application uses `FHIR.oauth2.authorize()` in `launch.html` to initiate SMART authorization.

The standalone launch starts with the FHIR server issuer URL (`iss`). The SMART client library discovers the server's authorization configuration and directs the browser through the authorization process.

The user selects a synthetic patient and approves the requested access. The authorization server returns the browser to the configured redirect URI, `index.html`, with the authorization response.

The SMART client library handles the authorization-code and access-token exchange, including the applicable security steps.

In `index.html`, `FHIR.oauth2.ready()` initializes the authorized FHIR client after the browser returns from authorization. The application then uses that client to make authorized FHIR requests.

The access token allows the application to retrieve the resources permitted by the granted scopes. The application does not use a client secret.

## Requirement 4: Accurate and Understandable Information

The dashboard organizes patient information into clearly labelled sections so that clinicians can review the available information.

Recent clinical observations display their values, units, and dates when available. The application displays "Not recorded" when a requested result is unavailable.

Clinical summary sections display recorded resources or an empty-state message when no entries are returned.

A missing or unavailable allergy record is not presented as confirmation that the patient has no known allergies. The application does not establish that an empty section means the patient's clinical history is complete.

The application also has limitations. It retrieves up to 100 entries per resource request and does not currently implement pagination. When a resource request fails, the current implementation returns an empty list, so an empty section may not distinguish between no returned records and a failed request.

## Requirement 5: Responsible Development

### Synthetic Patient Data

The application was developed and tested using synthetic patient records from the SMART Health IT R4 sandbox. No real patient records are intended to be used.

### Secret Protection

The application uses the SMART client library to handle the authorization workflow and authorized FHIR requests. No client secret, password, or manually embedded access token is required in the public source code. The application requests read-only patient permissions rather than permissions to modify patient records.

The application should only be demonstrated using synthetic data. Authorization tokens and other sensitive credentials should not be included in public repository content, screenshots, or demonstration recordings.

### Implementation Limitations

This is an educational application and not a production clinical system. It does not replace an electronic health record, provide clinical decision support, or guarantee that all patient information is available in the sandbox.

The patient summary sharing feature uses a public demonstration hosting service and is not intended for real patient information or production use.

## Requirement 6: Not Applicable

This requirement is not applicable because the application is primarily designed for clinician-facing appointment preparation rather than patient-directed health record retrieval and sharing.

The application includes an additional SMART Health Link and QR code feature that demonstrates patient summary sharing, but this does not change the application's primary intended audience.

