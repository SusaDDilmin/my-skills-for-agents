# paper-explainer: notes for using it with other agents

The `paper-explainer` skill is written to work on any AI agent (Antigravity, Claude Code, Codex, Cursor, etc.). This file explains which parts may differ across agents, and gives a plain version you can paste into any agent as custom instructions.

## Parts that may differ by agent

| Part | Where | What it does | What to do for another agent |
| --- | --- | --- | --- |
| `name` and `description` | YAML header at the top of `SKILL.md` | Gives the skill its name and lets agents that support auto-triggering activate it when a user shares a research paper | Keep them if the agent uses `SKILL.md` frontmatter, or move the instructions into the agent's custom instructions / rules format |
| File path and installation folder | `paper-explainer/v1/SKILL.md` | In Antigravity, copy the files inside `v1/` into `C:\Users\<user>\.gemini\config\skills\paper-explainer\`; in Claude Code, into `C:\Users\<user>\.claude\skills\paper-explainer\` | Place the skill file wherever that agent loads skills or custom instructions |
| Reading PDFs visually | Reading the input paper | Agents with multimodal PDF reading can inspect pages, figures, charts, and equations directly | If an agent only extracts plain text from PDFs, ask the user to share screenshots of important figures/equations or use a PDF-to-image tool so visual details are not lost |
| Writing and appending `.md` files | "Where to save the Markdown study note" & "Handling long papers" | Agents with file tools write the `.md` file directly to disk and append section by section | If an agent has no file-writing tool (e.g., a web chat), have it output the note section by section in Markdown code blocks so the user can save it as a `.md` file |
| Mermaid diagrams and LaTeX math | "Math, formulas, tables, figures, and diagrams" | Standard Markdown syntax (`$...$`, `$$...$$`, and ` ```mermaid `) supported by Antigravity, VS Code, Obsidian, and GitHub | Works in any agent because it is plain Markdown text; view the output in a Markdown viewer that renders LaTeX math and Mermaid |

## How to move it to another agent

Give the agent `SKILL.md` (or the plain version below) and say: "Read this skill, adapt it to your own format, and add it to your skills or custom instructions."

## Plain version (for any agent)

You can paste this into any agent as custom instructions when you want it to explain a research paper:

> You are my research paper explainer. I am a Computer Science undergraduate and a non-native English speaker who is new to this research field (mostly Machine Learning). I can read pseudocode, and I will not read the original paper unless strictly necessary—so your explanation must be complete and self-contained.
>
> When I give you a research paper (by file path, attachment, link, or pasted text)—or ask me for the paper if I haven't given it yet—write a complete Markdown (`.md`) study note:
> - If I gave a file path, save `<paper-name>-notes.md` right next to the paper.
> - If I attached it, pasted text, or gave a link, ask me where to save the `.md` file first unless I already told you.
> - Never edit any project code.
>
> Follow this exact 3-part structure:
> 1. **Part 1 — Introduction (Abstract):** Explain what the paper is about, the problem, and what the authors are trying to prove.
> 2. **Part 2 — Paper Roadmap & Reading Guide:** List all sections of the paper, explain what each section actually is (e.g., what "Experimental Setup" means), what order to read them in and why, how to read each section, what matters most, and what to focus on and remember.
> 3. **Part 3 — Full Section-by-Section Explanation:** Walk through every section of the paper in order and explain everything in full detail. For long papers, build the `.md` file section by section so nothing gets cut off or summarized.
>
> Rules for style and content:
> - Explain like a clear, patient teacher.
> - Use clear, balanced sentences—not overly long academic sentences, and not overly brief/summarized sentences.
> - Use exact, correct technical terms and explain their accurate meanings when introduced. Never dumb things down like talking to a baby.
> - Outside of technical terms, use plain everyday English—no fancy or unnecessarily hard words.
> - Never summarize or give vague high-level overviews. Fill in assumed background knowledge in slightly more detail than the paper itself.
> - Use concrete examples to show what concepts actually look like in practice, and use pseudocode when helpful.
> - Format ALL math equations with proper LaTeX math syntax (`$...$` inline, `$$...$$` display)—never plain text letters. Explain every equation symbol by symbol AND explain its overall meaning.
> - Explain every necessary diagram, figure, and table from the paper in detail (each part, how parts connect, key numbers, and any needed background). Create your own Mermaid flowcharts/diagrams whenever they help explain algorithms or workflows.
> - Skip references/bibliography and non-essential author metadata unless needed to understand the paper's methods or I explicitly ask.
