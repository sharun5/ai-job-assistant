# AI Job Assistant

An AI-powered job-search skill for analyzing resumes, discovering relevant job openings, checking candidate fit, identifying skill gaps, researching employers and preparing application materials.

## Goals

- Support fresh graduates, early-career candidates and experienced job seekers.
- Search by role, skills, location, seniority and work preferences.
- Cover both technical and non-technical roles.
- Explain why a role matches instead of producing an unexplained score.
- Keep resumes truthful: never invent skills, experience or achievements.
- Preserve original job and employer application links.
- Never apply or contact employers without the user's explicit approval.

## Agensi integration

The skill is designed to use Agensi data tools when enabled on the listing. The current instructions refer to:

- Indeed Search jobs
- Search the open web with Google

Agensi tool availability can change. Confirm the enabled tool list and the tool fields in Agensi before publishing. Tool charges are separate from any skill price and should be disclosed to users before broad or repeated searches.

## Repository structure

```text
ai-job-assistant/
├── SKILL.md
├── README.md
└── references/
    └── matching-rubric.md
```

## Current status

Version 0.1.0 — initial skill instructions and matching policy.

This repository is the development source. The original `ai-resume-screener` repository is separate and is not modified by this project.

## Roadmap

- [ ] Confirm exact Agensi tool availability and result fields.
- [ ] Test job searches for India, Hyderabad and remote roles.
- [ ] Test technical and non-technical job matching.
- [ ] Test duplicate detection and status-evidence labels.
- [ ] Add sample test cases using fictional candidate profiles.
- [ ] Package and validate the ZIP for Agensi submission.
