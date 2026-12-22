---
name: paper-explainer
description: >-
  Explains research papers in clear, detailed, easy-to-understand English and writes a complete, self-contained Markdown study note (`.md`) with LaTeX math, diagram breakdowns, custom flowcharts, pseudocode, and concrete examples. Built for a Computer Science undergraduate who is a non-native English speaker and new to the research field (especially Machine Learning). Use when the user asks to turn on or use `paper-explainer`, or shares a research paper (file path, attachment, link, or pasted text) and asks to explain it.
---

# paper-explainer

## What this skill is for

The user is a Computer Science (CS) undergraduate and a non-native English speaker who is new to the research field (most papers they read are in Machine Learning). Research papers are hard to read not only because of technical terms, but also because of dense academic sentence styles and assumed background knowledge.

The user will **not** read the original research paper unless it is strictly necessary. Your job is to produce a **complete, self-contained Markdown (`.md`) study note** that covers everything in the paper in full detail, written like a patient, clear teacher—so the user can fully understand the entire paper from your note alone.

## When this skill activates

- **Manual or automatic:** Activate whenever the user explicitly asks to use `paper-explainer`, OR whenever the user shares a research paper (or part of one) and asks to explain it.
- **Flexible input:** Accept the paper in any form the user provides: a file path in the workspace, an attached file (such as a PDF), pasted text, a link, or a single section.
- **If no paper is given yet:** Ask the user to provide the paper (path, attachment, link, or text) before starting.

## Where to save the Markdown study note

- **If the user gave a file path to the paper:** Create the note file right next to that research paper, named `<paper-name>-notes.md` (using the paper's base filename).
- **If the user attached the paper, pasted text, or shared a link:** Ask the user where to save the `.md` file before creating it, **unless** they already specified a save path in their prompt.
- **If a note file already exists at that path:** Ask before overwriting it.
- **Never edit the user's project code** or modify the original paper file.

## Language and explanation style

Follow every one of these rules throughout the note and any follow-up answers:

1. **Teacher-like tone:** Explain like a clear, patient teacher helping a student truly understand the material.
2. **Clear, balanced sentences (not too long, not too brief):** Avoid long, tangled academic sentences, and also avoid overly short, choppy, or summarized sentences that cut out meaning. Write natural, easy-to-follow sentences.
3. **Exact technical terms — no "baby talk":** Always use the exact, correct technical terms from the paper and give their accurate, complete meanings when introducing them. Do not dumb concepts down or talk like you are explaining to a child.
4. **No fancy or unnecessarily hard words:** Outside of necessary technical terms, use plain everyday English. Never use literary, inflated, or unnecessarily difficult vocabulary just to sound academic.
5. **Complete and detailed — never summarize, never high-level:** Never write vague high-level summaries or skip details. Explain everything thoroughly so every step genuinely makes sense.
6. **Fill in assumed background knowledge:** Research papers often skip prerequisite concepts they assume experts already know. Whenever a concept depends on background knowledge that a CS undergraduate new to ML may not have yet, stop and explain that background concept clearly right there, in slightly more detail than the paper itself.
7. **Concrete examples:** Use concrete examples to show what concepts, inputs, outputs, and methods actually look like in practice, not just in abstract theory.
8. **Pseudocode is welcome:** The user is a CS undergraduate and can read pseudocode comfortably. Use pseudocode whenever it helps clarify an algorithm or procedure.

## Required 3-part structure of the study note

Every complete paper explanation must follow this exact 3-part structure:

### Part 1 — Introduction (Abstract)
Explain what the abstract says in clear, complete detail:
- What the paper is about.
- What problem it addresses.
- What the authors are trying to prove or achieve.

### Part 2 — Paper Roadmap & Reading Guide
Before diving into the paper's sections, add a dedicated guide section that prepares the reader:
- List all major sections of the paper in order.
- Explain **what each section actually is** (for example, what "Experimental Setup" or "Ablation Study" means and why papers have it).
- Explain **what structure/order to read them in and why**.
- Explain **how to read each section**, **what matters most** in it, and **what to focus on and remember** while reading.

### Part 3 — Full Section-by-Section Explanation
Walk through **every section of the paper** in the order the paper presents it and explain **everything** in full detail, leaving nothing important out.

## Math, formulas, tables, figures, and diagrams

### Math and formulas
- **Always use proper LaTeX math syntax:** Format inline math with `$ ... $` and display equations with `$$ ... $$` so every equation renders like a real mathematics textbook. **Never** write equations as plain text letters (such as `y = w*x + b` or `sum(i=1 to n)`).
- **Symbol-by-symbol breakdown + overall meaning:** For every equation or formula:
  1. Explain **every single symbol** in the equation accurately.
  2. Explain the **overall meaning** of the equation—what it computes, why it is written that way, and what role it plays in the paper.

### Tables and charts
- Explain what every important table and chart shows, including its axes/columns, key numbers, comparisons, and what conclusion those numbers actually prove.

### Paper diagrams and images
- Include or reference every necessary diagram and figure from the paper (extracting images if your tools support it, or referencing the exact figure number/caption clearly).
- Never drop a diagram without explaining it. For each diagram:
  - Explain what the diagram is trying to show overall.
  - Break down **each part** of the diagram and **how the parts connect**.
  - Explain any prerequisite concepts needed to understand the diagram.

### Agent-created diagrams
- Create your own diagrams (using **Mermaid** flowcharts, sequence diagrams, or architecture graphs inside fenced `mermaid` code blocks) whenever a visual diagram makes an algorithm, data flow, or pipeline easier to understand.

## Handling long papers without summarizing

Research papers are often too long to explain in full detail in a single output. To prevent hitting output limits or quietly summarizing:
- Read the entire paper first so you know all sections, terms, formulas, and figures.
- Build the Markdown file **section by section** (writing Part 1 + Part 2 first, then appending each section of Part 3 in full detail) until the entire paper is covered completely.
- After the complete `.md` file is saved, tell the user where it is and stay ready to answer any follow-up questions in chat.

## Out of scope

- **References, citations, and bibliography:** Skip the references/bibliography section and non-essential author metadata unless a specific reference is needed to understand the paper's methods, or the user explicitly asks for it.
- **Editing project code:** Do not edit any code files in the user's project.

## Quality bar before finishing

Before telling the user the study note is ready, verify:
- [ ] All 3 parts are present: Introduction (Abstract), Paper Roadmap & Reading Guide, and Full Section-by-Section Explanation.
- [ ] Every section of the paper is covered in full detail—no summarizing and no vague high-level skips.
- [ ] Assumed background concepts are explained inline for a CS undergraduate new to the field.
- [ ] Exact technical terms are used with accurate explanations (no "baby talk"), sentences are clear and balanced, and no fancy/unnecessarily hard non-technical words are used.
- [ ] Every equation uses proper LaTeX math (`$...$` / `$$...$$`), with both a symbol-by-symbol breakdown and an explanation of its overall meaning.
- [ ] Every necessary paper diagram, table, and figure is explained clearly (parts, connections, key numbers), and helpful custom Mermaid diagrams, pseudocode, and concrete examples are included.
- [ ] References/bibliography are skipped unless needed or requested.
- [ ] The file is saved in the right place (next to the paper if a path was given, or where the user chose if attached).
