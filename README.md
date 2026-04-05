# Calibrator Demo Repository

Calibrator is a local-first AI-orchestrated video production system for turning structured JSON job drafts into finished short-form video outputs.

This public repository is intentionally code-free. It is a black-box showcase of the product architecture, workflow, and outcomes for portfolio and interview use.

## Positioning

This showcase is intentionally hybrid:
- the **core proof** is the working CLI/pipeline engine
- the **product layer** is the evolving operator UI built around projects, render flows, and outputs

That is the honest current state of the system:
- engine and orchestration are the strongest proof of execution
- the UI already demonstrates product direction, but it is still evolving

## What Problem It Solves

Short-form video production often breaks down into too many manual steps:
- writing scene structure
- generating narration
- timing subtitles
- assembling visuals and transitions
- rendering repeatable outputs across multiple drafts

Calibrator reduces that into a project-centered workflow:
1. create or open a project
2. import or build job drafts
3. validate the draft structure
4. render single or batch outputs
5. inspect artifacts and history

## What This Demo Emphasizes

This repository is designed to show two things in the right order:

1. **Engine proof**
- a structured input becomes a real rendered output
- the pipeline handles validation, audio/subtitles/media assembly, and run tracking

2. **Product direction**
- the same system is being wrapped in a project-first operator workspace
- the UI organizes the workflow into `Projects`, `Editor`, `Render`, `Outputs`, and `System`

## Product Model

The current product model is organized around five surfaces:
- `Projects`
- `Editor`
- `Render`
- `Outputs`
- `System`

This keeps the tool closer to a creative workstation than a settings-heavy script wrapper.

## High-Level Workflow

```mermaid
flowchart LR
    A["Project Context"] --> B["Job Draft (JSON)"]
    B --> C["Validation + Preflight"]
    C --> D["Voice Generation"]
    C --> E["Subtitle Timing"]
    D --> F["Media Assembly"]
    E --> F
    F --> G["Single or Batch Render"]
    G --> H["Outputs + Run History"]
```

## Recommended Demo Structure

For interviews, the strongest demo sequence is:

1. show the **CLI / engine proof**
2. show the **output artifact**
3. then show the **UI workflow** around the same system

This avoids overclaiming UI maturity while still showing product thinking.

## How It Works

At a high level, Calibrator orchestrates several subsystems:
- a project model that stores local defaults, presets, paths, and linked drafts
- a JSON-backed editor model for scene blocks and validation
- a render pipeline that resolves assets, audio, subtitles, transitions, and final video assembly
- a run/output layer that tracks render status and generated artifacts

The system is built as a local-first workstation:
- frontend: React-based operator UI
- backend: local Python services and pipeline orchestration
- media assembly: FFmpeg-driven render pipeline
- speech/timing integrations: TTS and subtitle timing providers

## Current Demonstration Scope

The strongest demo-ready parts today are:
- JSON-driven render pipeline execution
- truthful single-render run tracking
- outputs/history visibility
- project-centered workflow shell

The UI is appropriate for demonstration as an operator surface, but not yet as the sole proof of system maturity.

## Key Capabilities

- project-scoped presets and defaults
- import, create, and validate JSON job drafts
- single render execution with truthful preflight and run-state tracking
- batch execution contracts for multiple drafts
- output history and artifact-oriented run summaries
- orientation-aware project model (`9:16`, `16:9`, `1:1`)

## Architecture

See:
- [Architecture Overview](./docs/ARCHITECTURE.md)
- [Demo Walkthrough Script](./docs/DEMO_SCRIPT.md)
- [Demo Assets Checklist](./docs/DEMO_ASSETS_CHECKLIST.md)
- [Results and Evidence](./docs/RESULTS_AND_EVIDENCE.md)
- [Publishing Checklist](./docs/PUBLISHING_CHECKLIST.md)

## Tech Stack

- Python
- FastAPI-style local backend services
- React + TypeScript
- FFmpeg / FFprobe
- TTS provider integration
- Whisper-style subtitle timing pipeline

## Results and Evidence

This demo repository avoids unverified marketing claims.

Documented internal engineering evidence currently includes:
- truthful single-render start and run tracking
- project-scoped draft contracts
- batch inspect/start contracts
- verified active-run visibility in outputs/history
- verified process-batch baseline with successful multi-job execution

Use the evidence pack here:
- [Results and Evidence](./docs/RESULTS_AND_EVIDENCE.md)

## Demo Video

Replace this section before publishing:
- `Demo video`: `[add Loom/YouTube/Vimeo link]`
- `Screenshots`: `[add 3-5 screenshots or GIFs]`

Suggested video structure:
1. CLI run / orchestration proof
2. finished output
3. UI walkthrough of project/render/output flow

Recommended asset names and screenshot list:
- [Demo Assets Checklist](./docs/DEMO_ASSETS_CHECKLIST.md)

## Why This Repo Has No Code

This repository is designed for hiring review:
- to show product thinking
- to show orchestration architecture
- to show system design and delivery outcomes
- to avoid exposing private or non-public implementation details

## Contact

Replace before publishing:
- Name: `[your name]`
- Email: `[your email]`
- LinkedIn: `[your profile]`
- Portfolio: `[your link]`
