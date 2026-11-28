# Papermorph — Consolidated Project Specification

**Document status:** Approved project baseline  
**Prepared:** 2026-11-28  
**Repository:** `jzinter22-svg/papermorph-math-pilot`  
**Scope:** Consolidates the teacher-approved educational, visual, architectural, workflow, quality, and archival decisions for Papermorph.  
**Authority:** This document records decisions explicitly approved by the teacher. It does not claim that the corresponding implementation has been completed.

---

## 1. Project purpose

Papermorph is intended to turn a teacher's own lesson material and teaching method into a clear, carefully paced, visually explained lesson.

The target experience is a realistic teacher's whiteboard: mathematical and other educational content is written, drawn, emphasized, retained, and selectively erased in a deliberate sequence. The result is not merely a slide deck or an automatically narrated video.

The teacher remains the educational authority. Papermorph is a production tool that represents the teacher's explanation faithfully; it must not impose a teaching method, silently correct the teacher, invent lesson content, or rearrange the teacher's reasoning.

The current pilot uses mathematics. The platform architecture must be suitable for additional school subjects and grade levels.

## 2. Foundational principles

1. **Teacher authority:** The teacher determines the explanation, content, order, examples, and pedagogical approach.
2. **Source fidelity:** The material supplied for the current lesson is its primary and binding source.
3. **No silent inference:** Unclear handwriting, notation, diagrams, or reasoning must be flagged for the teacher. The system must not guess.
4. **No silent correction:** A possible scientific or mathematical error is reported to the teacher for a decision; it is not silently changed.
5. **Visual improvement without pedagogical alteration:** Layout, spacing, legibility, alignment, and emphasis may be improved only when meaning, content, order, and relationships are preserved.
6. **Teacher-specific methods:** Each teacher has an independent teaching-style profile. Methods from different teachers must not be merged or imposed on one another.
7. **Current-source priority:** The current lesson sheet takes precedence over stored teaching-style preferences. Stored preferences fill only gaps not specified by the current material.
8. **Reversible history:** Sources, decisions, corrections, lesson versions, and generated outputs must be retained with traceable history.
9. **Approval gates:** The teacher reviews and approves the lesson plan before visual production and reviews the resulting lesson before it is accepted.

## 3. End-to-end lesson workflow

Lesson production is a two-stage process.

### Stage A — Content analysis and lesson design

The teacher supplies lesson material. Noor (the assistant) is responsible for:

- Identifying the source files and their versions.
- Extracting text, equations, diagrams, examples, objectives, and teaching sequence.
- Checking extraction accuracy, especially handwritten content and mathematical notation.
- Linking extracted items to their precise original source locations where possible.
- Identifying ambiguities, possible errors, missing context, and uncertain readings.
- Preparing a structured lesson specification and visual storyboard.
- Reviewing the proposed lesson for source fidelity, subject correctness, and presentation quality.
- Presenting uncertainties and proposed decisions to the teacher.

No uncertain content may be silently resolved. No lesson should proceed to visual production until the teacher has reviewed and approved its content and storyboard.

### Stage B — Visual production

Claude Code is responsible for the technical implementation:

- Convert the approved lesson specification into Papermorph scenes.
- Use the shared engine and the relevant subject template.
- Preserve the approved wording, mathematical notation, examples, sequence, and timing intent.
- Implement writing, drawing, emphasis, pauses, persistence, and selective erasure.
- Run automated checks and produce reviewable outputs.

Claude Code must not independently change the teacher's teaching method or lesson content. Any required content or pedagogical change returns to the teacher for approval.

### Division of responsibility

| Responsibility | Owner |
|---|---|
| Source interpretation and lesson analysis | Noor |
| Drafting the structured lesson specification and storyboard | Noor |
| Content, pedagogical, and subject-matter review before production | Noor, with teacher approval |
| Final decisions about teaching method and lesson content | Teacher |
| Technical implementation and engine integration | Claude Code |
| Automated technical and content checks | Build/test pipeline |
| Final visual review and lesson acceptance | Teacher |

