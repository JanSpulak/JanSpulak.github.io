# Projektový kontext – JanSpulak.github.io

Tento soubor se automaticky načítá při každém spuštění agenta v adresáři `Z:\Active\github_web_pages`.

## Základní údaje
- **GitHub účet:** `JanSpulak`
- **Repozitář:** `https://github.com/JanSpulak/JanSpulak.github.io`
- **Živá stránka (GitHub Pages):** `https://janspulak.github.io/`
- **Větev a publikace:** `main`, kořenová složka `/`, vynucené HTTPS.
- **Detailní report:** viz `REPORT.md`.

## Aktuální stav webu (`index.html`)
- **Jazyk a styl:** čeština (`lang="cs"`), tmavé pozadí, komiksový font `Comic Neue` (Google Fonts, fallback `Comic Sans MS` / `cursive`).
- **Obsah:** nadpis **Hello World!**, podtitulek a pod nimi **klasické švýcarské ručičkové hodinky** (vektorové SVG):
  - tmavě zelený „sunburst“ ciferník, ocelová luneta s korunkou, aplikované kovové indexy, 60dílná minutová stupnice,
  - datumovka na 3. hodině + české datum pod hodinkami,
  - plynulý mechanický chod sekundové ručičky (`requestAnimationFrame`).
- **Pozadí (`<canvas id="bubbles-canvas">`):**
  - 7 velkých průhledných bublin s pružnými 2D odrazy od okrajů okna i mezi sebou navzájem,
  - velikost i rychlost jsou škálované podle plochy obrazovky (`Math.sqrt(width * height)`), aby se na telefonu chovaly stejně jako na PC, včetně přepočtu při `resize`.

## Pracovní pravidla a preference uživatele
- Komunikuj stručně v **češtině**.
- Po úpravách `index.html` změny rovnou commitni a pushni do `origin/main`, aby se automaticky nasadily na GitHub Pages (pokud uživatel neřekne jinak).
- Stav nasazení lze ověřit příkazem `gh api repos/JanSpulak/JanSpulak.github.io/pages/builds/latest`.
- Při větších milnících aktualizuj `REPORT.md` a tento soubor `AGENTS.md`.
