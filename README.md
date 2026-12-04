# pdf-to-ir-html

A skill for Claude that turns a PDF into one HTML file you can import into [Paragraph-Based Incremental Reading](https://github.com/NihongoTopics/Paragraph-Based-Incremental-Reading), an add-on for Anki. After you import the file, each paragraph of the PDF becomes a card.

The skill handles scanned and digital PDFs, several languages and scripts, two-column pages, figures, tables, tree diagrams and math. Footnotes and endnotes each become their own card, right after the paragraph that refers to them. The skill's instructions are in Japanese; you can talk to Claude in any language.

## Installing

### In claude.ai

1. Download `pdf-to-ir-html.zip` from the [latest release](https://github.com/NihongoTopics/pdf-to-ir-html/releases/latest).
2. In claude.ai, go to Customize → Skills.
3. Click +, choose Create skill, then choose Upload a skill, and select the zip file.

### In Claude Code

Clone the repository into your skills folder:

```bash
git clone https://github.com/NihongoTopics/pdf-to-ir-html.git ~/.claude/skills/pdf-to-ir-html
```

## Requirements

Claude runs the skill's scripts, so it needs a place to run code: Claude Code, or claude.ai with code execution turned on. The first time, Claude runs `scripts/setup.py`, which checks for these and installs the Python packages it can:

- **Required:** Poppler (`pdfinfo`, `pdftoppm`, `pdftotext`, `pdfimages`, `pdffonts`), Python 3.9 or later, Beautiful Soup and Pillow.
- **For math:** Node.js and MathJax 3.2.2, which setup.py installs.
- **Optional:** Tesseract, for a first draft of the text of scanned pages (without it, Claude reads the page images); Ghostscript, to find figures; Playwright and Chromium, to check the result as pictures.

## Using it

1. Give Claude a PDF and ask it to make the PDF readable in Paragraph-Based Incremental Reading, for example, “Convert this paper so I can import it into PBIR.”
2. Claude writes one HTML file and checks it against the add-on's import rules.
3. In Anki, choose PBIR → Import ... → Choose File, and select the HTML file.

## License

The skill is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See `LICENSE` for the full text.

Until December 2026, the skill was part of the [Paragraph-Based Incremental Reading](https://github.com/NihongoTopics/Paragraph-Based-Incremental-Reading) repository. Its commits from that time are kept here too.
