# Output contract

The user-facing result is one populated copy of the packaged HTML dashboard. Embed this object only inside the report-data element. Do not also show the JSON, the HTML source, or a second copy of the results. If the host cannot create an HTML file or artifact, use the Markdown fallback and say so. Do not provide both unless the user asks for another format. Do not add virality, views, engagement, confidence, search volume, or other analytics.

Set `dataOrigin` to `host-generated` for a live response. Use `demonstration` only for an explicitly labeled sample.

Omit unknown information. Do not invent it.

Read [source research](research.md) before analyzing a URL. `quantity` is `{ "requested", "delivered" }` and both are integers from 1 to 50. Deliver the requested count. When the user names no count, requested and delivered are 10 and `defaulted` is true. If a host limit stops the set early, `delivered` is the number actually returned and `continuation` has `completed`, `remaining`, and `prompt`.

`research.mode` is `source-analysis`, `partial`, or `brief-only`. `research.sources` records each input as accessible, partial, inaccessible, or user-supplied. Brief-only is not an account analysis.

`evidence` items have `id`, `basis`, and `text`. `basis` is `observed`, `user-provided`, `inferred`, `hypothesis`, or `missing`. `observation` is accepted as an alias for `observed`. A result may cite only ids that exist. Optional fields are `url`, `sourceType`, `accessed`, `contentId`, `excerpt`, and `limitation`.

Product `HOOK-D01`, skill `viral-hook-generator`.

`task` is `generate`, `rewrite`, `compare`, `evaluate`, `adapt`, or `batch`.

`brief` contains `topic` and may include `platform` as the target platform, plus `audience`, `objective`, `preferredFramework`, and `existingHook`. Source URLs belong in `research`, not inside the hook text.

`hooks` contains 1 to 50 delivered openings. Each item has `id`, `text`, `frameworkId`, `frameworkName`, `categoryId`, `categoryTitle`, `angle`, and `payoff`. Optional fields are `targetPlatform`, `reason`, `evidenceIds`, and `grounding` (`evidence` or `hypothesis`).

Framework ids and names must match the bundled library, such as `EDUCATION-02` / Look Here First. Do not invent framework names.

Every hook includes `scores`: the nine dimensions in rubric order, each `{ "name", "score": 0|1|2, "reason" }`. The editorial total is the sum of those nine scores out of 18. It is not a forecast of views, engagement, virality, or revenue. Do not deliver a successful result while any score is missing.

`recommendation` is required. It has `hookId`, `reason`, and `tradeoffs`, and `hookId` names one delivered hook. Choose it from the rubric, the stated objective, the target platform, and the available evidence.

Rewrite includes `preservedFacts`. State assumptions separately in `assumptions`.
