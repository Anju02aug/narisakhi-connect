# narisakhi-connect
PIN-code-based public resource discovery platform for women
# NariSakhi Connect

**Local Needs. Real Solutions.**

A PIN-code-based public-resource discovery platform designed to help women find local support services, public resources and skill-development opportunities.

🌐 **Live Demo:** https://https-narisakhi-connect-lovable-app.lovable.app/

## Project Poster

![NariSakhi Connect - Project Showcase](NariSakhi%20Connect_%20Empowering%20Women%20Through%20Technology.png)



## Project Demonstration Video

Watch the NariSakhi Connect application walkthrough:

[▶ Watch NariSakhi Connect Demo on YouTube](https://youtu.be/eGUe6-VOKwQ)


**Live Application:** https://narisakhi-connect.lovable.app/


## Project Overview

Information about public services and support opportunities is often scattered across different departments and websites.

NariSakhi Connect aims to make local resource discovery easier through a simple six-digit PIN-code search.

## Key Features

- Six-digit Indian PIN-code validation.
- Location-based resource discovery using PIN codes.
- Four resource categories:
  - Shelter
  - Legal Aid
  - Healthcare
  - Skill Centre
- Resource cards displaying available addresses, contact numbers and timings.
- Responsive user interface.
- Direct phone-call links where numbers are available.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js, TypeScript | User interface and application logic |
| Styling | Tailwind CSS | Responsive UI design |
| Development Platform | Lovable | AI-assisted application development |
| Backend/API | Supabase REST API (PostgREST) | Fetches local resource data |
| Database | Supabase PostgreSQL | Stores public resource information |
| Security | Row Level Security (RLS) | Controls database access |
| Icons | Lucide React |
| Hosting | Lovable Cloud | Application deployment |
| Version Control | GitHub | Source code management and version history |

## API Documentation

NariSakhi Connect uses the Supabase REST API (PostgREST) to retrieve local resource information from the PostgreSQL database.

### API Overview

- **Backend:** Supabase
- **API type:** REST API
- **Data format:** JSON
- **Database table:** `resources`
- **Operation:** Read-only resource retrieval

### Resource Search Endpoint

```http
GET https://<YOUR_SUPABASE_PROJECT_ID>.supabase.co/rest/v1/resources?pincode=eq.302017
```

### Request Parameters

| Parameter | Description |
|---|---|
| `pincode` | Six-digit Indian PIN code |
| `eq` | Exact-match filter |

### Example Request

```http
GET /rest/v1/resources?pincode=eq.302017
```

### Expected Response

The API returns matching resource records in JSON format, including available fields such as name, category, address, phone and timings.

### Security

- Database access is controlled through Supabase Row Level Security (RLS).
- Public access is intended for permitted read-only resource retrieval.
- Never expose Supabase service-role keys or other secret credentials in public documentation.

### API Testing

API endpoint and response testing evidence can be added using Postman or the Supabase API interface.

### Development Approach

The application was developed using an AI-assisted development workflow. AI tools supported requirements analysis, code generation, troubleshooting and documentation, with human review and testing.


## Guardrails and Security

NariSakhi Connect follows basic validation, data-access and security practices.

### 1. Input Validation
- Accepts only six-digit Indian PIN codes.
- Rejects invalid or incomplete PIN-code inputs.
- Displays a clear message when no resources are found.

### 2. Database Access Control
- Uses Supabase Row Level Security (RLS).
- Public access is intended for resource discovery and read-only retrieval.
- Public insert, update and delete operations are restricted.

### 3. Data Quality
- Resource records are checked for essential fields such as PIN code, name and category.
- Duplicate records should be avoided.
- Resource information should be verified with the relevant service provider.

### 4. Privacy and Responsible Use
- The application is designed to help users discover public support resources.
- Users should verify contact details, timings and eligibility directly with the provider.
- The application does not guarantee service availability or eligibility.

### 5. Secret Management
- Private credentials, passwords and API secrets must not be committed to GitHub.
- Environment variables should be used for sensitive configuration.
- Public repository files must be reviewed before publication.


  ## System Architecture

The NariSakhi Connect application follows a simple three-layer architecture connecting the frontend, REST API and database.

```text
             USER
               |
               v
      LOVABLE-HOSTED FRONTEND
        React + TypeScript
               |
               v
       PIN CODE VALIDATION
          (6 Digits)
               |
               v
       SUPABASE REST API
          (PostgREST)
               |
               v
       SUPABASE POSTGRESQL
          Resources Table
               |
               v
        RESOURCE RESULTS
               |
       -------------------
       |        |        |
    Shelter  Legal Aid  Healthcare
               |
          Skill Centre
```

### Architecture Components

- **Frontend:** Accepts PIN-code input and displays resource cards.
- **Validation:** Checks whether the entered PIN contains six digits.
- **Backend/API:** Supabase REST API retrieves matching resource records.
- **Database:** PostgreSQL stores local resource information.
- **Output:** Displays relevant support and public-resource categories.

**Data Flow:** User Input → PIN Validation → Supabase REST API → PostgreSQL → Resource Results.


### Design and UI

The NariSakhi Connect user interface was designed and developed directly using Lovable. A separate Figma prototype was not used.


## Deployment and Hosting

NariSakhi Connect is deployed using Lovable's hosting platform.

- **Frontend hosting:** Lovable
- **Live application:** https://https-narisakhi-connect-lovable-app.lovable.app
- **Backend and database:** Supabase
- **Database:** Supabase PostgreSQL
- **Source code:** GitHub

The application is accessible through its public deployment URL. The frontend communicates with Supabase to retrieve matching resource records.

**Note:** A separate Vercel deployment has not been configured.


## Application Workflow

1. User enters a six-digit PIN code.
2. The application validates the PIN.
3. The frontend queries the Supabase resources table.
4. Matching resources are retrieved.
5. Results are displayed as resource cards.


## Project Objectives

- Simplify access to local support information.
- Bring multiple resource categories into one search experience.
- Improve discoverability of public services and opportunities.
- Build an accessible and user-friendly resource discovery platform.


## Future Enhancements

- Hindi text-to-speech accessibility.
- Multilingual support.
- Verified official resource links.
- Eligibility information.
- Expanded geographic resource coverage.


## Security

The application uses Supabase for resource retrieval. Database access should remain read-only for public users, protected by Row Level Security policies.

**Never upload private API keys, passwords or environment secrets to this repository.**

## Project Links

- **Live Application:** https://narisakhi-connect.lovable.app/
- **Source Code:** This GitHub repository

---

*Social-impact technology project focused on making local support resources easier to discover.*
