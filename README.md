# ATS-Friendly LaTeX Resume Template

A single-column, machine-readable CV built in LaTeX — designed to pass automated
**Applicant Tracking System (ATS)** parsing without giving up a clean, professional
look. Fork it, replace the placeholders, compile on Overleaf, and you have a resume
that a parser reads in the right order and a human enjoys reading.

Most "beautiful" resume templates quietly break ATS parsing: two-column layouts,
text inside graphics, tables, and icon fonts scramble the reading order or drop
keywords entirely. This template takes the opposite stance — **structure first,
decoration second** — so the words you need matched actually get matched.

## Why this template

| Decision | Reason |
| --- | --- |
| **Single column** | ATS parsers read top-to-bottom; multi-column layouts interleave text and lose meaning. |
| **Real selectable text only** | Anything rendered as an image is invisible to a parser. Every keyword here is live text. |
| **Standard section titles** | `Summary`, `Skills`, `Experience`, `Education` map cleanly to the fields an ATS expects. |
| **No tables for content** | Tables are read unpredictably; a simple `role \hfill dates` line is not. |
| **Common packages only** | Compiles on any TeX distribution and on Overleaf with `pdfLaTeX`, no fragile dependencies. |
| **One-line contact header** | Keeps name, email and links in plain, parseable text at the very top. |

## Repository layout

```text
ats-resume-latex-template/
├── template/
│   └── resume.tex          # the empty template — start here, fill the [PLACEHOLDERS]
├── examples/
│   └── example-security.tex # a fully filled, fictional example (cybersecurity persona)
├── docs/
│   ├── how-to-use.md        # compile locally or on Overleaf, and customise
│   └── ats-tips.md          # writing tips so the ATS *and* the human say yes
├── README.md
├── LICENSE                  # MIT — use it however you like
└── .gitignore               # LaTeX build artefacts + local drafts
```

## Quick start

**On Overleaf (easiest):**

1. Download this repository as a ZIP (green **Code** button → *Download ZIP*).
2. On [overleaf.com](https://www.overleaf.com), *New Project → Upload Project* and select the ZIP.
3. Open `template/resume.tex`, set the compiler to **pdfLaTeX** (*Menu → Compiler*), and hit *Recompile*.
4. Replace every `[PLACEHOLDER]` with your own details.

**Locally (any TeX distribution):**

```bash
cd template
pdflatex resume.tex
```

Full instructions — including how to switch the document language and tune the
layout — are in [docs/how-to-use.md](docs/how-to-use.md).

## Customising

- **Language:** change `\usepackage[english]{babel}` to your language (e.g. `[portuguese]`).
- **Sections:** keep the titles standard for ATS, but add/remove sections freely
  (`Certifications` and `Projects` are optional and easy to delete).
- **Spacing & margins:** tuned via the `geometry` and `titlespacing` lines near the top.
- **The `\role{}` macro** renders a `Title — Company — Location — Dates` block; reuse it for every entry.

See [docs/ats-tips.md](docs/ats-tips.md) for how to write bullet points that survive
keyword screening and still read well to a human reviewer.

## A note on what's *not* here

This is a **template**, not anyone's real resume. There is no personal data in this
repository by design — the example under `examples/` is entirely fictional. Bring your
own information.

## Related repositories

Part of my security portfolio:

- [`applied-security`](https://github.com/pablodlz/applied-security) — hands-on offensive & AppSec/DevSecOps work
- [`writeups`](https://github.com/pablodlz/writeups) — bug bounty and lab field notes
- [`arsenal`](https://github.com/pablodlz/arsenal) — detection and tooling

## License

MIT — see [LICENSE](LICENSE). Adapt it, share it, ship it.

---

*Maintained by [pablodlz](https://github.com/pablodlz) · [portfolio](https://pablodlz.github.io/portfolio/)*
