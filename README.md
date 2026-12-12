# CareBridge India — non-clinical healthcare journey coordination prototype

CareBridge is an early portfolio prototype exploring how international patients could organise the non-clinical parts of a healthcare journey in India.

> **Prototype only:** No real patients, doctors, hospitals, or provider partners are connected. Do not submit real personal or health information. This project does not diagnose, prescribe, triage, recommend treatment, provide medical advice, or make clinical decisions.

## Concept and demo workflows
- Patient enquiry and case-reference workflow using fictional demo data.
- Case status tracking and coordination notes.
- Demo provider directory. Every entry is **Demo — not verified**.
- General travel, accommodation, and visa-document information pages.
- Document organisation demonstration using local development storage.

The prototype does not represent verified providers, live appointments, treatment prices, medical outcomes, or partnerships.

## Run locally
Requires Python 3.10+.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000.

### Demo credentials
- Patient: `patient@carebridge.demo` / `patient`
- Provider demo role: `doctor@carebridge.demo` / `provider`
- Coordinator demo role: `admin@carebridge.demo` / `admin`

Use only fictional information. These credentials are for local demonstration.

## Project structure
- `app.py` — Flask application
- `templates/` — HTML templates
- `static/style.css` — styling
- `static/care-journey.svg` — original workflow illustration
- `private_uploads/` — local demo upload directory (never commit real uploads)

## Known limitations
This is not production-ready software. It has not undergone full route/integration, security, privacy, accessibility, or clinical validation. Local uploads are not encrypted at rest; authentication and authorisation are simplified for demonstration. There is no production-grade CSRF/MFA, tenant-aware access control, audit programme, malware scanning, managed storage, payment system, booking integration, or operational support.

Do not use this code with real patient data or for real healthcare operations. Before any real-world pilot, obtain qualified legal and security reviews, implement robust privacy/security controls, verify providers independently, and have qualified clinicians and relevant authorities review any proposed clinical boundary.

## Ownership and third-party notices
Original project materials are © 2026 Gunabala Kandhan. All rights reserved. See [COPYRIGHT.md](COPYRIGHT.md), [LICENSE](LICENSE), and [NOTICE.md](NOTICE.md). Third-party dependencies and assets remain under their respective licences. A GitHub history and copyright notice support provenance but are not formal copyright registration.
