---
name: adhd-field-guide
description: Generates a beautifully-typeset, ADHD-friendly HTML field guide for substantial explanations of a code repository, library, system architecture, framework, or complex technical topic. Use when the user explicitly wants a reusable field guide, visual or structured explainer, onboarding artifact, or reference material to re-read, especially with ADHD, visual-learning, retention, or diagram signals. Do not trigger for quick one-off explanations, basic follow-up questions, or requests for a chat answer; answer those directly in chat. In a side conversation, create HTML only when the user explicitly requests a field guide, file, or artifact after the side-conversation boundary. Output is a single self-contained HTML file with editorial typography, color-coded concepts, inline SVG diagrams, a TL;DR callout, a decision grid, hands-on next steps, and a glossary.
---

# ADHD Field Guide

Produces a single self-contained HTML field guide that explains a complex topic in a way someone with ADHD can actually retain — color-coded concepts, inline diagrams, scannable structure, reference-quality so it can be re-read.

This skill is for *explaining* and *teaching*, not for documentation that needs to enumerate every detail. The goal is the reader walking away with a working mental model and concrete next steps, not exhaustive reference coverage.

## When to use this skill

**Trigger on:**
- "write a field guide for this repo / codebase / library / framework / system"
- A substantial "walk me through," "onboard me," or "give me a tour" request that calls for reusable reference material
- Any explicit ADHD / visual learner / retention signals
- User asks for a "report", "guide", "explainer", "primer" on a technical topic
- User wants reference material to re-read later

**Don't use for:**
- Quick one-off or basic questions ("what does this function do?", "why use a queue?"); answer directly in chat
- A follow-up question within an active discussion unless the user explicitly asks to turn it into a guide
- A side conversation unless the user explicitly requests a field guide, file, or artifact after the side-conversation boundary
- Pure reference docs where every detail matters
- Linear tutorials where steps need to be followed in order (a regular markdown checklist is better)
- When the user explicitly wants a markdown file or chat answer

## Artifact boundary

- Treat artifact intent as part of the trigger. A broad word such as "explain" does not by itself require HTML.
- In a side conversation, do not inherit permission or intent to create an artifact from the parent conversation. Require an explicit request made after the boundary.
- When the scope is ambiguous, answer in chat first and offer a field guide instead of generating one automatically.

## The format, in one sentence

A long-form HTML page with: a cover and TL;DR insight, 4–6 numbered chapters each color-coded by concept, one primary diagram per chapter (second only if it adds a comparison), a decision grid, a hands-on learning path, and a quick-reference glossary.

## Process

### 1. Understand what you're explaining

Before writing anything, gather context. For a code repo:

- Read the `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`, and any `ARCHITECTURE.md` or `CONTRIBUTING.md`.
- Look at the directory structure (top two levels).
- Find the main entry points (`src/main.*`, `cmd/*/main.go`, `bin/*`, `app.py`, etc.).
- Skim 2–3 key source files to understand the actual abstractions used.
- Note dependencies — they reveal architectural choices.

For a library or framework, prioritize:
- The "Getting Started" / "Concepts" sections of official docs
- The shape of the public API
- One or two example apps if available

For a system or topic explanation (no repo), use the conversation history and any provided sources.

**Do not skip this step.** A pretty file with shallow content is worse than a plain markdown answer with deep content.

### 2. Identify 4–6 core concepts

Pick the smallest number of concepts that, together, form a complete mental model. Each concept becomes one chapter. Each gets its own color.

Good concept sets are *orthogonal* — they describe different dimensions, not overlapping pieces. For a web framework: "the request lifecycle", "the routing layer", "the data model", "middleware", "the templating system" — five orthogonal pieces. Bad: "controllers, routes, request handlers, URL patterns" — these are all the same concept under different names.

Aim for 4 if the topic is small, 6 if it's substantial. Going past 6 means either splitting into multiple guides or being more ruthless about what's core.

Pick **one meaning** for each chapter's key word. If a term is overloaded in the domain, the chapter teaches one sense. Put the other sense in a later chapter or the glossary — never both in the same chapter.

### 3. Decide the "if you remember nothing else" insight

This is the most important sentence in the whole document. It's the one big idea that, if the reader internalizes nothing else, still leaves them better off. Spend real thought here. It should not be a summary — it should be an *insight*, the thing you wish someone had told you before you started learning the topic.

