# AppCompiler ⚡
Natural Language → Validated Executable App Config

## What it does
Converts a plain English app description into a complete, validated configuration through a 4-stage pipeline.

## Pipeline
1. **Intent Extraction** — Parses user prompt into structured form
2. **System Design** — Converts intent into app architecture, entities, roles
3. **Schema Generation** — Generates UI, API, DB, and Auth schemas
4. **Refinement & Validation** — Repairs inconsistencies, validates cross-layer consistency

## Key Features
- Auto-repair engine: detects and fixes missing fields, type errors, schema mismatches
- Cross-layer consistency: API endpoints match DB tables, auth rules cover all private pages
- Handles vague and conflicting prompts with documented assumptions
- Retry logic on parse failures

## Live Demo
https://appcompiler.netlify.app
