# CV vs. Job Matcher

A lightweight, privacy-first web app that compares a resume with a job description and highlights matching skills, missing keywords, experience requirements, and resume-readiness checks.

The interface is in Arabic (RTL), and the matching logic supports Arabic and English text.

## Features

- **Overall match score** based on skills, keywords, and resume-readiness checks.
- **Skill gap analysis** showing matched and missing skills.
- **Required vs. preferred skills** with preferred skills weighted less heavily.
- **Keyword gap analysis** to identify repeated job-posting terms missing from the resume.
- **Experience check** comparing explicitly stated years of experience.
- **ATS-readiness checklist** covering common resume structure and content signals.
- **Actionable improvement tips** and a copyable summary report.
- **Arabic and English text support.**
- **Responsive layout** with light and dark appearance support.
- **TXT and Markdown resume upload**, or paste the resume text directly.

## How the score is calculated

| Component | Weight | Method |
|---|---:|---|
| Skills | 60% | Compares the job description against a built-in skills dictionary. Required skills have full weight; preferred skills have half weight. |
| Keywords | 20% | Finds recurring meaningful terms in the job description and checks whether they appear in the resume. |
| Resume readiness | 20% | Checks for contact details, common resume sections, quantified achievements, action verbs, suitable length, and a professional profile or portfolio link. |

If no recognizable skills are found in the job description, the available weights are redistributed across the other measurable components.

## How it works

1. **Text normalization:** converts text to lowercase and normalizes common Arabic letter variants and diacritics.
2. **Skill detection:** checks for whole-word matches against a built-in dictionary of skills and aliases.
3. **Required and preferred classification:** skills mentioned only in lines containing phrases such as `preferred`, `nice to have`, or `يفضل` are treated as optional.
4. **Keyword analysis:** counts recurring terms after removing common stop words and applying light stemming.
5. **Resume-readiness checks:** applies rule-based checks to common resume elements.

> **Important:** This is a rule-based tool, not an AI or machine-learning system. It is designed as a quick guide and may miss synonyms, context, or skills that are not included in its dictionary. A match score is not a guarantee of an interview or job offer.

## Privacy

All analysis runs locally in the browser. The app does not send resume or job-description text to a server or external API.

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- No framework, build step, dependencies, or API required

## Project structure

```text
.
├── index.html
└── README.md
```

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Paste your resume and the job description, then select **Analyze Match**.

No installation is required.

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and the `/ (root)` folder, then save.
6. After deployment, GitHub Pages will provide your live website URL.

## Customization

- **Add skills:** edit the `SK` array in the JavaScript section of `index.html`.
- **Change score weights:** edit the `parts` array inside the `analyze()` function.
- **Add resume checks:** add another rule to the `ats` array inside `analyze()`.

## Current limitations

- Matching is based on keywords and predefined aliases, not semantic understanding.
- Experience years are detected only when explicitly written in a supported format.
- Resume upload currently supports plain-text (`.txt`) and Markdown (`.md`) files; PDF and DOCX parsing are not included.
- The tool is an improvement aid and should not be treated as an official ATS score.

## Author

**LAMIA ALSHAMMARI**

- GitHub: [LamiaDevv](https://github.com/LamiaDevv)
