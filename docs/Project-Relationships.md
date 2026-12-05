# Project Relationships

JobSearchAssistant is a supporting application in a broader set of independent projects. This document defines boundaries; it does not add application functionality.

- **JobSearch2026** is the private system of record for employment-transition strategy, canonical resume content, selected opportunities after publication, applications, networking, and career decisions. JobSearchAssistant captures opportunities and may publish them through the separately approved integration. JobSearch2026 remains authoritative after publication.
- **SeniorDevRoadmap** owns competency assessment, evidence, and targeted development. Competency ratings and assessment records do not belong in this application's data model.
- **Local-AI-Development-Playbook** owns local AI-assisted coding tools, agent/model evaluation, and development experiments. It is not this application's product roadmap or runtime dependency, and it does not own the user's broader AI/LLM application-engineering track.
- **OllamaWorkbench** is an independent local Ollama interaction utility, not a component or dependency of JobSearchAssistant.
- **JobSearch2026** owns the career-level strategy, including the separate parallel AI/LLM development track and the decision to treat AI involvement as a positive job-selection factor rather than a requirement.
- **SeniorDevRoadmap** owns broad senior .NET competency assessment and career-readiness development. This application may provide project evidence, but the detailed competency assessment belongs there.
- **DevLeadRoadmap** is historical; SeniorDevRoadmap is the active senior individual-contributor roadmap.
- **DevLeadRoadmap** is historical and is not the active senior individual-contributor roadmap.

## Data and privacy boundaries

- This public repository must not contain private candidate records, resume content, credentials, or sensitive information from JobSearch2026.
- Publishing to JobSearch2026 is an explicit, one-way workflow. It must preserve source content, avoid inventing missing fields, and never overwrite a different existing opportunity record.
- Until the publishing feature is implemented and end-to-end tested, documentation must continue to label it planned, not available.
- The application stores its local capture data; it does not become the canonical employment record merely because it contains an opportunity inbox.
- Do not add dependencies on SeniorDevRoadmap, Local-AI-Development-Playbook, or OllamaWorkbench to the application.

Each project owns its own detailed records. Keep only the boundary and integration contract here.
