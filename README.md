# Rules-2026-EN-CZ

Anglicko-český přehled **Pravidel florbalu 2026** pro výuku pravidel a odborné terminologie v angličtině.
English–Czech study material for the **Floorball Rules of the Game 2026**.

## Obsah · Contents

| Složka | Co obsahuje |
|---|---|
| `app/` | Webová aplikace: fulltextové vyhledávání (CZ i EN), seskupení podle následku přestupku (vhazování → trest do konce utkání), tahák přestupků, signály 801–923, slovníček EN–CZ. Bílá a modrá verze. |
| `pdf/` | Výukový přehled v PDF (A4, 64 stran): v pořadí IFF Rules of the Game, u každého bodu úplné anglické znění a pod ním české znění s výkladem. |
| `sources/` | Převedená pravidla v Markdownu: `pravidla-florbalu-2026.md` (CZ, vč. oprav z kap. 12) a `iff-rules-2026.md` (IFF). `**507.8**` = znění pravidla, řádky `>` = výklad. |
| `scripts/` | Skripty, které z `sources/` sestaví PDF i data aplikace. |

## Spuštění aplikace

Aplikace načítá `rules.json`, proto ji otevřete přes lokální server:

```bash
cd app
python3 -m http.server 8000
# http://localhost:8000
```

Vyhledávání nebere ohled na diakritiku a zvládá část českých koncovek („brankoviště“ najde i „brankovišti“). Číslo pravidla (`507`), bodu (`507.8`) nebo signálu (`912`) filtruje přímo. Každý bod má odkaz `#bod-507-8`.

## Sestavení PDF a dat

Potřeba: Python 3, Node.js a [Playwright](https://playwright.dev) s Chromiem.

```bash
python3 scripts/parse.py sources      # sources/*.md  -> build/data.json
python3 scripts/build_html.py         # -> build/guide.html, build/processed.json
node scripts/render.js                # -> pdf/Pravidla-florbalu-2026-EN-CZ-vyukovy-prehled.pdf
python3 scripts/build_app.py          # -> app/rules.json
```

Nadpisy jsou v písmu Geogrotesque, které v repozitáři není (viz `app/fonts/README.md`). Bez něj se použije záložní písmo.

## Zdroje · Sources

- **IFF Rules of the Game 2026**, Rules and Interpretations, valid from 1st July 2026. © International Floorball Federation.
- **Pravidla florbalu a jejich výklad**, edice 2026, Český florbal, platná od 1. 7. 2026, včetně kap. 12 Opravy pravidel (22. 6. 2026).

Rozhoduje české znění. Odchylky mezi zněními jsou v aplikaci i v PDF vyznačeny poznámkou u dotčeného bodu (např. 605.27 jen v českém znění, signály u 605.1–605.3, nadpis 613).

Kontakt k výkladu pravidel: pravidla@ceskyflorbal.cz