Examples of good "remember nothing else" insights:
- For Kubernetes: *"Everything is a controller watching for differences between desired state and actual state, then acting to close the gap."*
- For React: *"State changes trigger re-renders; the rest of the API is just managing when and what re-renders."*
- For a complex internal codebase: *"All requests flow through the X layer before hitting any business logic — if you understand X, you understand 80% of the system."*

### 4. Build the HTML file

Read `assets/template.html` and use it as the structural and stylistic base. The template contains:
- All CSS (don't modify the design tokens; the aesthetic is the point)
- Comments marking each section type with example structure
- The full set of concept colors as CSS variables (`--c-1` through `--c-6`)

Read `references/writing-voice.md` and `references/adhd-learning.md` **before writing any chapter**. Voice spec: dense stacked prose is the failure mode; bullet prose plus one worked example is the target. Encoding spec: chunk, repeat the punchline, dual-code, retrieve.

Do not modify the CSS or design tokens. The visual style is the skill's value proposition.

Write a fresh HTML file (don't try to find-and-replace into the template). Follow the template's patterns for:
- Cover (eyebrow + title with italic accent on one word + subtitle + meta line)
- TL;DR box (the "remember nothing else" insight)
- Chapter sections (numbered, color-coded): short lede, then bullets, then one worked example, then the diagram, then a one-line Check callout
- Pull quotes (italic, accent-bordered, sparingly — one per 2-3 chapters at most)
- Decision grid table
- Hands-on projects (numbered, ordered shortest-to-longest)
- Glossary (dark-background, two-column)

Each chapter body:

1. **Lede** (`<p class="lede">`): 1–2 sentences. Name the punchline. Reuse the TL;DR wording when this chapter *is* that insight; otherwise one sentence that names *this* concept’s punchline.
2. **Optional drop-cap sentence**: one idea. Then bullets. No stacked paragraphs that mix two concepts.
3. **Worked example**: prefer the same input(s) run through two paths (feature off vs on, before vs after). A comparison table or two-column diagram beats a second unrelated example.
4. **Check** callout: one recall question (`<span class="k">Check</span>`). Not a recap.
5. **Stop** when the example has shown the punchline.

### 5. Draw the diagrams

Each chapter gets **one primary** inline SVG diagram. A **second** diagram is allowed only if it adds a comparison (off vs on, before vs after, two paths). Do not add a second diagram that restates the first. Read `references/diagram-patterns.md` for the standard patterns (flow, sequence, hub-and-spoke, stack, hierarchy, before/after, quadrant) with copy-paste-ready SVG code calibrated for the dark theme.

Diagrams should be:
- **Simple**. 5-8 visual elements maximum. Add a second diagram before adding a 9th element to one — and only if that second diagram is a comparison.
- **Labeled**. Every box and arrow has a label **on the diagram**. No distant legend (spatial contiguity).
- **In the chapter's color**. One concept = one color. `--c-N` on the TOC dot, heading, drop cap, and diagram stroke. Never rainbow a chapter. Do not invent extra highlight colors.
- **Captioned**. A monospace caption above each diagram (`FIG. 0X — DESCRIPTION`).
- **Theme-coherent**. Don't set explicit `fill` on body `<text>` elements — the CSS handles text color via `var(--ink)`. Setting a dark fill will make text invisible. Use the `label-dim` and `label-italic` classes for secondary text. Box fills use `#16181b` (primary surfaces) and `#1c1f23` (elevated). See the patterns reference for the full color discipline.

If a topic genuinely doesn't need a diagram for one chapter, replace it with a small code block or a callout instead. Never include a diagram that doesn't add information.

### 6. Write the hands-on path

End with 4–6 concrete projects ordered shortest-to-longest. Each project:
- Has a concept tag (which chapter it reinforces)
- Has a time estimate ("~30 min", "~2 hours", "weekend")
- Has a one-paragraph description
- Has a concrete deliverable (a file, a working endpoint, a passing test)

The path should be *achievable*. If the first project takes more than an hour, it's the wrong first project. **Project 1 re-walks the worked example** (same input, the reader does it). That is retrieval after encoding. Later projects get longer.

### 7. Write the glossary

8–12 terms, each with a one-line definition. Include the project's jargon and acronyms. Reuse the chapter punchline wording where a term *is* that punchline — do not invent a second definition. Optional mnemonic only for a pair of terms that are easy to mix up. The glossary is for reference scans during re-reading; it should not introduce new concepts.

## Voice and tone

- Direct and confident, not hedgy. "X does Y" not "X can sometimes be used to do Y."
- Conversational where it helps; precise where it matters.
- Use *italics* for emphasis sparingly. Use **bold** for the term being defined in a sentence.
- Pull quotes are for landing big ideas, not decoration. One per few chapters max.
- Drop the disclaimers and "as we'll see" / "as discussed earlier" connective tissue. The reader can scroll.

**v2 writing rules — follow these for every chapter:**

1. Bullet prose by default. Short lede (1–2 sentences), then bullets. One idea per bullet. No stacked paragraphs that mix two concepts.
2. Every chapter has one worked example. Prefer the same input(s) run through two paths (feature off vs on, before vs after). A comparison table or two-column diagram beats a second unrelated example.
3. Do not overload a word. If “cache” means the lookup in front of the worker, do not also explain “cache” as HTTP `Cache-Control` in the same chapter.
4. Name the punchline in the lede. Then show it. Then stop.
5. Keep the existing structure: cover, TL;DR insight (not a summary), 4–6 chapters, one primary diagram per chapter (second diagram only if it adds a comparison), decision grid, hands-on path, glossary.
6. Keep the existing aesthetic: do not modify CSS/design tokens.

**ADHD encoding — also follow these:**

- Repeat the punchline in three places (TL;DR, chapter lede, glossary), same wording.
- One concept = one color everywhere. Labels on the diagram, not in a legend.
- End every chapter with a one-line **Check** callout (retrieval, not a recap).
- First hands-on project re-walks the worked example.
- Mnemonic only for a confusing jargon pair in the glossary — never a cute acronym per chapter.

See `references/writing-voice.md` for a before/after of dense paragraph vs bullet+example. See `references/adhd-learning.md` for the encoding/retrieval rules.

## Aesthetic

The output is **dark mode by default** — near-black background, warm off-white text, a single amber accent, and concept colors limited to chapter dots / drop caps / diagram strokes. This is intentional and not user-customizable through the skill. If the user explicitly asks for a light version, fork the template; don't try to override colors mid-generation. The whole value of the skill is consistent output across many guides so they form a re-readable series.

## Output

Save the final HTML file to the current working directory with a descriptive filename like `<topic-slug>-field-guide.html`. If `/mnt/user-data/outputs/` exists, also copy it there. Use the `present_files` tool if available.

The file must be self-contained — no external assets except Google Fonts (which the template handles via `<link>`). The reader should be able to save it locally and open it offline successfully (fonts will fallback gracefully).

## Common mistakes to avoid

- **Generating shallow content with the template's beautiful styling.** A pretty empty file is worse than a plain useful one. Do the research in step 1.
- **Too many chapters.** More than 6 means the structure is wrong. Consolidate.
- **Stacked paragraphs that mix two concepts.** That is the old voice. Split into bullets. One idea each.
- **No worked example.** Every chapter needs one. Prefer the same input(s) through two paths.
- **Overloading a word.** One meaning per chapter. Do not teach two senses of “cache” (or any key term) in the same chapter.
- **Diagrams that just repeat what the text says.** A diagram should add structure or relationships the text can't easily convey. Labels live on the boxes, not in a distant legend.
- **A second diagram that is not a comparison.** One primary diagram. Second only if it adds off vs on / before vs after / two paths.
- **Rainbow color.** One concept = one `--c-N`. Do not invent extra highlight colors.
- **Skipping the Check.** End every chapter with one recall question. A recap paragraph is not retrieval.
- **Paraphrasing the punchline into a new claim.** TL;DR, lede, and glossary should repeat the same wording.
- **Skipping the "remember nothing else" insight or making it a summary.** It's an insight, not a recap.
- **Hands-on projects that aren't actually achievable.** "Reimplement Redis from scratch" is not a hands-on project. "Add a `GET` endpoint that returns a hardcoded value" is. Project 1 must re-walk the worked example.
- **Modifying the CSS or fonts.** The design tokens are dialed in. Don't add purple gradients.
- **Forgetting the glossary.** ADHD readers re-scan for terms; the glossary is the landing pad.

## Files in this skill

- `SKILL.md` — this file
- `assets/template.html` — the base HTML scaffold with all CSS and structural examples. Read this before writing the output file.
- `references/diagram-patterns.md` — copy-paste-ready SVG patterns for the standard diagram types. Read when you reach step 5.
- `references/writing-voice.md` — before/after of the v2 voice (bullet prose + one worked example). Read before writing chapters.
- `references/adhd-learning.md` — encoding and retrieval rules (chunk, color, dual code, repeat, retrieve). Read before writing chapters.