## 4. Supported source material

The workflow must support, from the outset:

- Photographs and images of handwritten notes.
- PDF documents.
- Word documents.
- Photographs or scans of textbook pages.
- Text supplied directly in chat or as plain text.
- Other educational file formats when needed.

The extraction workflow is:

1. Preserve the original source.
2. Extract text, equations, diagrams, and structure.
3. Verify the extraction, especially ambiguous handwriting, symbols, superscripts, fractions, and diagram labels.
4. Record uncertainty instead of guessing.
5. Link extracted content to its original source.
6. Prepare the lesson specification and storyboard.
7. Obtain teacher approval before production.

**Copyright and repository rule:** Do not commit copyrighted textbook files, page images, or protected textbook text to this public GitHub repository unless the teacher has confirmed that the material is licensed for that use. Keep private source material in an appropriate private project archive. The repository may contain references and metadata that do not reproduce protected content.

## 5. Platform architecture

Papermorph is intended to become a general educational platform, not a collection of unrelated subject-specific applications.

The approved architectural direction is:

- **Shared core engine:** Manages scenes, timing, animation, rendering, playback, seeking, and common presentation behavior.
- **Subject-specific templates:** Provide the visual and instructional conventions appropriate to each subject.
- **Independent subject knowledge and memory:** Store subject-specific requirements, notation, templates, and constraints separately.
- **Teacher-specific profiles:** Store each teacher's approved preferences and teaching methods independently.
- **Lesson packages:** Keep lesson content and its production data separate from the shared engine.

New subjects and grade levels should be addable without rebuilding the platform's core.

The visual identity of the platform should remain coherent, while each subject may have its own appropriate visual and instructional style. The mathematics whiteboard design in this document is not a requirement that every subject use an identical presentation style.

### Learner adaptation

Presentation should account for:

- Grade and age range.
- The learner's prior knowledge.
- Topic difficulty and degree of abstraction.
- Information density.
- Explanation pace and pause duration.
- Writing and diagram scale.
- Amount of guidance and scaffolding.

Age alone must not be treated as a reliable measure of learner ability.

### Interaction scope

Student-facing interaction is deferred. The current phase focuses on producing a complete, understandable visual explanation. The architecture should not prevent interaction from being added later, but interactive exercises are not a current implementation requirement.

## 6. Visual direction: mathematics whiteboard

### 6.1 Board and camera

- Use a realistic teacher's whiteboard.
- Board surface: deep navy `#101D3B`.
- Include a thin, matte black metallic frame.
- Surface texture should be extremely subtle and clean.
- Do not add old writing, stains, distracting marks, or decorative texture.
- Use soft, even frontal lighting.
- Avoid hotspots, glare, strong reflections, and uneven illumination.
- Keep the camera fixed: no camera movement, zoom, perspective movement, or cinematic reframing.
- Keep the overall board layout stable. Limited reorganization of the writing area is allowed when educationally necessary, without moving the camera.
- Use the available board area efficiently while preserving comfortable margins and clear grouping.

### 6.2 Invisible teacher

The teacher is visually absent.

Do not show:

- A hand or arm.
- A person or teacher silhouette.
- A visible marker or pen.
- A cursor, pointer, or simulated pen tip.
- An eraser or erasing hand.

Writing, drawing, highlighting, and erasing should appear to happen naturally, as if performed by an invisible teacher.

### 6.3 Marker appearance and writing

Use a dry-erase whiteboard marker appearance, not chalk.

Writing should be:

- Naturally hand-written in character, but structured and controlled.
- Clear, stable, and geometrically organized.
- Consistent in size and stroke weight.
- Properly aligned, especially for fractions, equations, and multi-line working.
- Free from jitter, distortion, accidental irregularity, and decorative digital glow or shadows.

Initial experimental stroke widths:

