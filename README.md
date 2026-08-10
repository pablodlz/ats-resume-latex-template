<div align="center">

# 📄 ATS-Friendly LaTeX Resume

**A resume that a robot reads correctly and a human enjoys.**
Single-column, machine-readable, Overleaf-ready — fork it, replace the placeholders, compile.

![License: MIT](https://img.shields.io/badge/License-MIT-00B2DF?style=flat-square)
![Made with LaTeX](https://img.shields.io/badge/Made%20with-LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Overleaf](https://img.shields.io/badge/Overleaf-ready-47A141?style=flat-square&logo=overleaf&logoColor=white)
![ATS](https://img.shields.io/badge/ATS-friendly-00B2DF?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

<img src="docs/preview.png" alt="A résumé built with this template" width="540" />

</div>

---

## 🎯 Why this template

Most "beautiful" resume templates quietly **break ATS parsing**: two-column layouts, text inside
graphics, tables and icon fonts scramble the reading order or drop keywords. This one takes the
opposite stance — **structure first, decoration second** — so the words you need matched actually
get matched.

| ✅ Decision | Why it matters |
| --- | --- |
| **Single column** | ATS parsers read top-to-bottom; multi-column layouts interleave text and lose meaning. |
| **Real selectable text only** | Anything rendered as an image is invisible to a parser. Every keyword here is live text. |
| **Standard section titles** | `Resumo/Summary`, `Habilidades/Skills`, `Experiências`, `Educação` map cleanly to ATS fields. |
| **No custom list hacks** | Uses plain `itemize` + `\hfill` alignment — the proven, portable structure that renders clean. |
| **Common packages only** | Compiles on any TeX distribution and on Overleaf with `pdfLaTeX`. |

> 💡 **The 5-second test:** open your compiled PDF and try to *select* your job title with the
> cursor. If you can, the ATS can read it. If you can't (because it's an image), neither can the ATS.

---

## 🚀 Quick start

<details open>
<summary><b>On Overleaf (easiest — no install)</b></summary>

<br/>

1. Download this repo as a ZIP (green **Code** button → *Download ZIP*).
2. On [overleaf.com](https://www.overleaf.com): **New Project → Upload Project** and pick the ZIP.
3. Open `template/resume.tex`, set **Menu → Compiler → pdfLaTeX**, and hit *Recompile*.
4. Replace every `[PLACEHOLDER]` with your details.

</details>

<details>
<summary><b>Locally (any TeX distribution)</b></summary>

<br/>

```bash
cd template
pdflatex resume.tex      # produces resume.pdf
```

All packages used ship with a standard TeX install — no extra downloads.

</details>

Prefer to start from a worked example? Copy `examples/example-security.tex` — the same structure,
already filled in with a **fictional** cybersecurity persona.

Full walkthrough (compiling, switching language, tuning the layout) is in
[`docs/how-to-use.md`](docs/how-to-use.md).

---

## 📁 What's inside

```text
ats-resume-latex-template/
├── template/
│   └── resume.tex           # ← start here: the empty template with [PLACEHOLDERS]
├── examples/
│   └── example-security.tex # a fully filled, fictional example
├── docs/
│   ├── how-to-use.md        # compile locally or on Overleaf, and customise
│   └── ats-tips.md          # writing tips so the ATS *and* the human say yes
├── README.md · LICENSE · SECURITY.md · .gitignore
```

---

## 🛠️ Customising

- **Language** — change `\usepackage[portuguese]{babel}` to yours (e.g. `[english]`), and translate the
  section titles (keep them standard words your ATS recognises).
- **Sections** — add/remove freely; `Certificações` and `Projetos` are optional.
- **Spacing & margins** — tuned via the `geometry` and `\titleformat{\section}` lines near the top.
- **Entries** — each job/degree is a `\subsection*{...\hfill location}` + `\textit{role \hfill dates}` block.

See [`docs/ats-tips.md`](docs/ats-tips.md) for bullet points that survive keyword screening and
still read well to a human.

---

## 🔒 A note on privacy

The **template** and **example** files contain no personal data by design — the example is entirely
fictional. The preview image above is the author's own CV (already public on the
[portfolio](https://pablodlz.github.io/portfolio/)), shown as a real example of the template in use.
Bring your own information and keep your filled-in copy wherever you choose.

## 🙏 Credits

Visual style inspired by common ATS LaTeX resume layouts, notably
[celiobjunior/resume-template](https://github.com/celiobjunior/resume-template). This is an original,
generic template built with standard LaTeX idioms.

---

## 🔗 Related repositories

<div align="center">

[![applied-security](https://img.shields.io/badge/applied--security-hands--on%20offensive%20%26%20AppSec-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/applied-security)
[![research](https://img.shields.io/badge/research-ML%20%C3%97%20cybersecurity-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/research)
[![writeups](https://img.shields.io/badge/writeups-bug%20bounty%20field%20notes-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/writeups)

</div>

<div align="center">

**License:** MIT — adapt it, share it, ship it. See [LICENSE](LICENSE).
Made by [pablodlz](https://github.com/pablodlz) · [portfolio](https://pablodlz.github.io/portfolio/)

</div>
