# facety — série přednášek

Web: https://kryštof.pešek.com/facety/ · Repo: https://github.com/K0F/facety

| # | Přednáška | Složka |
|---|-----------|--------|
| I | Friendly Fire (mediální archeologie, Vašulkovi) | [github.com/K0F/friendlyfire](https://github.com/K0F/friendlyfire), `/friendlyfire/` |
| II | Fraktální facety, Kofův biject a turbulence (21. 12. 2026) | `01_fraktalni_facety/` |
| III | Zvuk jako geometrie prostoru: od bytu ke katedrále sv. Víta (24. 12. 2026, 40 min) | `02_zvuk_a_geometrie_prostoru/` |

Každá přednáška: `slides.html` (katalogová prezentace), `slides.tex|pdf` (Beamer, XeLaTeX), `SPEAKER_NOTES.md` + `speaker_notes.tex|pdf`.

Článek ke II.: `konzdat/clanky/40_fraktalni_facety_pohodli_vesmiru_a_kofuv_biject/`.

Nasazení: `git push` → post-receive hook na boxC (`~/repos/facety.git`) vyexportuje `main` do `/var/www/html/kryštof/facety/`.

CC0 1.0 · --τέχνη & kof
