# EMSI-LaTeX-Template

:us: **EMSI's LaTeX template for internship and end-of-studies reports (PFE)** — École Marocaine des Sciences de l'Ingénieur, Campus de Marrakech, Morocco.

The template works online (tested on Overleaf) and locally (tested with TeXMaker / TeXstudio).

------

:fr: **Template LaTeX pour les rapports de stage et PFE de l'EMSI** (Stages et Projets de Fin d'Études) — École Marocaine des Sciences de l'Ingénieur, Campus de Marrakech, Maroc.

Le template fonctionne en ligne (testé sur Overleaf) et en local (testé avec TeXMaker / TeXstudio).

---

## 👤 Author / Maintainer

**Mohammed Amine Elbouhali** ([@oblackx](https://github.com/oblackx))

This repository is a rebrand of [ISI-LaTeX-Template](https://github.com/stoufa/ISI-LaTeX-Template) by Stoufa, done **with the permission of the original author**.
- All ISI / Tunisian branding was replaced with EMSI Marrakech branding.
- Old author blocks, LinkedIn links and the Bitcoin donation request were removed.
- Copyright now belongs to Mohammed Amine Elbouhali (oblackx).

---

## 📦 What's inside

| File / folder | Purpose |
|---|---|
| `main.tex` | Main document — inputs every part of the report |
| `global_config.tex` | **Edit this first**: your title, author, diploma, speciality, supervisors, company and academic year |
| `biblio.bib` | Bibliography entries (BibLaTeX/IEEE style) |
| `introduction.tex`, `conclusion.tex`, `chap_01.tex`–`chap_04.tex` | Report body (fill in your own content) |
| `dedicaces.tex`, `remerciement.tex` | Dedication and acknowledgements |
| `acronymes.tex` | List of abbreviations |
| `annexes.tex` | Annexes examples |
| `tpl/emsipfe.cls` | EMSI LaTeX class (renamed from `isipfe.cls`) |
| `tpl/cover_page.tex` | Main cover page |
| `tpl/cover_page_black.tex` | Black cover page |
| `tpl/signatures.tex` | Supervisors' signature page |
| `tpl/resume.tex` | Back cover with Arabic / French / English abstracts |
| `tpl/new_commands.tex` | Custom commands and environments |
| `img/` | Logos — see **Images** below |
| `LICENSE` | MIT License |
| `.gitignore` | Ignores LaTeX build artifacts |

---

## 🖼️ Images — files you need to drop in

The `img/` folder already contains **placeholder** logos so the template compiles out of the box. Before using it for a real report, replace them with the official files:

| File | What to put there |
|---|---|
| `img/emsi_logo.png` | EMSI Marrakech official logo (color) — used on both covers |
| `img/emsi_logo_black.png` | EMSI Marrakech logo (black / white version) — used on the black cover |
| `img/emsi_logo_entreprise.png` | Host company logo (color) — appears on main cover and in `chap_01.tex` |
| `img/emsi_logo_entreprise_black.png` | Host company logo (black / white version) — used on the black cover |

**Recommended size:** width ≈ 3–5 cm at 150–300 DPI, transparent background (PNG).

### Replacing the host company logo

1. Obtain your host company's logo as a PNG (transparent background preferred).
2. Save it as `img/emsi_logo_entreprise.png` (color) and/or `img/emsi_logo_entreprise_black.png` (B&W).
3. No LaTeX change is needed — `tpl/cover_page.tex`, `tpl/cover_page_black.tex` and `chap_01.tex` already reference these filenames.
4. If you use a different filename, update the `\includegraphics{...}` calls in those files accordingly.

---

## 🚀 How to use

### On Overleaf (recommended)

1. Create a new project → "Upload Project".
2. Upload the whole `EMSI-LaTeX-Template/` folder (keep the folder structure).
3. Open `global_config.tex` and fill in your information (title, author, speciality, supervisors, company, academic year).
4. Compile with **pdfLaTeX** (or XeLaTeX).
5. Download the generated PDF.

### Locally

1. Install a LaTeX distribution: [TeX Live](https://www.tug.org/texlive/) (Linux/Windows/Mac) or [MiKTeX](https://miktex.org/) (Windows).
2. Open `main.tex` in TeXMaker, TeXstudio, TeXworks or VS Code (LaTeX Workshop).
3. Edit `global_config.tex` with your details.
4. Compile with **pdfLaTeX** (recommended) or **XeLaTeX** — run 2 passes for the table of contents and minitoc to resolve.

### Configure your report (`global_config.tex`)

```latex
\title{Titre de votre PFE}
\author{Prénom NOM}
%\setboolean{isBinomal}{true}
%\secondAuthor{Prénom NOM}

\diplomaName{Diplôme d'Ingénieur d'État}
\speciality{Génie Informatique}

\proFramerName{Monsieur/Madame Prénom NOM}      % Encadrant professionnel
\proFramerSpeciality{Ingénieur R\&D}
\academicFramerName{Monsieur/Madame Prénom NOM} % Encadrant académique
\academicFramerSpeciality{Enseignant(e)-Chercheur(e)}

\companyName{Nom de l'entreprise d'accueil}
\collegeYear{20XX - 20XX}
```

Fill in the Arabic / French / English abstracts further down in the same file.

---

## 🗂️ Project structure

```
EMSI-LaTeX-Template/
├── main.tex
├── global_config.tex
├── biblio.bib
├── introduction.tex
├── conclusion.tex
├── dedicaces.tex
├── remerciement.tex
├── acronymes.tex
├── annexes.tex
├── chap_01.tex ... chap_04.tex
├── tpl/
│   ├── emsipfe.cls
│   ├── cover_page.tex
│   ├── cover_page_black.tex
│   ├── signatures.tex
│   ├── resume.tex
│   └── new_commands.tex
└── img/
    ├── emsi_logo.png
    ├── emsi_logo_black.png
    ├── emsi_logo_entreprise.png
    └── emsi_logo_entreprise_black.png
```

---

## 📄 License / credits

Original template: [ISI-LaTeX-Template](https://github.com/stoufa/ISI-LaTeX-Template) by Stoufa (Med Hossam / Mustapha Sahli), used with permission for this EMSI rebrand.

Rebrand and maintenance: Mohammed Amine Elbouhali (@oblackx) — EMSI Marrakech.
