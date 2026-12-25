## Overview

Health Vietnam (`v1.2.0`, `CC-BY-4.0`) provides a zero-auth Streamable HTTP Remote MCP endpoint (`https://healthvietnam.com/mcp`) and companion open-source reference repository connecting ChatGPT, Claude, and other MCP clients to evidence-based clinical calculators, interactive health quizzes, and public healthcare directory lookup tools. All tools are educational reference resources designed with a strict Zero-PHI architecture.

## Key Capabilities

- **60 Clinical Calculators & Screeners (`60/60` via MCP & JSON API):** Stateless cardiometabolic, renal, liver, maternal, pediatric, BMI/WHO Asia-Pacific, and nutrition tools with public localized Methodology Centers (`/en/tools/methodology`)
- **Zero-Auth Remote MCP (`12` Read-Only Tools):** Streamable HTTP endpoint at `https://healthvietnam.com/mcp` with discovery via `/.well-known/mcp.json`, OpenAPI `3.1.0` (`v1.3.0`) at `/openapi.json`, and A2A Agent Card (`v1.2.0`) at `/.well-known/agent-card.json` (note: non-browser programmatic clients should pass a descriptive custom `User-Agent` header when calling the API directly)
- **52 Evidence-Based Health Quizzes:** Interactive quizzes across 28 medical specialties with public scoring and clinical-source methodology pages
- **134,700+ Vietnam Medical & BHYT Facilities:** Searchable registry of licensed hospitals, clinics, pharmacies, and health-insurance facilities
- **15-Language Coverage & 5 Agent Skills:** Supports 8 live site editions and 7 reference gateways alongside 5 installable `SKILL.md` skills (`npx skills add healthvietnam/healthvietnam.com`)

## Pricing & Access

Completely free open-access educational reference (`CC-BY-4.0`). No account or API key is required; computational tools run client-side on the web with Zero-PHI telemetry.

## Links

- GitHub Repository: <https://github.com/healthvietnam/healthvietnam.com>
- Remote MCP Endpoint: <https://healthvietnam.com/mcp>
- Web Portal & Methodology Center: <https://healthvietnam.com/en/tools/methodology>
