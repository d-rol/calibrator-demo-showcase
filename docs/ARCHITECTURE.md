# Architecture Overview

## System Shape

Calibrator is a local-first orchestration system for structured video generation.

```mermaid
flowchart TD
    U["User"] --> UI["Frontend Workspace<br/>Projects / Editor / Render / Outputs / System"]
    UI --> API["Local Backend API"]
    API --> P["Project Service"]
    API --> E["Editor / Job Draft Service"]
    API --> R["Render Service"]
    API --> B["Batch Service"]
    API --> H["Run / History Service"]
    R --> TTS["TTS Provider"]
    R --> STT["Subtitle Timing / Whisper Path"]
    R --> FF["FFmpeg Assembly"]
    P --> FS["Local Project Storage"]
    E --> FS
    B --> FS
    H --> FS
    FF --> OUT["Rendered Outputs + Artifacts"]
```

## Main Entities

### Project

A persistent local workspace that owns:
- name
- format/orientation
- asset and output paths
- project defaults
- linked job drafts
- render presets
- output history

### Job Draft

A JSON-backed render scenario that may come from:
- imported JSON
- manual editor work
- future AI-assisted generation

### Scene Block

The editor unit that maps to the render contract:
- order
- duration
- voice text
- subtitle text
- pause behavior
- stock or external media reference
- overlay accent
- SFX and transition settings

### Run

A single execution of one job draft.

### Batch

A grouped execution over multiple drafts with shared render settings.

## Orchestration Responsibilities

### Frontend

The UI is responsible for:
- project selection
- editor interactions
- render start/preflight
- output browsing
- truthful status presentation

### Backend

The backend is responsible for:
- project persistence
- job draft import/list/get/update/validate
- single render start
- batch inspect/start/status
- run summaries and history truth

### Pipeline

The pipeline is responsible for:
- asset resolution
- audio generation
- subtitle timing
- transition assembly
- final output rendering

## Why This Matters

This separation is important for AI-native orchestration work because it shows:
- clear responsibility boundaries
- stable contracts between layers
- a product model that can safely support future AI-assisted draft generation
