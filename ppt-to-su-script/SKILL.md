---
name: ppt-to-su-script
description: Convert PPT/PDF slides into a natural Chinese presentation script in Su's calibrated style. Use when the user asks Codex to write, revise, or draft a spoken script from slides for classroom presentations, group reports, academic research reports, business/management cases, innovation/leadership presentations, or similar PPT-based speaking tasks; especially when the user wants the script to sound oral, structured, story-driven, analytical, and not like reading slide bullets.
---

# PPT To Su Script

## Goal

Turn slides into a spoken Chinese script that feels like a real classroom presentation: clear enough for academic reporting, lively enough to hold attention, and faithful to the slide logic without reading the slide text aloud.

## Core Principles

- Rebuild the deck into a narrative, not a page-by-page paraphrase.
- Keep the user's voice: oral, direct, lightly witty, analytical, and guided by "我们".
- Prefer concrete scenes and audience questions before abstract concepts.
- Preserve academic/statistical accuracy; never invent results, citations, sample sizes, or significance.
- Match the occasion. A statistics report should be restrained; a management case can be more story-like and humorous.

## Workflow

1. Read the whole deck before writing.
   - Identify the topic, course context, audience, section structure, and likely speaking time.
   - Distinguish required slide content from decorative or repetitive text.
   - If slides include charts/tables/screenshots, inspect them visually when possible.

2. Extract the deck's "one-line question".
   - Phrase it as the problem the audience should care about.
   - Examples: "共友互动会不会让我们更愿意点赞评论？" or "汪滔是怎么从只做产品走向管理熵减的？"

3. Choose the script mode.
   - **Academic/statistics report**: use restrained humor, explicit methods, transparent hypothesis results, and time-control phrases.
   - **Management/leadership case**: use stronger narrative arc, character labels, conflict, turning point, and conceptual takeaway.
   - **Innovation/business model presentation**: use stakeholder conflict, pain points, mechanism reconstruction, and value-creation language.

4. Build the narrative arc.
   - Open with a relatable scene, object, question, or observation.
   - Introduce the group/topic naturally.
   - Move through sections with clear transitions.
   - For each section, answer: why this part matters, what the slide says, what it means, and how it connects to the main question.
   - End by returning to the course concept, research question, or central takeaway.

5. Translate slide bullets into spoken explanation.
   - Do not say "这一页展示了..." unless the slide itself needs orientation.
   - Collapse dense methods/results slides into a few signposted ideas.
   - Keep important numbers, p-values, sample sizes, reliability coefficients, and hypothesis decisions exact.
   - Add only the minimum connective explanation needed for the audience to follow.

6. Calibrate the draft.
   - Remove over-polished essay language.
   - Add natural speaking cues where useful: "简单来说", "换句话说", "由于时间关系", "这里我们先做一个初步判断".
   - Avoid piling up rhetorical flourishes; one strong hook or analogy is enough for a formal report.

## Style Rules

- Use "我们" as the default guide voice: "我们先来看", "接下来进入", "到这里".
- Use audience-facing questions sparingly but early: "大家可以先回想一个场景".
- Prefer short paragraphs that can be spoken in one breath.
- Use labels to compress analysis: "焦虑路径", "社会规范路径", "构念冗余", "技术理想主义者".
- Use contrast sentences for insight: "不是因为 X，而是因为 Y"; "不是摆设"; "更像是 X，而不是 Y".
- Include pragmatic presenter phrases when appropriate: "由于时间关系，这一步就跳过"; "后面我们会解释".
- In statistical reports, report hypotheses cleanly: "所以，H1 成立。H2 不成立。"
- Make the ending memorable but not theatrical: a final sentence should reframe the case/research finding in plain language.

## Output Shape

Default to a complete script in Chinese unless the user asks for an outline.

Use this structure when the deck has no special requirements:

1. Title line.
2. Opening hook.
3. Topic and agenda.
4. Section-by-section spoken script.
5. Summary and closing.

For long decks, write a complete first version rather than asking the user to choose details. Mention assumptions only when they affect accuracy or length.

## Quality Checks

Before finalizing, verify:

- The script answers the deck's central question.
- Every hypothesis/result in the slides is represented accurately.
- The opening is connected to the actual topic, not generic.
- The script has transitions between major sections.
- Dense slide bullets have been converted into oral explanation.
- The tone is not too literary, too comedic, or too AI-polished.
- The script includes enough "presentation logistics" to be usable live.

## References

Read `references/su-style-examples.md` when you need examples of sentence moves, transition patterns, or calibration notes from the user's revised scripts.
