# Writing an ATS-friendly resume

An Applicant Tracking System (ATS) parses your resume into structured fields before a
human ever sees it. If the parser can't read a section, that section effectively doesn't
exist. These tips keep the machine *and* the person on your side.

## Structure

- **Keep one column.** Two-column layouts read as scrambled text to most parsers.
- **Use standard section titles.** `Summary`, `Skills`, `Experience`, `Education`,
  `Certifications`, `Projects`. Creative titles ("Where I've Made an Impact") confuse the field mapping.
- **Never put content inside images or text boxes.** If a keyword is in a graphic, the ATS can't index it.
- **Avoid tables for real content.** This template uses `\hfill` alignment instead of tables on purpose.
- **Submit a PDF with selectable text** (this template produces exactly that). Test it: open the
  PDF and try to select your job title with the cursor — if you can't, neither can the ATS.

## Keywords

- **Mirror the job description.** If the posting says "SAST", write "SAST", not only
  "static analysis". ATS keyword matching is often literal.
- **Spell out an acronym once, then use it.** e.g. *Static Application Security Testing (SAST)* —
  now both forms are indexed.
- **Group skills by theme** so a reader skims them fast, but keep each keyword as its own term.
- **Don't keyword-stuff.** Hidden white text or an unreadable wall of terms gets flagged and
  reads as desperate to a human. Relevance beats volume.

## Bullet points

Lead each bullet with an **action verb**, then say **what you did**, **with which tools**,
and **the measurable result**:

> **Weak:** "Responsible for security testing."
>
> **Strong:** "Built a CI/CD pipeline that runs SAST (Horusec) and DAST (OWASP ZAP) on every
> pull request, catching credential leaks before merge."

- Quantify whenever you honestly can (time saved, issues found, coverage added).
- Keep bullets to one or two lines.
- Be truthful. A resume gets you the interview; the interview checks the resume.

## Summary section

Three or four sentences at the top: your role/specialty, years of experience, the handful
of skills you most want matched, and one concrete outcome. This is the first thing both the
ATS and the recruiter read — make every word carry weight.

## Final checks

- One consistent date format (`2024 – 2025`).
- No headers/footers with critical info — some parsers ignore them.
- File name that's easy to identify: `Firstname-Lastname-Resume.pdf`.
- Proofread out loud. Typos survive spell-check; reading aloud catches them.
