# Bijdragen

Voor fouten of extra diepgang. Voor het maken van de samenvatting is geen AI gebruikt (buiten voor de omgeving op te zetten), laten we dit aub zo houden. 

## Hoe

1. Fork de repository en maak een branch: `git checkout -b fix/korte-beschrijving`
2. Pas `main.tex` aan.
3. Controleer of het document nog compileert (`latexmk -pdf main.tex`).
4. Commit met een duidelijke boodschap, bv. `Fix: formule Bellman-vergelijking hoofdstuk 12`.
5. Open een pull request.

Kleine fouten (typo's, verkeerde formule) mag je ook gewoon als issue melden.

## Conventies

- **Definities**: `\begin{definition}{Naam}[label] ... \end{definition}`
- **Voorbeelden**: `\begin{example}[Titel] ... \end{example}` (titel tussen **vierkante** haakjes)
- **Opmerkingen**: `\begin{sidenote} ... \end{sidenote}`
- **Algoritmes**: `\begin{algo}{Naam}[label] ... \end{algo}`
- **Kernbegrippen**: `\term{...}` bij eerste vermelding
- **Afbeeldingen**: zet ze in `fotos/` en gebruik `\safegraphics` of `\slide`
- Notatie volgt de slides (bv. $v_\star$, $\pi_\star$, $q_\pi(s,a)$).

## Niet committen

Build-bestanden (`.aux`, `.log`, `.pdf`, …) worden genegeerd via `.gitignore`.
