# Report projektu – JanSpulak.github.io

**Datum:** 6. 12. 2026  
**Repozitář:** https://github.com/JanSpulak/JanSpulak.github.io  
**Živá stránka (GitHub Pages):** https://janspulak.github.io/  
**Lokální složka:** `Z:\Active\github_web_pages`  
**Větev:** `main` (GitHub Pages publikace z `/` s vynuceným HTTPS)

---

## Shrnutí dosažené práce

1. **Publikace na GitHub Pages**
   - Ověřeno propojení lokálního repozitáře `Z:\Active\github_web_pages` s `JanSpulak/JanSpulak.github.io`.
   - Stránka je veřejně dostupná na `https://janspulak.github.io/` (HTTP 200, stav buildu `built`).

2. **Vzhled stránky a typografie (`index.html`)**
   - Zachován hlavní nadpis **Hello World!** a podtitulek v komiksovém stylu (`Comic Neue` přes Google Fonts se záložním `Comic Sans MS` / `cursive`).
   - Odstraněn původní průběhový bargraf a štítek časového pásma.

3. **Klasické švýcarské ručičkové hodinky (SVG)**
   - Tmavě zelený „sunburst“ ciferník s jemným odleskem safírového sklíčka a ocelovým pouzdrem s korunkou na 3. hodině.
   - Aplikované kovové hodinové indexy (včetně dvojitého indexu na 12. hodině) a 60dílná minutová stupnice.
   - Datumovka na 3. hodině s aktuálním dnem v měsíci a české datum pod hodinkami.
   - Plynulý chod sekundové ručičky s protizávažím a červenou špičkou (`requestAnimationFrame`).

4. **Interaktivní průhledné bubliny na pozadí (`<canvas>`)**
   - 7 průhledných skleněných/mýdlových bublin s jemnými barevnými odlesky.
   - Pružné 2D odrážení od všech okrajů okna i vzájemné pružné srážky mezi bublinami.
   - Velikost i rychlost bublin se škálují proporčně k ploše obrazovky (`Math.sqrt(šířka × výška)`), takže se na telefonu i na PC pohybují stejně plynule a zabírají srovnatelný podíl obrazovky; korektně reagují i na změnu velikosti / otočení displeje.

---

## Historie commitů

| Commit | Popis |
| --- | --- |
| `41bc968` | Initial Hello World page |
| `16eeffa` | Add digital clock with seconds below Hello World |
| `74b7fc9` | Use comic-style font, remove progress bar and timezone badge |
| `292f7aa` | Replace digital clock with Swiss-style dark green analog watch |
| `b834ddd` | Add large transparent bouncing bubbles with elastic collisions |
| `3ff37c9` | Scale bubble size and speed proportionally to viewport area |
