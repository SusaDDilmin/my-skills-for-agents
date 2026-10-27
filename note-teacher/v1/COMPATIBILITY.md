# note-teacher: notes for using it with other agents

The `note-teacher` skill was written for Claude Code. This file explains which parts are specific to Claude, and gives a plain version you can give to any other agent.

## Parts that are specific to Claude Code

| Part | Where | What it does in Claude | What to do for another agent |
| --- | --- | --- | --- |
| `name` and `description` | Header at the top of `SKILL.md` | Tells Claude the skill's name, and the description is also what lets Claude trigger it automatically when it fits the request | Keep them if the agent uses the same format, or change them to that agent's format |
| The `/note-teacher` command | How you run it | Claude Code creates a slash command from the skill's name | Ask the agent how it turns on a skill or custom instruction, and use that way instead |
| The `SKILL.md` file name and folder | `note-teacher\SKILL.md` | Claude Code looks for this file inside a skills folder | Other agents may want a different file name or folder |
| Reading the PDF visually | Under "1. Read the whole source note first" / "Supported formats" | Claude Code's `Read` tool can open a PDF and see its pages, including diagrams/figures, not just extract raw text | Another agent needs some way to see the PDF's visual content (a PDF-to-image renderer, OCR, or a PDF-reading tool), not just plain text extraction, or it will miss diagrams and layout |
| Reading the PPTX | Under "Supported formats" | Claude Code uses its built-in `pptx` skill to pull out slide titles, text, speaker notes, and embedded images | Another agent needs its own way to parse `.pptx` (it's a zip of XML files, so most agents can unzip and read `ppt/slides/*.xml` and `ppt/media/*` directly if there's no ready-made library) |
| Extracting figures as image files | Under "7. Diagrams and figures" | Claude Code can use its built-in `pdf` skill, or run a script (e.g. with PyMuPDF/`fitz`, `pdfplumber`, or the command-line tool `pdfimages`) via its Bash tool for PDFs, and unzips `ppt/media/*` directly for PPTX | Another agent needs equivalent image-extraction tooling for whichever format it's given, or it should always fall back to text descriptions of figures instead |
| Checking sibling lecture files | Under "2. Check for sibling lecture files" | Claude Code lists and reads other files in the same folder with its own file tools | Another agent needs its own way to list and read files in that folder |
| Writing the output file | Throughout | Claude Code writes the `.md` file (and any image subfolder) with its own file-writing tools | Another agent needs its own way to create files on disk, or may only be able to print the result for you to save yourself |

## How to move it to another agent

Give the agent the `SKILL.md` file (or the plain version below) and say: "Read this skill and adapt it to your own format, then add it to your skill or instruction list." Make sure the agent actually has a way to see the PDF's visual content (not just plain text extraction) — without that, it will miss diagrams, and tables/formulas may come through garbled.

## Plain version (no Claude-specific parts)

You can paste this into any agent as a custom instruction, pointing it at a lecture-note PDF.

> I'm giving you one or more lecture notes (PDF or PPTX). For each one, I want you to write a companion "teacher note" as a markdown file, saved inside a subfolder called `note-teacher` next to the original (e.g. `Lecture Notes\note-teacher\Chapter 1.md`), not directly next to it. If I haven't given you a file yet, ask me which note(s) I want explained before doing anything.
>
> Separately, I might just ask you a question about a lecture instead of asking for a full note — if so, just answer me in the chat, don't write or change any file. First check whether a `note-teacher\<name>.md` already exists for that lecture and use it (and the original if useful) to answer; if none exists yet, ask whether I want the full note built first or just a direct answer right now.
>
> Before doing either of those, check whether a file called `rules.md` exists in that lecture's `note-teacher` folder. If it does, read it and follow it on top of everything above — it holds extra rules specific to that one subject (e.g. a particular style the professor wants). That file is mine to create and edit; never write to it yourself. If it doesn't exist, that's normal — just proceed as usual.
>
> This teacher note has to work two ways: as a side-reference while I'm reading the original PDF (so it needs the exact same section/heading structure and order, so I can jump between the two at the same spot), and as a fully standalone document that teaches the whole topic on its own, assuming I have no background in it at all.
>
> Rules for writing it:
> - Mirror the PDF's own section and heading order and numbering exactly. Don't reorganize anything.
> - Rewrite everything in plain, beginner-friendly language — don't skip anything, and don't just summarize. It's fine if it ends up longer than the original.
> - Assume I know nothing about the subject already. Explain every technical term the first time it's used. If explaining something requires another concept I might not know, explain that concept fully and simply, right there, with its own small example, before continuing — never tell me to look elsewhere. If you can tell that concept actually belongs to an earlier lecture (check other files in the same folder if there are any), say so, but still explain it fully right there regardless.
> - Reuse the PDF's own worked examples (don't invent new ones) and walk through them step by step, explaining why each step happens, not just what it is.
> - For any homework problem or practice question in the PDF, don't just restate it — write out a full step-by-step worked solution that teaches the method.
> - Keep any diagrams or figures from the PDF: extract the actual image if you're able to, or if not, describe specifically what it shows and why it matters. Don't drop a figure silently.
> - Keep all math/formulas as LaTeX, and always explain what each formula means in plain words right next to it, not just the symbols.
>
> Before telling me you're done, check: every section from the PDF has a matching section in the same order, no term is used before it's explained, no prerequisite concept is left unexplained, every example and question is covered (with worked solutions for questions), and every diagram is either shown or described.
