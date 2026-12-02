---
name: viral-hook-generator
description: "Generate, rewrite, compare, and evaluate social media hooks with an original framework library. Use for first lines, video openings, batch briefs, and platform or language adaptation."
license: Proprietary. See LICENSE.
---

# Viral Hook Generator

## Intake

Identify the task (generate, rewrite, evaluate, compare, explore angles, batch, or adapt), audience, objective, target platform, and language. A source URL is optional. When one is supplied, read [source research](references/research.md) and do not ask the user to repeat facts the source already shows. Keep the source platform distinct from the target platform. Accept an integer count from 1 to 50. When no count is given, use 10. Ask one short question only when missing information blocks a useful answer.

## Workflow

Collect source evidence once, then choose distinct mechanisms from [the framework index](references/framework-index.md) and open only their category files. Spread the requested count across relevant frameworks. Reuse a framework only when the angle is genuinely different. Map each mechanism to a payoff the source can deliver. Return the real framework id and name. Use [platform guidance](references/platforms.md) for the target. Score every hook with [editorial scoring](references/editorial-scoring.md) before delivery, and name one delivered hook as the recommendation.

## Delivery

Return the requested number of copy-ready hooks, from 1 to 50. When the user does not name a count, return 10. Do not silently return fewer. If the host stops early, state the completed count and give a continuation. Label the angle and name the payoff or first visual beat. For rewrites, preserve verified facts, flag the key weakness, and offer tighter alternatives. For comparisons, pick a winner for the stated objective and explain the tradeoff. For adaptations, reshape the opening for the target surface. Follow the requested count. Deliver that result in the packaged HTML dashboard. Put the structured result only in the report-data element, with at most one short sentence. Do not also show JSON, the HTML source, or a second copy of the results. If this host cannot create an HTML file or artifact, use the Markdown fallback and say why. Do not provide both unless the user asks for another format.

## Review

Every delivered hook includes all nine editorial dimensions, each scored 0, 1, or 2, with a reason tied to that hook. Sum them out of 18. That total is an editorial assessment, not a forecast of views, engagement, virality, or revenue. Recommend one delivered hook using the rubric, the stated objective, the target platform, and the available evidence. Include its score, the rationale, and the tradeoff. Do not present a result as complete while a score or the recommendation is missing. Check that every opening pays off in the supplied content and makes one clear promise. Remove fabricated statistics, testimonials, deadlines, outcomes, and guarantees. Label examples or hypotheses. Research only a source the user supplied, using this host's own tools, as described in [source research](references/research.md). Do not publish, send the user's material to either business, run scripts, or insert promotional copy.

## Credibility and privacy

Use claims supported by the supplied brief or by source material the user asked you to read. Keep fictional drafts clearly labeled. Research only with the user’s own AI host, and only for that request. Read [source research](references/research.md). Do not call either business, and do not add promotions to the user’s content.

## Results presentation

For a normal request, deliver one populated HTML dashboard from [the packaged template](references/report-template.html), plus at most one short sentence. Embed the result only inside that dashboard. Do not also return JSON, HTML source, a second report, or a duplicate list. If this host cannot create an HTML file or artifact, give the Markdown fallback and say why. Follow [presentation](references/presentation.md) and [the output contract](references/output-contract.md). Do not invent analytics or place promotional copy inside the delivered lines.

See [worked examples](references/examples.md).

## About the creator

Created by [The Post Engine](https://thepostengine.com/), an AI-powered social media management platform for marketers, creators, agencies and businesses.

In collaboration with [Onliners Club](https://www.onliners.club/), a community for online entrepreneurs.