- Main writing: **4 units**.
- Diagrams and geometric strokes: **3 units**.

These are starting values, not immutable final measurements. Test them on the target tablet and adjust only on evidence from legibility and rendering quality.

Arabic text:

- Preferred typeface: **Playpen Sans Arabic**.
- Target weight: **600**.
- Preserve correct Arabic shaping, connected letters, diacritics, and right-to-left direction.
- Reveal complete correctly shaped words or suitable text segments progressively; do not animate Arabic as disconnected individual letters.
- A 24 px minimum Arabic size is an initial legibility target for testing, not a substitute for device review.

Mathematical notation and English content must retain correct left-to-right ordering and mathematical alignment. Fraction bars, numerators, denominators, operators, and parentheses must be rendered accurately.

### 6.4 Unified writing area and layout

- Use one flexible writing area rather than permanently separated Arabic and mathematics panels.
- Arabic is right-to-left; mathematical notation is left-to-right.
- Arabic explanatory text will normally appear above the related mathematical work when that best supports the explanation.
- Place each item according to the actual teaching sequence and spatial relationships.
- New solution lines are written on new lines below previous lines.
- Do not move, morph, or transform a previous solution line into a later one.
- Keep previous work visible when it remains useful to understanding.
- Reorganize only when necessary to preserve legibility and a coherent board layout.

### 6.5 Functional color system

Use only the three approved identity colors for the marker system:

| Color | Hex | Primary meaning |
|---|---|---|
| White | `#F4F4F0` | Main writing, steps, numerals, equations, ordinary diagrams |
| Gold | `#E5C477` | Important results and primary emphasis |
| Cyan | `#42C7E8` | Relationships, mathematical rules, distinctions, and supporting links |

White is dominant. Gold and cyan are used sparingly and consistently.

Color must not be the only carrier of meaning. Position, shape, enclosure, underlining, arrows, and patterns must reinforce distinctions so that meaning remains understandable without color recognition alone.

The board should teach a consistent visual language. Provide a compact **visual key** at the beginning of a lesson or at an appropriate introductory point, explaining the meanings of the colors and recurring marks. Its exact placement and detailed visual composition may be refined during layout implementation, but its function and consistency are required.

### 6.6 Emphasis and annotations

Use emphasis according to the educational function:

- Circles for selected items or results.
- Underlines for important text or values.
- Frames or boxes for key results or rules.
- Arrows for direction, sequence, or relationships.
- Lines and guides where they clarify alignment or correspondence.

Do not use the same emphasis device mechanically for every item. Do not stack multiple emphasis effects without a clear instructional reason.

All circles, arrows, underlines, and frames must be drawn progressively in front of the learner; they must not appear already completed or as instantaneous digital glows. Gold may be used for selected primary emphasis.

### 6.7 Timing, motion, and pauses

- Motion must have a clear instructional purpose.
- Use a balanced level of movement: engaging but not distracting.
- Writing and diagrams should appear progressively.
- Pauses should vary according to the importance and difficulty of the content: short, medium, and longer pauses for significant concepts or results.
- Avoid unnecessary waiting or decorative animation.
- Timing should follow the content and the teacher's approved explanation, not a universal fixed duration.
- The current mathematics pilot question has a maximum target duration of **four minutes**. This is a pilot-specific limit, not a universal limit for future lessons.
- The engine should use a consistent, deterministic scene-time model so that pause, resume, replay, and seeking reproduce the same visual state.

### 6.8 Diagrams and mathematical shapes

Use a hybrid visual treatment:

- Mathematical shapes and diagrams must be geometrically accurate and regular.
- Their strokes may retain the appearance of a whiteboard marker.
- Handwritten explanatory notes may look natural but remain structured.
- Accuracy must never be sacrificed for a hand-drawn appearance.

For fraction bars and similar diagrams, build progressively:

