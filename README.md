# Say It to My Face

**Carter Steenhard · Daniel Mccubbins · Pruthviraj Sadhankar**  
University of Kansas — EECS 690, Human–Robot Interaction

**[Export the latest paper as a PDF](https://github.com/phsadhankar/say-it-to-my-face/actions/workflows/export-pdf.yml)**

Does a NAO robot remaining in the room during a post-interaction survey affect participants' survey responses?

![Watercolor concept illustration of a participant completing a survey with NAO present on the left and absent on the right.](say-it-to-my-face-banner.png)

This repository contains our ACM-format paper draft, including the Introduction, Background, and 15 cited references. The illustration previews the study concept; it does not represent results.

## Export a PDF

1. Open [Export paper PDF](https://github.com/phsadhankar/say-it-to-my-face/actions/workflows/export-pdf.yml).
2. Select **Run workflow**, choose **main**, and select **Run workflow** again.
3. Open the completed run and download **main.pdf** under **Artifacts**.

## Edit the paper

The paper is in `main.tex`; bibliography entries belong in `references.bib`. Unfinished sections retain brief prompts and generous drafting space. Set `\draftspacingfalse` near the top of `main.tex` when ready for normal text flow.

For collaborative editing, download this repository as a ZIP using **Code → Download ZIP**, upload it through **Overleaf → New Project → Upload Project**, and invite teammates through **Share**. Use `main.tex` as the main document. Changes in Overleaf and GitHub are not automatically synchronized.

Keep `say-it-to-my-face-banner.png` alongside `main.tex` so the full-width teaser image loads. Overleaf and a complete local TeX installation can compile the project.

## Course requirements

- [Project instructions](https://people.eecs.ku.edu/~s299s471/eecs690_hri_fa_2026/project.html#update1)
- [ACM template](https://www.acm.org/publications/proceedings-template)
- [Course GenAI policy](https://people.eecs.ku.edu/~s299s471/eecs690_hri_fa_2026/syllabus.html)

OpenAI Codex assisted source identification, Background revision, and LaTeX preparation. The watercolor banner was generated with OpenAI image generation using the team's description and supplied NAO reference images. The generation prompt is in `banner-generation.txt`. Keep the paper's GenAI disclosure current as work continues.
