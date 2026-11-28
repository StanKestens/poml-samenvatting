# Principles of Machine Learning — Samenvatting

Samenvatting van het vak *Principles of Machine Learning* (KU Leuven, Master Computerwetenschappen, academiejaar 2026–2027), geschreven in LaTeX.
(git is gemaakt met behulp van AI)
## Inhoud

1. Introduction
2. Introductie tot supervised leren
3. Nearest neighbors
4. Decision trees
5. Ensemble methods
6. Rule learning
7. Evaluatie metrics
8. Learning theory
9. Optimization
10. Support vector machines
11. Neural networks, computational graphs, deep learning
12. Reinforcement learning en Markov decision processes *(in progress)*

## Structuur

```
.
├── main.tex          # volledige samenvatting
├── fotos/            # screenshots van slides
├── README.md
├── CONTRIBUTING.md
└── TODO.md
```

## PDF downloaden

De meest recente PDF wordt automatisch gebouwd bij elke push:
**[POML-samenvatting.pdf](https://github.com/StanKestens/poml-samenvatting/releases/latest/download/POML-samenvatting.pdf)**

Elke build bewaart de PDF ook als *artifact* (90 dagen beschikbaar):
ga naar **[Actions → Build PDF](https://github.com/StanKestens/poml-samenvatting/actions/workflows/build-pdf.yml)**, klik op de bovenste (meest recente) run en download onderaan bij **Artifacts** het bestand `POML-samenvatting` (zip met de PDF).

## Compileren

```bash
latexmk -pdf main.tex
```

of open `main.tex` in Overleaf / TeXstudio / VS Code (LaTeX Workshop) en compileer met pdfLaTeX.

Ontbrekende afbeeldingen die via `\safegraphics` worden ingeladen geven een placeholder in plaats van een fout.

## Status

Zie [TODO.md](TODO.md).