1. Draw the outline.
2. Draw the internal divisions.
3. Apply the shading progressively.
4. Pause briefly so the learner can inspect the completed diagram.

Positive and subtracted quantities must be distinguishable through both pattern and the visible mathematical operator, not color alone.

### 6.9 Fraction shading

Approved starting treatment:

- Positive terms: progressive marker-stroke shading with clear, relatively dense coverage.
- Subtracted terms: lighter hatching, using a contrasting hatch direction where practical.
- Keep the minus sign clearly visible.
- If hatching harms legibility, use the clearest reliable treatment instead.
- Test both treatments on the target device before finalizing their density and stroke behavior.

### 6.10 Selective erasure and board continuity

- Use realistic selective erasure of explicitly designated regions only.
- Do not show an eraser, hand, or erasing tool.
- Erasing should be short, clean, and localized.
- Do not leave residue, flicker, visual noise, or damage to retained content.
- Do not erase content merely because a scene has ended.
- Preserve information needed for later reasoning.
- Erase temporary working details only after their instructional purpose is complete.
- Do not clear the entire board between scenes.
- The storyboard must identify what remains and what is erased at each transition.
- Previously written solution lines must not be moved to make room for new lines.

## 7. Audio and output format

- The current production is silent: no narration, text-to-speech, music, or sound effects.
- Keep lesson content and audio concerns separated so the teacher can add their own voice recording in a future phase.
- Deliver a self-contained web lesson that can run without an internet connection.
- Do not rely on a CDN or remote service at runtime.
- Retain the editable project/source files as well as the standalone offline web output.
- A video-only export is not a substitute for the web lesson experience. Any additional export format must preserve the approved lesson and should not be treated as the only deliverable.

## 8. Quality assurance and acceptance

Every lesson must pass three required reviews before acceptance.

### Review 1 — Fidelity to the teacher and source

Verify that:

- All approved content is present.
- No content has been invented or silently omitted.
- The order and relationships of the teacher's steps are preserved.
- Wording, examples, and notation match the approved lesson specification.
- Every uncertain extraction has been resolved by the teacher or explicitly excluded with approval.

### Review 2 — Subject-matter correctness

Verify mathematical and subject-specific correctness, including notation, calculations, diagrams, and relationships.

Potential errors or ambiguities must be presented to the teacher. The system must not silently correct the teacher's method or content.

### Review 3 — Visual and instructional quality

Verify:

- Text and equations are legible.
- Arabic shaping and direction are correct.
- Mathematical layout and fraction alignment are accurate.
- Contrast and color meanings are consistent.
- Writing, drawing, emphasis, and erasure are clear.
- Timing and pauses support comprehension.
- No content is clipped, obscured, or unintentionally erased.
- The lesson works as a coherent explanation.

### Automated and human testing

Use both:

- Automated tests for lesson structure, required content, notation constraints, timing, scene behavior, offline packaging, and regressions.
- Human visual review of the rendered lesson before acceptance.

The HONOR Pad 10 is the reference device for compatibility and legibility testing. Test actual playback on the device, including text size, diagrams, performance, and offline operation. Do not claim device compatibility until this testing has been completed.

No lesson is accepted solely because automated tests pass.

## 9. Project memory, archive, and version history

Papermorph must maintain both a **project memory** and a **project archive**. They are related but distinct.

### Project memory

Stores structured, retrievable knowledge such as:

- Approved platform decisions.
- Subject-specific rules and templates.
- Teacher-specific teaching-style profiles.
- Lesson design decisions and teacher feedback.
- Known constraints and technical findings.
- Links between sources, extracted content, storyboards, and outputs.

### Project archive

Retains the actual artifacts, including:

1. Original teacher-provided sources.
2. Extracted text, equations, and diagrams.
3. Teacher decisions, comments, and corrections.
4. Independent teaching-style profiles.
5. Every version of lesson specifications and storyboards.
6. Designs, images, and visual assets.
7. Lesson packages, scenes, source code, and generated outputs.
8. Automated test results and human review reports.
9. Previous versions and a history of changes and their reasons.

