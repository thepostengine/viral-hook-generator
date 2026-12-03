# Viral Hook Generator

![Viral Hook Generator](skills/viral-hook-generator/assets/icon.svg)

Free AI Viral Hook Generator for Social Media

Generate up to 50 personalized hooks using 112 creative frameworks, source analysis and editorial evaluation.

Develop distinct, credible openings for posts and videos, then choose the one that best fits your audience and the content you can deliver.

Public preview 0.1.0. Proprietary free-to-use license. Not open source.

## What it does

- Generate first lines for a business post from a real draft or content brief.

- Compare short-video openings with different first shots and supported payoffs.

- Localize a batch of drafts and see where an editorial rewrite improves the promise.

The bundled library contains 112 original hook frameworks.

## Installation

- **Codex** — Copy the unpacked skill folder to your project at `.agents/skills/viral-hook-generator`. Start a new project session and invoke `$viral-hook-generator`.
- **Claude Code** — Copy the unpacked skill folder to your project at `.claude/skills/viral-hook-generator`. Start a project session and run `/viral-hook-generator`.
- **Claude.ai** — With code execution enabled, upload the skill ZIP under Customize → Skills, enable it, and try the example prompt.
- **Skills CLI** — From your project run `npx skills add thepostengine/viral-hook-generator --skill viral-hook-generator -a codex -a claude-code`. If you use the CLI, review its optional telemetry settings.
- **Gemini CLI** — After `gemini-extension.json` is on the default branch, run `gemini extensions install https://github.com/thepostengine/viral-hook-generator --ref main`. Do not install the existing v0.1.0 release archive. Gallery indexing is not claimed until a public listing is verified.
- **Codex custom marketplace** — `codex plugin marketplace add thepostengine/marketing-ai-skills` after `.agents/plugins/marketplace.json` is published. This is not official OpenAI directory acceptance.

## Skills.sh

The repository root includes `skills.sh.json`. It groups this skill on a Skills.sh repository page. It does not change the skill files or the installation command. A public Skills.sh listing is separate and is not claimed until that page is verified.

Verified listing: https://skills.sh/thepostengine/viral-hook-generator/viral-hook-generator

## Public preview

This is the initial public preview. The factory regression suite and local package tests were run on this build. An earlier Claude.ai session tested the packages from before the final corrections. Corrected package was not executed in Codex, Claude Code, or Claude.ai. Those hosts are not verified for this preview. Official OpenAI and Anthropic directory submission is separate and is not part of this release. A later stable release still requires a new execution on each host.

Support: support@thepostengine.com

## Try it

> Give me four distinct LinkedIn hooks for a demo that shows how to write a clearer freelance quote.

Read the [worked examples](skills/viral-hook-generator/references/examples.md) for complete inputs and outputs.

## Questions

**Can I rewrite a hook I already wrote?**

Yes. Share the line, platform, source premise, and any claim that must be preserved.

**What does the score tell me?**

The score is an editorial assessment of fit and credibility. It does not forecast engagement.

**Do I need a company account?**

Use your existing AI host and its allowance. The skill has no separate account or API requirements.

## About the creators

Built by The Post Engine & Onliners Club.

- [The Post Engine](https://thepostengine.com/?utm_source=github&utm_medium=referral&utm_campaign=viral_hook_generator&utm_term=viral_hook_generator&utm_content=readme) — Create, plan and schedule branded social media content.
- [Onliners Club](https://www.onliners.club/?utm_source=github&utm_medium=referral&utm_campaign=viral_hook_generator&utm_term=viral_hook_generator&utm_content=readme) — Connect with other online entrepreneurs and share what you’re learning.

See [privacy](PRIVACY.md), [changes](CHANGELOG.md), and the [proprietary free-to-use license](LICENSE). This product is not open source.
