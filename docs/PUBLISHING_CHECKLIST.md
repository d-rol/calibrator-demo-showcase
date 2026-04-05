# Publishing Checklist

Use this before copying the demo package into a public GitHub repository.

## Replace Before Publishing

- project name if you want a more marketable title
- demo video link in `README.md`
- contact details in `README.md`
- screenshots or GIFs
- validated metrics in `RESULTS_AND_EVIDENCE.md`

## Remove or Sanitize

- private file paths
- customer names
- API keys
- local usernames
- proprietary asset names
- internal-only business notes

## Public Repo Structure

Recommended final structure:

```text
README.md
docs/
  ARCHITECTURE.md
  DEMO_SCRIPT.md
  DEMO_ASSETS_CHECKLIST.md
  RESULTS_AND_EVIDENCE.md
  PUBLISHING_CHECKLIST.md
assets/
  video/
  screenshots/
  gifs/
```

## Suggested Repo Description

"Code-free showcase of a local-first AI-orchestrated video production workstation built around projects, JSON job drafts, and repeatable render workflows."

## Suggested Tags

- ai-engineering
- orchestration
- agentic-systems
- video-automation
- local-first
- ffmpeg
- react
- python

## Final Manual Check

1. README is understandable without opening any other file
2. architecture diagram matches the actual product
3. no unverified business claims remain
4. no source code is exposed
5. demo video shows one clean end-to-end flow
6. required screenshots from `docs/DEMO_ASSETS_CHECKLIST.md` are present