### Versioning rules

- A new version must not silently replace an earlier version.
- Do not silently delete information, files, references, or relationships.
- Record the date, author or responsible role, reason, and scope of each change.
- Preserve traceability from generated lesson elements back to their approved source and storyboard where applicable.
- Make it possible to inspect and restore an earlier version.
- Distinguish approved decisions from proposals, experiments, and unverified technical assumptions.

## 10. Editing and change management

The teacher should be able to request a change to an individual scene without unnecessarily rebuilding the entire lesson.

For a scene-level change:

- Identify the affected scene and its dependencies.
- Preserve unaffected scenes and approved assets.
- Produce a new version rather than overwriting the prior one.
- Record exactly what changed and why.
- Check that the change has not broken continuity, timing, retained board content, or later scenes.
- Allow comparison with and restoration of the previous version.

A change that affects shared engine behavior or other lessons must be identified as a broader change and tested for regressions.

No commit, push, merge, deployment, or destructive repository operation should be performed without the teacher's explicit authorization.

## 11. Current mathematics pilot

### Lesson context

- Subject: Mathematics.
- Level: Iraqi second intermediate.
- Reference textbook: Iraqi Ministry of Education mathematics textbook, revised sixth edition, 1446 AH / 2024.
- Pilot topic: **1-1 — Ordering Operations on Rational Numbers**.
- The lesson source supplied by the teacher is authoritative. Do not reconstruct textbook wording from memory.
- The four-scene sequence below is an approved instructional storyboard concept; it is not represented as a verbatim quotation from the textbook.
- Arabic is used for conceptual explanation and guidance, right-to-left.
- Mathematical expressions and solution steps are presented left-to-right in English notation.
- Do not add an Arabic translation below every mathematical solution line.
- No audio.
- Maximum target duration for this pilot question: four minutes.

### Teacher-approved common-denominator method

Use successive common division (the ladder method), not separate prime factorization of each denominator.

The approved ladder is:

```text
2 | 3  4  6
2 | 3  2  3
3 | 3  1  3
  | 1  1  1
```

Therefore:

`LCM = 2 × 2 × 3 = 12`

Important explanation constraints:

- The ladder's denominator order (3, 4, 6) is only for displaying the ladder in ascending order. It does not reorder the original expression, whose denominators are 6, 4, 3.
- When dividing by 2, the 3 remains unchanged. Do not say that 2 is a common divisor of all three denominators.
- Prefer the accurate explanation: “Divide by a suitable number that divides some of the denominators.”
- Do not add alternative solution methods or unapproved examples.
- Use the Unicode minus sign `−` (U+2212) consistently in displayed mathematical expressions.

Approved expression:

`5/6 + 3/4 − 2/3`

Approved solution sequence:

```text
5/6 + 3/4 − 2/3
= 10/12 + 9/12 − 8/12
= (10 + 9 − 8)/12
= 19/12 − 8/12
= 11/12
```

### Approved four-scene storyboard

#### Scene 1 — Why Do We Need a Common Denominator?

- Show `5/6 + 3/4 − 2/3`.
- Identify denominators 6, 4, and 3.
- Use equal-length bars divided into sixths, fourths, and thirds.
- Distinguish positive terms from the subtracted term using pattern and the visible minus sign.
- Do not reveal 12 or the LCM in this scene.
- End with `LCM = ?`.

#### Scene 2 — Successive Division

- Write the approved ladder exactly as shown above.
- Explain that 3, 4, 6 is the display order in the ladder and does not change the expression's original order, 6, 4, 3.
- Show that a number not divisible by the selected divisor remains unchanged.
- End with `LCM = 2 × 2 × 3 = 12`.
- Do not add a horizontal line to the ladder.

#### Scene 3 — Equivalent Fractions

Reveal the conversions in sequence:

