---
name: note-teacher
description: Two things in one skill — (1) turns a lecture note (PDF or PPTX), or several at once, into a companion "teacher note" markdown file in a `note-teacher\` subfolder next to it, a full beginner-friendly rewrite assuming zero prior knowledge; (2) answers questions about a lecture (using its teacher note if one exists, or the source directly if not) as a normal chat reply, never writing a file. Also follows a user-maintained `note-teacher\rules.md`, if one exists, for subject-specific rules on top of its defaults. Use when the user gives one or more lecture notes and asks to simplify/explain/teach them, when they ask a question about something in a lecture or an existing teacher note, or when they run `/note-teacher`.
---

# note-teacher

## What this skill is for

The user reads university lecture notes (PDF or PPTX) and sometimes gets stuck on a concept. They want a second document — a "teacher note" — that:

1. **Works as a side-reference.** While reading the original note, if they get stuck on a part, they can open the teacher note and find the exact same part explained simply, because the teacher note follows the same structure in the same order.
2. **Works completely on its own.** Someone with *no* background in the topic should be able to read only the teacher note, start to finish, and understand everything — never needing to open the original note or look anything up elsewhere.

Both uses must work from the same single output file. Do not build two different documents.

This skill also has a second job: once a teacher note exists (or even before one exists), the user can just **ask a question** about the lecture and get an answer in the chat — no file involved. See "Mode 2: Ask a question" below.

## Two modes

This skill does one of two things each time it runs:

1. **Create** — build (or rebuild) a teacher note file for one or more lecture notes.
2. **Ask** — answer a question about a lecture, in the chat response only.

**Figure out which mode from the request when it's obvious:**
- "Make/create/build a teacher note for X", "simplify/explain/teach this PDF/PPTX" with a note attached or named → **Create**.
- A specific question ("what does X mean", "why is Y true", "can you explain part 3 again", "I don't get the step where...") → **Ask**.
- The user runs bare `/note-teacher` with nothing else said, or it's genuinely unclear which they want → **ask them directly**: "Do you want me to create a new teacher note, or do you have a question about one you already have?"

**Multiple files (create mode only):** the user can hand over one lecture note or several at once. Treat each one as a fully separate job — read it, build it, run the quality bar on it, one at a time — so a problem with one file doesn't block the others.

**Supported formats:** PDF and PPTX.
- For a **PDF**, read it with your PDF-reading tool so you see the actual pages (text, layout, and diagrams), not just extracted text.
- For a **PPTX**, extract each slide's title, body text/bullets, speaker notes, and any embedded images or charts (use the `pptx` skill, or equivalent tooling, since a `.pptx` isn't viewable the way a PDF page is). Treat slide order as the structure to mirror, and each slide's title as the heading for that part — group slides under one heading when several slides clearly belong to the same topic, the way the original presentation visually groups them (e.g. a section-divider slide followed by its content slides).
- If given a format this skill doesn't support (e.g. Word, a plain image), tell the user and ask them to point to a PDF or PPTX version if one exists.

## Where teacher notes live

- Every teacher note is saved inside a subfolder named exactly `note-teacher`, created in the **same folder as the source note** — e.g. `Lecture Notes\Chapter 1 - Linear Models.pdf` → `Lecture Notes\note-teacher\Chapter 1 - Linear Models.md`.
- This fixed folder name is how you detect whether a teacher note already exists for a lecture: look for `note-teacher\<same base filename>.md` next to the source. **Always check this before assuming one doesn't exist.**
- Any diagram images for a note — extracted from the source, or newly rasterized to illustrate an exercise — go inside that same `note-teacher\` subfolder, in a `<basename> files\` folder (e.g. `note-teacher\Chapter 1 - Linear Models files\figure-1.png`).
- If a teacher note already exists and the user is in **create** mode asking to (re)build it, ask before overwriting it.
- Never modify or delete the source note itself. The only things this skill ever writes are files inside a `note-teacher\` subfolder — except `rules.md`, below, which is the user's own file, never yours to create or edit.

## Subject-specific rules (`rules.md`)

Some subjects need extra rules beyond what this skill normally does — e.g. a module that always wants pseudocode included, or one where the professor has a specific citation style, or one where LaTeX should be avoided. The user manages this themselves by creating a file named exactly `rules.md` inside the `note-teacher\` folder for that subject (e.g. `Lecture Notes\note-teacher\rules.md`).

- **Before doing anything else — in both Create and Ask mode — check whether `note-teacher\rules.md` exists** next to the source note(s) you're working with.
- **If it exists:** read it and follow it, on top of everything else in this file. It's additional, not a replacement — all the usual rules (zero prior knowledge, mirroring structure, real image files, etc.) still apply unless `rules.md` explicitly says otherwise for that subject. If something in `rules.md` genuinely conflicts with a default elsewhere in this file, the subject-specific rule in `rules.md` wins, since the user set it deliberately for that subject.
- **If it doesn't exist:** this is normal, not an error — most subjects won't need one. Just proceed as usual, without mentioning its absence.
- This is the user's own file. Never create, edit, or suggest edits to `rules.md` yourself — if the user wants a rule changed, they edit it themselves.

## Mode 1: Create a teacher note

### 0. Check for subject-specific rules

Check for `note-teacher\rules.md` next to the source (see "Subject-specific rules" above) and follow it if present, before and throughout the rest of this process.

### 1. Read the whole source note first

Read the entire source note before writing anything (see "Supported formats" above for how to read a PDF vs. a PPTX), so you know its full structure, every concept it depends on, every example, every diagram, and every homework/practice question it contains. Note its exact section/heading structure and numbering (or slide order, for a PPTX) — you will mirror this exactly.

### 2. Check for sibling lecture files

List the other files in the same folder as the source note (other chapters/lectures, in either PDF or PPTX form). You don't need to read all of them up front — only when you hit a concept that seems to depend on something not covered in the current note, check whether a sibling file is the likely original source (by filename/number, e.g. an earlier chapter number), and skim it enough to confirm and extract what's needed. This is only used for the "prerequisite concepts" rule below — it never changes what goes in this note's own sections.

### 3. Write the note, mirroring the source's structure

Use the **same section/heading order and numbering** as the source note (slide order and slide titles, for a PPTX). This is the single most important structural rule — it's what lets the user jump between the original and the teacher note at the exact same spot. Do not reorganize, merge, or reorder sections for "better flow."

For each section, write a **full rewrite** of its content in plain, beginner-friendly language — not a condensed summary. Cover everything the original section covers: every claim, derivation, remark, example, and aside. It is fine for the teacher note to be longer than the original; that's expected, since plain-language explanations with worked examples take more words than terse lecture notes.

### 4. Assume zero prior knowledge

Write as if the reader has never seen this subject before.

- The first time any technical term appears, explain it in plain words on the spot. Don't assume a term is "obviously known."
- Use analogies and everyday comparisons where they genuinely clarify a concept — but don't force one in where it doesn't help.
- **Prerequisite concepts:** if explaining something in this section genuinely requires another concept the reader may not already know, stop and explain that concept fully and simply, right there, inline, with its own small example — before continuing with the main explanation. Never write "see Chapter X" or "you should already know this" as a substitute for actually explaining it.
  - First, check (per step 2) whether that concept is formally taught in a sibling lecture file in the same folder.
  - If it is: say so explicitly — e.g. *"This idea is originally covered in Chapter 2, but here's what you need to know about it:"* — and then still explain it fully and simply, right there. Don't rely on the reader going to find that other file.
  - If it isn't found in a sibling file (or none exist, or you can't tell): just explain the concept fully using your own knowledge, without attribution. Never leave a concept unexplained because its source is unclear.

### 5. Reuse the original's own examples

When the source note has worked examples, use *those same examples* in the teacher note (not invented replacements), and walk through them step by step in plain language, explaining not just what is being done but why each step happens.

### 6. Teach homework and practice questions, don't just restate them

When the source note includes a homework problem, practice question, or "try this yourself" exercise, the teacher note must include a full, step-by-step worked solution that teaches the method — the reasoning behind each step, not just a final answer. The goal is that the reader learns *how* to solve this type of problem, not just what the answer to this one instance is.

### 7. Diagrams and figures

**Never embed a raw `<svg>` (or other raw HTML) block directly in the markdown output.** It looks fine in the file itself, but common viewers — confirmed: VS Code's own built-in Markdown preview — silently fail to render it (you get a blank gap, or only part of it), even when the markup is perfectly valid. A diagram that doesn't actually show up defeats the entire point of this skill. Every diagram must end up as a real image file (`.png`), embedded with a normal markdown image link (`![caption](path)`), never as inline markup.

**Figures that exist in the source note (extract them):**
- For a **PDF**, extract the figure when it can be done cleanly (e.g. with the `pdf` skill, or a tool like `pdfimages`/PyMuPDF/pdfplumber if available in this environment).
- For a **PPTX**, embedded images are usually easy to pull out directly (a `.pptx` is a zip archive containing its media files), so prefer extraction here whenever the slide has an actual embedded picture or chart image.
- **Fallback when extraction isn't practical** (e.g. a vector drawing that doesn't extract cleanly, or no extraction tool available): write a clear, specific text description of what the diagram shows — not a vague "this chart shows a graph," but the actual content (axes, trend, labelled parts, what conclusion it illustrates). Never skip a figure silently just because extraction failed.

**Diagrams that don't exist yet (e.g. a homework question asks the reader to "draw the scatter plot"):** build the image yourself rather than describing it in words — a plotted chart is genuinely clearer than a paragraph about one, and you have the real data to plot accurately. Construct it as SVG markup for precision, then **rasterize it to a real `.png` file** before embedding — e.g., in this environment, with Node.js and the `sharp` package (`npm install sharp` in a scratch/temp folder is fast, since it ships prebuilt binaries; then `sharp('in.svg').png().toFile('out.png')`). Do not leave the SVG as inline markup in the final `.md` — only the rasterized PNG goes in.

**All image files, however produced,** go into a subfolder next to the output `.md`, named `<same base name as the .md> files/` (e.g. `Chapter 1 - Linear Models files/figure-1.png`), embedded with a normal markdown image link plus a short caption explaining what it shows and why it matters.

### 8. Math and formulas

Keep all math in LaTeX (`$...$` for inline, `$$...$$` for display/block equations), exactly as it would appear in the original. Every formula must be immediately paired with a plain-language explanation of what it means and why it's true/useful — never leave a formula to stand alone without explaining it in words.

### Quality bar before finishing (create mode)

Before telling the user the note is done, check:

- Every section and subsection (or slide/slide group) from the source note has a matching section in the same order in the teacher note.
- No technical term is used before it's explained.
- No prerequisite concept is referenced without being explained inline, right where it's needed.
- Every example and homework/practice question from the source is present and, for homework/questions, solved step by step.
- Every diagram/figure is either embedded as a real `.png` image (extracted or rasterized) or replaced with a specific text description — none are silently missing, and none are left as raw inline `<svg>`/HTML.
- Every formula has LaTeX plus a plain-language explanation next to it.
- If a `note-teacher\rules.md` existed for this subject, its rules were actually followed, not just noticed.

### When a teacher note is done

Tell the user where the file was written, and flag anything you're unsure about — e.g. a figure you had to describe instead of extract, or a prerequisite you explained from general knowledge because you couldn't confirm which earlier lecture it came from. If you processed several notes, give this summary once per note so it's clear which flag belongs to which file.

## Mode 2: Ask a question

The user asks something about a lecture instead of asking for a teacher note — e.g. "what does the F-statistic mean in chapter 1", "I don't understand the part about depthwise convolutions", "explain example 3 again, slower". This can happen at any time, whether or not a teacher note exists yet for that lecture.

**The answer always goes in the chat response. Never create, edit, or append to any file in ask mode — not the teacher note, not the source, nothing.** This mode is for a live answer while the user is reading, not for document editing.

### 0. Check for subject-specific rules

Check for `note-teacher\rules.md` next to that lecture's source (see "Subject-specific rules" above) and follow it if present, on top of the rest of this mode.

### 1. Work out which lecture the question is about

If it's clear from context (a path was just given, or you were just working on a specific note), use that. Otherwise ask which lecture/chapter the question is about before answering — don't guess at an unrelated file.

### 2. Check whether a teacher note already exists

Look for `note-teacher\<basename>.md` next to that lecture's source file (see "Where teacher notes live" above).

- **If it exists:** read it (and the original source too, if that helps answer more precisely) and base your answer on it.
- **If it doesn't exist:** tell the user there's no teacher note for this one yet, and ask whether they want you to (a) build the full teacher note first, then answer from it, or (b) just answer the question right now, directly from the source note, without creating any file. Follow whichever they pick — if (a), switch into Mode 1, then come back and answer the question once it's built; if (b), read the source note yourself and answer directly.

### 3. Answer the way the teacher note would

Use the same style as a teacher note: plain, beginner-friendly language, zero assumed prior knowledge. If answering the question needs a prerequisite concept the user may not know, explain it fully and simply as part of the answer (checking sibling lecture files to attribute its real source, the same way as in create mode) — don't just name-drop it. Reuse the lecture's own examples/numbers where relevant rather than inventing new ones. If the question is actually about solving a specific homework/practice question, walk through the full method step by step, the same way a teacher note would.

Keep the answer focused on what was actually asked — you don't need to restate the whole surrounding section, just answer well enough that nothing in the answer itself needs further unexplained background.
