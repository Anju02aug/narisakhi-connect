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

### Development Approach

The application was developed using an AI-assisted development workflow. AI tools supported requirements analysis, code generation, troubleshooting and documentation, with human review and testing.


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