`5/6 × 2/2 = 10/12`

`3/4 × 3/3 = 9/12`

`2/3 × 4/4 = 8/12`

- Use the bars to show finer subdivisions while preserving the same shaded length.
- Then show `10/12 + 9/12 − 8/12`.

#### Scene 4 — Addition and Subtraction

Show the approved sequence:

```text
10/12 + 9/12 − 8/12
= (10 + 9 − 8)/12
= 19/12 − 8/12
= 11/12
```

- Emphasize the first operation.
- Draw an arrow showing the left-to-right evaluation direction.
- Enclose the final answer.

## 12. Technical implementation constraints and verification

The project has previously been audited against the upstream Papermorph engine. Historical audit observations must be rechecked against the actual implementation before coding decisions are made; they are not a substitute for a current audit.

Known areas that require implementation and testing include:

- Selective region erasure and retained-board state across scenes.
- Deterministic replay, pause, resume, and seeking.
- Correct rendering of all required mathematical glyphs, including parentheses.
- Progressive Arabic text reveal without breaking shaping.
- Offline bundling of all required fonts, libraries, and assets.
- HONOR Pad 10 performance and legibility.
- Scene continuity and preservation of board content.
- Export integrity and source editability.

Do not assume a capability exists merely because it is specified here. If the current engine lacks a required capability, document the gap and propose an implementation plan before changing the engine.

Upstream licensing must be respected. Retain required license and attribution notices for any vendored upstream code or dependencies. The previously audited upstream Papermorph project is MIT-licensed and its vendored MathJax component was identified as Apache-2.0; verify the exact versions and notices in the checked-out source before redistribution.

## 13. Approval and implementation boundaries

This document is the consolidated approved design and workflow baseline.

It does **not** itself authorize:

- Replacing or rewriting the existing Papermorph engine.
- Changing the current application runtime or user interface.
- Starting implementation before the current code and specification have been reconciled.
- Adding unapproved lesson content or changing the teacher's method.
- Uploading copyrighted source material to the public repository.
- Committing, pushing, merging, or deploying additional changes beyond the specifically authorized documentation action.

Before implementation, Claude Code should:

1. Read this document and the existing project documentation and code.
2. Identify conflicts, omissions, and technical gaps.
3. Distinguish approved requirements from implementation proposals.
4. Produce a traceable implementation plan.
5. Preserve existing working behavior unless a specific approved change requires otherwise.
6. Report the planned file changes and tests before making broader code changes.

---

## 14. Decision status summary

| Area | Status |
|---|---|
| Teacher authority and source priority | Approved |
| Two-stage lesson workflow | Approved |
| Noor / Claude Code / teacher responsibilities | Approved |
| Supported source formats and extraction workflow | Approved |
| Shared engine + subject templates + subject memory | Approved |
| Teacher-specific profiles | Approved |
| Learner adaptation principles | Approved |
| Mathematics whiteboard visual direction | Approved |
| Invisible teacher; no hand, marker, cursor, or eraser | Approved |
| Marker style, typography, and initial stroke widths | Approved; values require device testing |
| Three-color functional system and visual key | Approved |
| Progressive writing, diagrams, annotations, and selective erasure | Approved |
| Content-based timing and deterministic playback | Approved; validate in implementation |
| Silent production with future teacher-voice option | Approved |
| Offline standalone web output and editable source | Approved |
| Automated tests plus human visual review | Approved |
| HONOR Pad 10 as reference test device | Approved |
| Project memory, archive, and non-destructive version history | Approved |
| Scene-level editing and change traceability | Approved |
| Four-scene mathematics pilot storyboard and worked example | Approved |
| Four-minute maximum for the current pilot question | Approved; pilot-specific only |
| Technical capabilities and device performance | Must be verified in implementation |

**Final rule:** When in doubt, preserve the teacher's source and method, stop at uncertainty, and ask the teacher. Visual polish is never a justification for changing educational meaning.
