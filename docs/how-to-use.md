# How to use this template

## 1. Get the files

Either download the repository as a ZIP (**Code → Download ZIP**) or clone it:

```bash
git clone https://github.com/pablodlz/ats-resume-latex-template.git
```

## 2. Compile

### Overleaf (recommended, no install)

1. On [overleaf.com](https://www.overleaf.com): *New Project → Upload Project* and pick the ZIP.
2. Open `template/resume.tex`.
3. *Menu → Compiler → **pdfLaTeX***.
4. *Recompile*. You now have a PDF preview on the right.

### Locally

You need a TeX distribution (TeX Live, MiKTeX, or MacTeX). Then:

```bash
cd template
pdflatex resume.tex      # produces resume.pdf
```

All the packages used (`geometry`, `parskip`, `enumitem`, `titlesec`, `xcolor`,
`hyperref`, `babel`, `inputenc`, `fontenc`) ship with a standard TeX install, so no
extra downloads are required.

## 3. Fill it in

Open `template/resume.tex` and replace every `[PLACEHOLDER]`:

- **Header** — your name, city, email, phone, and links (LinkedIn, GitHub, portfolio).
- **Summary** — 2–4 keyword-dense sentences.
- **Skills** — grouped keywords; mirror the terms in the job posting.
- **Experience** — most recent first; one `\role{Title}{Company}{Location}{Dates}` per job,
  followed by a compact bullet list.
- **Education / Certifications / Projects** — same `\role{}` pattern; delete any section you don't need.

Prefer to start from a worked example? Copy `examples/example-security.tex` and edit that
instead — it shows the same structure already filled in (with fictional data).

## 4. Change the language

The template defaults to English. To switch, change one line:

```latex
\usepackage[portuguese]{babel}   % or [spanish], [french], ...
```

Keep the **section titles** as standard, widely-recognised words in your language
(*Resumo, Habilidades, Experiência, Educação*) — ATS software maps those reliably.

## 5. Adjust the layout (optional)

- **Margins:** the `\usepackage[...]{geometry}` line near the top.
- **Section heading style / rule:** the `\titleformat{\section}` block.
- **Bullet spacing:** the `\setlist[tight]{...}` line.
- **Link colour:** `hyperref` is set to black so links stay neutral in print and for ATS; change `urlcolor` if you want them coloured on screen.

## 6. Export and apply

Submit the **PDF**. It keeps your text selectable (so ATS can read it) while looking
consistent on every device. Avoid exporting to Word or flattening to an image — both
defeat the purpose of an ATS-friendly source.
