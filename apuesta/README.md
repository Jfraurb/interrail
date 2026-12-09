# Apuesta Arsenal - Real Madrid

Tracker en directo de una apuesta combinada de 12 selecciones (Arsenal - Real Madrid, 9 dic 2026, 21:00).

- `index.html`: la app (HTML estático, sin build).
- `data.json`: estado del partido. La página lo lee cada 20 s; cada push a `main` redespliega en Vercel.

Campos de `data.json`: `period` (pre/1H/HT/2H/FT), `minute`, `hg`, `ag`, `c1h`, `cards`, `bell`, `vini`, `court`, `gk1`, `gk2`, `c2h`, `mbap`, `gyok`, `updated` (ms epoch).
