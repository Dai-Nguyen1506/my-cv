# Nguyen Trong Dai — Curriculum Vitae

Interactive HTML CV and LaTeX source for **Nguyen Trong Dai** (AI Engineer Intern).

## Repository Structure

```text
.
├── index.html                    # Publishable HTML CV (GitHub Pages entry point)
├── styles.css                    # Responsive & A4 print-ready stylesheet
├── .nojekyll                     # Serve static assets directly on GitHub Pages
├── assets/
│   ├── Nguyen-Trong-Dai-CV.pdf   # Compiled PDF linked by the HTML Download button
│   └── photo.jpg                 # Profile photo
└── latex/
    ├── main.tex                  # LaTeX CV source (1-page A4)
    ├── main.pdf                  # Compiled output
    ├── Nguyễn Trọng Đại.pdf      # Named PDF export
    └── photo.jpg                 # Photo used by LaTeX compilation
```

## Featured Projects

1. [Freeway High-Density Traffic Early Warning System](https://github.com/Dai-Nguyen1506/gat-traffic-warning)
2. [Face Anti-Spoofing Detection System](https://github.com/Dai-Nguyen1506/face-anti-spoofing)
3. [Electricity Load Time-Series Forecasting](https://github.com/Dai-Nguyen1506/Electricity-Load-Diagrams)
4. [Trakora – Automated E-Commerce Price Tracker](https://github.com/SE-FDA-NEU/group2_ai66a_se)
5. [Planify Pro – Hybrid Calendar, To-Do & AI Agent Workspace](https://github.com/kietxuan/ai66a-group8)

## Local Preview & Recompiling LaTeX

- Open `index.html` in any browser (or serve via `python -m http.server 8080`).
- To rebuild the PDF from LaTeX:

```bash
cd latex
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```
