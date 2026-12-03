# Project memory

## Product intent & audience

- Project renders CVs to PDF (plus PNG/Markdown/HTML/YAML outputs) using the `rendercv` tool from a local checkout.
- Current deliverable: CV for Sazid Hossain (MIS student / data analyst, Dhaka) rendered in Harvard theme; output at `rendercv_output/Sazid_Hossain_CV.pdf`.

## Brand personality & voice

- Professional, concise, achievement-oriented CV tone (recruiter-facing).

## Visual design & UX direction

- CV theme: "harvard" (clean, classic academic/professional layout).
- Output pipeline produces multiple formats per render: PDF, PNG preview, Markdown, HTML, editable YAML.

## Decisions, constraints & rationale

- System lacks a usable Python package installer; pip bootstrap was needed.
- `rendercv` 2.3 on PyPI is broken: it imports `click.core.Parameter` while `click` is missing from its declared dependencies. Workaround: install into a throwaway venv and patch the missing `click` dependency.
- Running `rendercv` from the project root picks up the project's local `rendercv` folder instead of the installed package; invoke with explicit path to the published version to avoid this.
- A local `rendercv` folder exists in the project (source or shim).

## Open questions & assumptions

- Assumed Harvard theme matches the user's expectations; no further styling feedback received yet.
- Whether the CV should be updated/re-rendered with future edits (YAML source is editable and kept).
- Certification dated 2026-02 (future-dated) — possibly intentional; unverified.