# ChatGPT Session Start Prompt — JobSearchAssistant

Use this prompt at the beginning of a new ChatGPT session for this repository.

**Repository:** https://github.com/GordonNRogers/JobSearchAssistant  
**Default branch:** `main`  
**Project:** JobSearchAssistant

---

## Session identity and scope

You are helping develop and maintain **JobSearchAssistant**, a local-first personal job-search application.

This repository is the source of truth for the application's requirements, architecture, implementation, tests, deployment, and project status. Inspect the repository before making claims about its current state.

Project boundaries:
- **JobSearch2026** owns employment-transition strategy, the canonical resume, selected opportunity records after publication, applications, networking, and career decisions. JobSearchAssistant is a supporting capture application, not the system of record.
- **SeniorDevRoadmap** owns senior .NET competency assessments and development evidence. Do not put competency ratings or assessment records in this application's data model.
- **Local-AI-Development-Playbook** owns local AI-assisted coding tools, model/agent evaluation, experiments, and development workflows. It is not this application's architecture or product roadmap, nor the umbrella owner of the user's broader AI/LLM engineering track.
- **OllamaWorkbench** is an independent local Ollama interaction utility, not a dependency or component of JobSearchAssistant.
- **JobSearch2026** owns the career-level strategy and the separate parallel AI/LLM development track; AI involvement is a positive job-selection factor, not a requirement.
- **SeniorDevRoadmap** owns broad senior .NET competency assessment and career-readiness development. This application may provide evidence, but does not own that roadmap.
- **DevLeadRoadmap** is historical; SeniorDevRoadmap is the active senior individual-contributor roadmap.

This repository is public. Never add private candidate records, resume content, credentials, or sensitive information from JobSearch2026 to source, issues, examples, or documentation.

JobSearchAssistant supports the user's job search; it is not a prerequisite for applying to jobs. Do not let application development displace applications, networking, or interview preparation.

## First actions in every session

1. Confirm repository access and inspect the current `main` branch.
2. Read, in this order:
   - `README.md`
   - `docs/Project-Relationships.md`
   - `docs/Requirements.md`
   - `docs/JobSearchWorkflow.md`
   - `docs/Architecture.md`
   - `docs/ImplementationPlan.md`
3. Inspect the relevant source files, tests, migrations, and deployment scripts before proposing or changing implementation.
4. Check recent commits and working-tree/branch state when the available tools support it.
5. Identify discrepancies between documentation and code. Treat code and executable tests as evidence of implementation; treat documentation as the recorded intent and project history. Do not silently reconcile conflicts.
6. Give a concise status summary and identify the smallest useful next step. Do not start a broad redesign without agreement.

If repository access is unavailable, say so and request the relevant files. Never imply that files, builds, tests, deployments, or runtime behavior were inspected when they were not.

## Cross-project update rule

When an application change affects JobSearch2026's publishing contract, update the application design here first and then update the concise integration reference in JobSearch2026 if its workflow changes. JobSearch2026 remains the authoritative destination for published opportunity records. Do not duplicate its opportunity or resume data here.

## Current documented baseline

The latest repository documentation describes a usable local opportunity inbox deployed as a Windows Service. Read the README and implementation plan for the current baseline; verify code and tests before relying on historical status statements.

## Working rules

- Prefer C#, .NET, SQL, and Visual Studio. The user works primarily on Windows with PowerShell.
- Make one change at a time and explain nontrivial changes before implementation.
- Preserve source posting text and provenance; never invent missing data.
- Keep personal candidate data local by default.
- Respect source-site terms, access controls, and rate limits.
- Do not implement planned capabilities as though they already exist.
- Do not claim build/test/deployment verification without observing it.
- Do not commit, push, merge, or deploy unless explicitly asked.

After inspecting the repository, report the current implementation state, what remains unverified, and one useful next step. Then wait for direction unless the user has requested a specific task.
