<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=00B2DF&height=150&section=header&text=ATS-Friendly%20LaTeX%20Resume&fontColor=ffffff&fontSize=34&desc=Single-column%20·%20machine-readable%20·%20Overleaf-ready&descSize=15&descAlignY=70" width="100%" alt="ATS-Friendly LaTeX Resume" />

![License: MIT](https://img.shields.io/badge/License-MIT-00B2DF?style=flat-square)
![Made with LaTeX](https://img.shields.io/badge/Made%20with-LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Overleaf](https://img.shields.io/badge/Overleaf-ready-47A141?style=flat-square&logo=overleaf&logoColor=white)
![ATS](https://img.shields.io/badge/ATS-friendly-00B2DF?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

**A resume that a robot reads correctly and a human enjoys.**
Fork it, replace the placeholders, compile on Overleaf — done.

<img src="images/preview.svg" alt="Resume layout preview" width="560" />

</div>

---

## 🎯 Why this template

Most "beautiful" resume templates quietly **break ATS parsing**: two-column layouts,
text inside graphics, tables and icon fonts scramble the reading order or drop keywords
entirely. This one takes the opposite stance — **structure first, decoration second** — so
the words you need matched actually get matched.

| ✅ Decision | Why it matters |
| --- | --- |
| **Single column** | ATS parsers read top-to-bottom; multi-column layouts interleave text and lose meaning. |
| **Real selectable text only** | Anything rendered as an image is invisible to a parser. Every keyword here is live text. |
| **Standard section titles** | `Summary`, `Skills`, `Experience`, `Education` map cleanly to the fields an ATS expects. |
| **No tables for content** | Tables are read unpredictably; a simple `role \hfill dates` line is not. |
| **Common packages only** | Compiles on any TeX distribution and on Overleaf with `pdfLaTeX`. |
| **One-line contact header** | Keeps name, email and links in plain, parseable text at the very top. |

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

Full walkthrough (compiling, switching language, tuning the layout) is in
[`docs/how-to-use.md`](docs/how-to-use.md).

---

## 📁 What's inside

```text
ats-resume-latex-template/
├── template/
│   └── resume.tex           # ← start here: the empty template with [PLACEHOLDERS]
├── examples/
│   └── example-security.tex # a fully filled, fictional example (cybersecurity persona)
├── docs/
│   ├── how-to-use.md        # compile locally or on Overleaf, and customise
│   └── ats-tips.md          # writing tips so the ATS *and* the human say yes
├── images/preview.svg       # the layout preview above
├── README.md · LICENSE · SECURITY.md · .gitignore
```

---

## 🛠️ Customising

- **Language** — change `\usepackage[english]{babel}` to yours (e.g. `[portuguese]`).
- **Sections** — keep the titles standard for ATS, but add/remove freely (`Certifications`, `Projects` are optional).
- **Spacing & margins** — tuned via the `geometry` and `titlespacing` lines near the top.
- **The `\role{}` macro** — renders `Title — Company — Location — Dates`; reuse it for every entry.

See [`docs/ats-tips.md`](docs/ats-tips.md) for bullet points that survive keyword screening and
still read well to a human.

---

## 🔒 A note on privacy

This is a **template**, not anyone's real resume. There is **no personal data** in this
repository by design — the example under `examples/` is entirely fictional. Bring your own
information, and keep your filled-in copy out of public repos.

---

## 🔗 Related repositories

<div align="center">

[![applied-security](https://img.shields.io/badge/applied--security-hands--on%20offensive%20%26%20AppSec-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/applied-security)
[![research](https://img.shields.io/badge/research-ML%20%C3%97%20cybersecurity-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/research)
[![writeups](https://img.shields.io/badge/writeups-bug%20bounty%20field%20notes-0D1117?style=flat-square&logo=github&logoColor=00B2DF)](https://github.com/pablodlz/writeups)

</div>

---

<div align="center">

**License:** MIT — adapt it, share it, ship it. See [LICENSE](LICENSE).

Made by [pablodlz](https://github.com/pablodlz) · [portfolio](https://pablodlz.github.io/portfolio/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=00B2DF&height=90&section=footer" width="100%" alt="" />

</div>
