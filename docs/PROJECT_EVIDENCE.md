# NariSakhi Connect – Project Evidence

**Tagline:** Local Needs. Real Solutions.

## 1. Project Links

| Resource | Link |
|---|---|
| GitHub Repository | https://github.com/Anju02aug/narisakhi-connect |
| Live Application | https://https-narisakhi-connect-lovable-app.lovable.app |
| YouTube Project Demo | https://youtu.be/eGUe6-VOKwQ |
| Project README | https://github.com/Anju02aug/narisakhi-connect/blob/main/README.md |

## 2. Project Poster

[View Project Poster](../NariSakhi%20Connect_%20Empowering%20Women%20Through%20Technology.png)

## 3. Architecture and Technology

- Frontend: React, TypeScript
- UI styling: Tailwind CSS
- Backend/API: Supabase REST API
- Database: Supabase PostgreSQL
- Security: Row Level Security (RLS)
- Development platform: Lovable
- Version control: GitHub

Refer to the Architecture and Technology Stack sections in the main README.

## 4. Application Workflow

1. User enters a six-digit Indian PIN code.
2. Application validates the PIN.
3. Frontend queries the Supabase resources table.
4. Matching resource records are retrieved.
5. Results are displayed as resource cards.

## 5. Testing Evidence

The documented test scenarios include:

| Test Scenario | Expected Result |
|---|---|
| PIN 302017 | Matching resource cards |
| PIN 110001 | Matching resource cards |
| Invalid PIN 12345 | Validation message |
| Alphabetic input abcdef | Validation message |
| PIN 999999 | No resources found |
| Second search | Previous results replaced |

## 6. Security and Guardrails

Refer to the Guardrails and Security section in the main README for PIN validation, database access controls, data quality and responsible use.

## 7. Presentation Evidence

- Project poster: available in the repository root.
- Project demonstration video: https://youtu.be/eGUe6-VOKwQ
- Architecture and workflow: documented in the main README.

## 8. Additional Documentation

- API documentation: main README.
- Deployment and hosting: main README.
- Design and UI: main README.
- Technology stack: main README.

## 9. Pending Supporting Evidence

The following items can be added when available:

- Postman API request/response screenshots.
- Supabase configuration and database screenshots (with credentials hidden).
- Application testing screenshots.
- Google Drive evidence folder link.
- Additional project notes and implementation screenshots.

---

**Project:** NariSakhi Connect  
**Theme:** Digital Enablement  
**Purpose:** Improve access to local support services, public resources and skill-development opportunities for women.
