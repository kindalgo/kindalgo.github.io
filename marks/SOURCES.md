# Platform marks

The two platform logos used in the footer are the platforms' own current files, not redrawings.
They are tinted to the site theme at render time (CSS mask, colour from `currentColor`), so the
files here keep their original artwork and their original brand fills.

| Mark | File | Source | Retrieved |
| --- | --- | --- | --- |
| Khamsat | `khamsat-logo.svg` | inline `<svg class="brand-logo">` on https://khamsat.com/ | 14 Dec 2026 |
| Mostaql | `mostaql-logo.svg` | https://ms.hsoubcdn.com/public/assets/images/custom/mostaql-logo-white.svg (the file mostaql.com loads) | 14 Dec 2026 |

Khamsat: the only change is an `xmlns` attribute added so the file can be used as a CSS mask;
the two paths (`logo-ink`, the wordmark, and `logo-five`, the numeral) are untouched.
Mostaql: the file is byte-identical to the one downloaded from hsoubcdn.
