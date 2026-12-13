# MediShift Planner

**ICU shift handover board ("passômetro") with built-in critical care calculators.**

🇧🇷 [Leia em português](README.pt-BR.md)

MediShift Planner turns each ICU patient into a structured handover card, so the incoming team gets a picture of the whole unit in minutes. It was built by a critical care physician in Brazil for daily use on ICU shifts. The interface is in Portuguese.

## Features

- **Handover cards** sorted by priority (high, medium, low), showing bed, priority and the author of the last update.
- **Automatic length of stay**: hospital day count (DIH) calculated from the admission date.
- **Antibiotic day counter**: each drug shows its current day of therapy (e.g., Meropenem D7) from the start date.
- **Search** across patient name, bed, diagnosis, current status, pending tasks and next steps.
- **Filters** by priority and by author.
- **Shared board**: the whole team reads and writes the same list through a backend; the refresh button pulls the latest changes.
- **ICU calculators**: SOFA, Cockcroft-Gault creatinine clearance, Glasgow Coma Scale and RASS.
- **Responsive layout** for phones, tablets and desktops.
- **No build step**: plain HTML, CSS and JavaScript.

## Quick start

```bash
git clone https://github.com/roberthmilanif/medishift-planner.git
cd medishift-planner
python3 -m http.server 8000
# open http://localhost:8000
```

The calculators work without a backend. The patient board needs one (see below).

## Backend

The frontend talks to a Google Apps Script web app, with Google Sheets as storage. Point `API_URL` at the top of `medishift-planner.js` to your own deployment before using the board with real patients.

| Request | Query / body | Response |
|---|---|---|
| `GET` | `?action=getPatients` | `{ "success": true, "patients": [ ... ] }` |
| `POST` | `{ "action": "savePatient", "patient": { ... } }` | `{ "success": true }` |
| `POST` | `{ "action": "deletePatient", "id": "..." }` | `{ "success": true }` |

Patient object:

```json
{
  "id": "string",
  "name": "string",
  "bedNumber": "string",
  "admissionDate": "YYYY-MM-DD",
  "priority": "Alta | Média | Baixa",
  "diagnosis": "string",
  "antibiotics": [{ "name": "string", "startDate": "YYYY-MM-DD" }],
  "currentCondition": "string",
  "pendingActions": "string",
  "nextSteps": "string",
  "author": "string",
  "lastModified": "ISO 8601 timestamp"
}
```

## Deployment

It is a static site and runs on any static host. The repository includes workflows for GitHub Pages and Azure Static Web Apps in `.github/workflows`.

## Privacy

This tool handles patient information. Prefer bed numbers or initials over full names, and make sure access to your backend and the way it stores data comply with LGPD, HIPAA or the rules that apply to you, and with your institution's policies.

## Clinical use

MediShift Planner supports clinical work but is not a medical device. Always check calculator results against the clinical picture.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE) © 2026 Roberth Milani Fernandes Silva

Maintained by Roberth Milani, MD ([@roberthmilanif](https://github.com/roberthmilanif)), critical care physician.
