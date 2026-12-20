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

## Development and Testing Notes

This application was developed and tested using synthetic patient data from the SMART Health IT R4 sandbox.

The SMART Health Link feature uses a public demonstration hosting service. It is intended for educational demonstration and testing, not production use or real patient information.

This application is an educational project and is not intended to replace an electronic health record system or provide clinical decision support.
