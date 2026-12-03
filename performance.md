# Performance de carteras sombra

Indice base 100 al inicio. Retorno diario = sum(peso_ayer * (precio_hoy/precio_ayer - 1)).

Carteras: `pm` (el sistema), `pm_solo_en_zona` (solo entradas en zona), `opus_solo` (un Opus+web sin comite), `ew_pass` (equal-weight del universo), `spy`, y ETFs tematicos.


| cartera | desde | hasta | NAV (base 100) | retorno % |
|---|---|---|---|---|
| `pm_solo_en_zona` | 2026-11-25 | 2026-12-03 | 100.00 | +0.00% |
| `pm` | 2026-10-28 | 2026-12-03 | 98.87 | -1.13% |
| `opus_solo` | 2026-10-28 | 2026-12-02 | 97.79 | -2.21% |
| `spy` | 2026-10-28 | 2026-12-03 | 95.71 | -4.29% |
| `ew_pass` | 2026-10-28 | 2026-12-03 | 93.35 | -6.65% |
| `etf_ura` | 2026-10-28 | 2026-12-03 | 85.87 | -14.13% |
| `etf_copx` | 2026-10-28 | 2026-12-03 | 83.94 | -16.06% |
| `etf_smh` | 2026-10-28 | 2026-12-03 | 83.00 | -17.00% |
| `etf_ita` | 2026-10-28 | 2026-12-03 | 35.39 | -64.61% |

> Nota: el indice es una aproximacion (rebalanceo diario a los pesos del snapshot). Para P&L fiel ver el ledger paper (`paper_v2.db`, tablas `nx_fill`/`nx_cash_movimiento`).