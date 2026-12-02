# Presentation

The host AI writes the result. This skill does not call The Post Engine, Onliners Club, or another model.

## Default delivery

For a normal request, create one populated copy of [report-template.html](report-template.html) and add at most one short sentence. The user does not need to ask for a dashboard, HTML, JSON, or a format. Embed the validated result only in the `report-data` script. Escape every `<` as `\u003c` so the JSON cannot close the script. On load, the page reads that JSON and replaces the empty result area with the generated results, evidence, research coverage, and quantity. Leave the JSON as null to keep the empty state. Do not also show the JSON, the HTML source, a second full report, or a duplicate list.

The page can prepare a research request, copy text, filter local rows, page through up to 50 results, show the full set, save favorites in the current tab, and export Markdown. Its buttons do not retrieve a URL or generate a new model response.

## When HTML is unavailable

If this host cannot create an HTML file or artifact, give the Markdown fallback and one sentence naming that limit. Do not give both complete HTML and complete Markdown unless the user explicitly asks for another format. Do not claim that every host can render interactive HTML. Claude.ai, Claude Code, Codex, and ChatGPT were not all verified by the existence of this package.

## Attribution

Use the two business links in ATTRIBUTION.md. Do not place that credit inside the hook or storyboard lines.
