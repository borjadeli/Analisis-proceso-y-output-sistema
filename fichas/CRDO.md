# CRDO — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Active electrical cables (AEC) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-16 · **Conocido hasta:** 2026-09-02 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Credo vende conectividad serial de alta velocidad para centros de datos de IA. El motor son los active electrical cables (AEC): cables de cobre con un DSP/retimer propio en cada punta, que conectan servidores con switches dentro del rack y entre racks cercanos a 400G/800G. Suma SerDes/DSP ópticos y, desde la compra de DustPhotonics por ~$1,3B (goodwill de $92,8M a $986,4M en el trimestre a ago-2026), entra en ópticos de silicon photonics de 800G/1,6T. Captura de valor: el DSP es silicio propio y Credo vende el cable completo, con margen bruto non-GAAP de ~68%. No se queda solo con el chip, com

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: -764258000.0
- **acciones**: 187951918.0
- **caja**: 764258000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 253.3685, 'base': 100.693, 'bear': 20.8854}, 'e_v': 91.0814, 'precio': 114.58, 'retorno_esperado': -0.0449, 'perdida_bear': -0.8177, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $45.28; hoy $114.58 (retorno esperado -4%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2700000000.0
  - **multiplo_salida**: 20.0
  - **anios**: 5
  - **prob**: 0.12
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1400000000.0
  - **multiplo_salida**: 15.0
  - **anios**: 5
  - **prob**: 0.53
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 375000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 5
  - **prob**: 0.35
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None

### Falsadores (ficha)
- [0]:
  - **id**: La tesis es que FY27 no es el pico: Cred
  - **afirmacion**: La tesis es que FY27 no es el pico: Credo sostiene un crecimiento fuerte con margen bruto non-GAAP ≥65%.
  - **metrica**: La tesis es que FY27 no es el pico: Credo sostiene un crecim
  - **operador**: None
  - **umbral**: None
  - **fecha_limite**: 2027-06-30
  - **tipo**: BLANDO
  - **consecuencia**: REVISION
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 45.2836
- **recorte**: 61.9885
- **salida**: 172.4383

### Factores de carga



---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-16


### Negocio y posicion en el cuello
Credo vende conectividad serial de alta velocidad para centros de datos de IA. El motor son los active electrical cables (AEC): cables de cobre con un DSP/retimer propio en cada punta, que conectan servidores con switches dentro del rack y entre racks cercanos a 400G/800G. Suma SerDes/DSP ópticos y, desde la compra de DustPhotonics por ~$1,3B (goodwill de $92,8M a $986,4M en el trimestre a ago-2026), entra en ópticos de silicon photonics de 800G/1,6T. Captura de valor: el DSP es silicio propio y Credo vende el cable completo, con margen bruto non-GAAP de ~68%. No se queda solo con el chip, como haría un proveedor de retimers (ALAB/SMTC). Ese margen es la prueba de que hoy captura valor y no el ensamblador del cable. Pero el cuello no es estructural para siempre. (a) Los hyperscalers (pocos clientes muy grandes) pueden pedir doble fuente o armar el AEC con DSP de terceros (Marvell/Broadcom y los retimers de ALAB/SMTC). (b) A 1,6T/3,2T el alcance del cobre se achica y la óptica co-empaquetada (CPO) o la LPO pueden reemplazar los AEC. La compra de DustPhotonics es justamente la cobertura contra (b). El crecimiento del sector (capex de IA) no equivale a crecimiento capturable: la acción cayó de $308,67 (máximo de 52 semanas) a $131,51 aunque los resultados siguen subiendo, y eso sugiere que el mercado descuenta un acantilado de share o de precio que no pude documentar.


### Valuacion que exige el precio
EV de $23,95B: 17,9x el revenue FY26 y ~9,6x el revenue FY27 que proyecta la empresa (~$2,5B, declaración, no hecho). FCF yield de 1,65% sobre números trailing. Para un retorno de ~10% anual a 5 años, el EV terminal tiene que llegar a ~$38–39B. A 18x EBITDA eso es ~$2,1B de EBITDA: ~$4,7B de revenue con ~45% de margen. Implica ~28% CAGR desde FY26, pero solo ~17% CAGR entre FY27 y FY31 si FY27 se cumple. El precio no exige un milagro; exige que FY27 no sea el pico (que no haya acantilado de share o de ASP de los AEC) y que el margen bruto se sostenga en ~65%+. La caída de 57% indica que el mercado asigna alta probabilidad justamente a ese pico.


### Conviccion: 0.4


### Caja neta terminal: 2000000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue FY2026 (cerrado 2-may-2026) de $1.335,1M, +205,7% vs FY2025 ($436,8M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026043303/crdo-20260502.htm
  - **cited_text**: In fiscal year 2026, CRDO's revenue was $1.34 billion, an increase of 205.68% compared to the previous year's $436.78 million.
  - **source_date**: 2026-06-15
  - **known_at**: 2026-06-15
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1335.116
  - **escala**: M
  - **periodo**: FY
- [1]:
  - **claim_id**: c2
  - **contenido**: Revenue del 1T FY27 (cerrado 1-ago-2026) de $479,0M, +9,6% trimestral y +114,7% interanual; margen bruto GAAP 64,5% y non-GAAP 68,0%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
  - **cited_text**: Revenue of $479.0 million, grew by 9.6% quarter over quarter and 114.7% year over year GAAP gross margin of 64.5% and non-GAAP gross margin of 68.0%
  - **source_date**: 2026-09-02
  - **known_at**: 2026-09-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 479.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Resultado operativo FY2026 de $445,0M y flujo operativo de $464,3M con capex de $57,3M: el negocio se autofinancia (FCF ≈ $407M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026043303/crdo-20260502.htm
  - **cited_text**: Operating income FY2026 445,005 (thousands); net cash provided by operating activities 464,292 (thousands)
  - **source_date**: 2026-06-15
  - **known_at**: 2026-06-15
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 445.005
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: c4
  - **contenido**: Goodwill de $986,4M al 1-ago-2026, contra $92,8M al 2-may-2026, por una adquisición en el trimestre (DustPhotonics).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
  - **cited_text**: The carrying value of goodwill as of August 1, 2026 and May 2, 2026 was $ 986.4million and $ 92.8million, respectively.
  - **source_date**: 2026-09-02
  - **known_at**: 2026-09-02
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: c5
  - **contenido**: Caja más inversiones de corto plazo de $764,3M al cierre del 1T FY27; la caja bajó a $467M para financiar la adquisición de DustPhotonics por ~$1,3B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
  - **cited_text**: Ending cash and short-term investment balance of $764.3 million
  - **source_date**: 2026-09-02
  - **known_at**: 2026-09-02
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 466.869
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: Guía de la empresa para el 2T FY27 (a 31-oct-2026): revenue de $525–535M y margen bruto non-GAAP de 67–69%.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.stocktitan.net/sec-filings/CRDO/8-k-credo-technology-group-holding-ltd-reports-material-event-99b3ff2c24b5.html
  - **cited_text**: For the second quarter of fiscal 2027, Credo expects revenue between $525 million and $535 million.
  - **source_date**: 2026-09-01
  - **known_at**: 2026-09-01
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: La empresa proyecta que el revenue de FY27 crecerá más de 85% (≈$2,5B).
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/does-credos-525m-535m-revenue-125700034.html
  - **cited_text**: fiscal 2027 revenues projected to rise more than 85%
  - **source_date**: 2026-10-14
  - **known_at**: 2026-10-14
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: La acción cerró en $131,51 el 13-nov-2026, con un rango de 52 semanas de $86,49–$308,67: −57% desde el máximo.
  - **tipo**: hecho
  - **source_url**: https://stockanalysis.com/stocks/crdo/
  - **cited_text**: 131.51 -8.30 (-5.94%) At close: Nov 13, 2026 ... 52-Week Range · 86.49 - 308.67
  - **source_date**: 2026-11-13
  - **known_at**: 2026-11-16
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Caída intradía de ~25% el 5-nov-2026 (máximo $149,45 el 4-nov, mínimo $110,83 el 5-nov) sin catalizador identificado en mi búsqueda.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/CRDO/history/
  - **cited_text**: Nov 5, 2026 | 129.90 | 130.16 | 110.83 | 112.33
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-16
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Hipótesis: la concentración en pocos hyperscalers es alta (en filings previos, un cliente superaba el 50% del revenue); no la verifiqué para el 1T FY27.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
  - **cited_text**: no verificado en esta sesión
  - **source_date**: 2026-09-02
  - **known_at**: 2026-11-16
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3

### bull
- **tesis**: Los AEC se vuelven el estándar de interconexión dentro del rack y entre racks cercanos para clusters de IA en 800G y 1,6T. Credo mantiene el liderazgo de DSP y la venta del cable completo con margen bruto de ~65–68%. DustPhotonics agrega revenue óptico de 1,6T, así que la transición a óptica deja de ser amenaza y pasa a ser opcionalidad. Revenue de ~$6B a FY31 con margen EBITDA de 45%.
- **supuestos**:
  - El revenue de FY27 llega a ≥$2,5B (+85%) y FY28 crece ≥30%
  - El margen bruto non-GAAP se mantiene ≥65% pese a la entrada de una segunda fuente
  - Suma ≥2 hyperscalers nuevos relevantes y baja la concentración del principal
  - El óptico (DustPhotonics) aporta >$1B de revenue a FY31
- **contraste_con_calculadoras**: Desde FY26 ($1,335B), llegar a $6B en 5 años es ~35% CAGR. La tasa base gr_sales_30_5y da ~6% de probabilidad. Con 20x sobre $2,7B de EBITDA (EV de $54B) más caja, el MOIC queda en ~2,2–2,4x. La P(bull) de 12% está en 2x la tasa base, justificada solo porque FY27 ya está guiado en ~+85% (el primer año del CAGR está casi asegurado).
- **evidencia**: []

### bear
- **tesis**: FY27 es el pico del ciclo AEC. Los hyperscalers exigen segunda fuente o integran el DSP con Marvell/Broadcom o retimers de ALAB/SMTC, y el ASP y el margen se comprimen. A 1,6T/3,2T, la CPO/LPO reemplaza al cobre en los tramos donde hoy gana Credo. La adquisición de ~$1,3B termina en deterioro del goodwill. El revenue vuelve a ~$1,5B con margen EBITDA de ~25%. La caída de −57% desde el máximo es el mercado anticipando esto.
- **supuestos**:
  - El principal cliente reduce su share o cambia a otro proveedor en FY28
  - El margen bruto cae a <55%
  - DustPhotonics no logra ramps relevantes de 1,6T
  - Múltiplo de chip commoditizado: ~10x EBITDA
- **contraste_con_calculadoras**: $375M de EBITDA × 10 = $3,75B de EV, más ~$1,5B de caja neta, sobre ~216M de acciones diluidas ≈ $24/acción. MOIC ≈ 0,2x. El downside no está acotado por la caja: la caja neta es apenas ~3% del market cap. El bear no requiere quiebra, solo normalizar el múltiplo de una empresa de chips cíclica.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del 2T FY27 (trimestre a 31-oct-2026) contra la guía de $525–535M y GM 67–69%, más la guía del 3T. Clave para ver si el sell-off de nov-2026 tenía fundamento
  - **fecha_esperada**: 2026-12-03
  - **tipo**: earnings
- [1]:
  - **descripcion**: Resultados del 3T FY27 y lectura de concentración por cliente en el 10-Q
  - **fecha_esperada**: 2027-03-05
  - **tipo**: earnings
- [2]:
  - **descripcion**: Ramps de producción de ópticos de 800G/1,6T (DustPhotonics) en nuevos clientes durante FY27
  - **fecha_esperada**: 2027-06-30
  - **tipo**: producto
- [3]:
  - **descripcion**: 10-K FY27: revenue anual, GM y test de deterioro del goodwill de DustPhotonics
  - **fecha_esperada**: 2027-06-20
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: La acción cayó de $308,67 (máximo de 52 semanas) a $131,51 (−57%), con un desplome intradía de ~25% el 5-nov-2026, mientras los resultados reportados y la guía siguen creciendo. No pude identificar la causa (¿pérdida de share en un hyperscaler, competencia, guía de un tercero?) porque se me agotó el cupo de búsquedas.
    - **source_url**: https://finance.yahoo.com/quote/CRDO/history/
    - **source_date**: 2026-11-06
    - **verification**: media_report
- [1]:
  - **tipo**: adquisicion_grande_goodwill
  - **severidad**: media
  - **cita**:
    - **claim**: El goodwill pasó de $92,8M a $986,4M en un trimestre (DustPhotonics, ~$1,3B) y hay $379M de intangibles que se amortizan en ~5 años: riesgo de integración y de deterioro.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
    - **source_date**: 2026-09-02
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: concentracion_clientes
  - **severidad**: media
  - **cita**:
    - **claim**: Dependencia histórica de pocos hyperscalers (un cliente por encima del 50% en ejercicios previos). No re-verificada para el 1T FY27.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
    - **source_date**: 2026-09-02
    - **verification**: analyst_prior
- [3]:
  - **tipo**: brecha_gaap_nongaap
  - **severidad**: baja
  - **cita**:
    - **claim**: Utilidad neta GAAP de $129,4M contra non-GAAP de $236,3M en el 1T FY27: SBC y amortización relevantes.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001807794/000162828026060111/crdo-20260801.htm
    - **source_date**: 2026-09-02
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: La tesis es que FY27 no es el pico: Credo sostiene un crecimiento fuerte con margen bruto non-GAAP ≥65%.
- **fecha_limite**: 2027-06-30
- **que_lo_mataria**: Si el 10-K FY27 muestra revenue <$2,2B (vs >85% guiado ≈ $2,5B), o si la guía del 1T FY28 implica caída secuencial, o si el GM non-GAAP del 4T FY27 es <62%: el cuello AEC se está liberando (segunda fuente o reemplazo óptico) y la tesis cae.
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual del revenue de Credo en el 4T FY27 contra el crecimiento interanual del revenue de Astera Labs (ALAB) en su trimestre calendario comparable, más el margen bruto non-GAAP de Credo
  - **umbral**: Crecimiento interanual de Credo <50% y menor que el de ALAB, o GM non-GAAP <62%
  - **comparador**: Astera Labs (ALAB), proveedor de retimers/conectividad para los mismos hyperscalers, como proxy de la demanda de conectividad eléctrica de IA. Si ALAB crece y Credo no, es pérdida de share, no ciclo
  - **fuente_medicion**: 10-K FY27 de Credo y 10-Q/10-K de ALAB en sec.gov (revenue y gross margin reportados)
  - **accion_si_dispara**: Bajar a watchlist y cerrar la posición; revisar el deterioro del goodwill de DustPhotonics
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: None
- **operador**: None
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: REVISION

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el revenue de FY27 llegue a ~$2,5B con GM ≥65% y que la guía de FY28 confirme crecimiento (y no el pico), más ramps ópticos de 1,6T en nuevos clientes.
- **months_to_inflection**: 8
- **fundamental_impact_if_successful**: Con ~$2,5B de revenue y ~45% de margen operativo non-GAAP, el EV/EBITDA forward cae a ~20x o menos. Si se demuestra que hay crecimiento después de FY27, se revierte el castigo de −57%.
- **independent_evidence**: Los resultados reportados en SEC (FY26 de $1,335B, 1T FY27 de $479M con +115% interanual) y la guía del 2T de $525–535M muestran demanda real de hyperscalers. No tengo evidencia independiente de share futuro ni de la causa de la caída de nov-2026.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Completa: el negocio genera caja (CFO FY26 $464M, 1T FY27 $90M) y tiene $764M de liquidez. No necesita capital externo para llegar al hito.
- **stress_funding_gap**: Ninguno relevante. Aun si el revenue cae 50%, la estructura de costos (~$95M de opex non-GAAP por trimestre) se cubre con margen bruto.
- **subsequent_capital_need**: Bajo. La única fuente de dilución es SBC (~3–4% anual) y eventuales M&A pagados en acciones.
- **dilution_exposure**: Dilución de 4,05% en 12 meses, sobre todo SBC y adquisición. Estimo ~15% acumulada a 5 años.
- **price_implied_requirements**: El EV de $23,95B exige ~$4,7B de revenue a FY31 con ~45% de margen EBITDA para rendir ~10% anual: ~17% CAGR desde FY27 o ~28% desde FY26. Sostener ≥20% CAGR por 5 años lo logra ~12% de las empresas (gr_sales_20_5y). Es exigente pero no extremo, porque FY27 ya está guiado.
- **dependencia_politica_publica**: Baja. Riesgo indirecto por controles de exportación de EE.UU./China y aranceles, dado que la empresa está domiciliada en Cayman y opera en Asia.
- **critical_unverified_assumption**: Que los hyperscalers principales no lleven sus AEC a una segunda fuente o a óptica (CPO/LPO) en la generación de 1,6T, y que la caída de nov-2026 no refleje ya esa pérdida.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde: la empresa sigue siendo rentable y generando caja, así que no hay riesgo de dilución por financiamiento. Pero en una acción con múltiplo de crecimiento, dos años de meseta en FY28–29 implican compresión del múltiplo hacia 12–15x EBITDA y retorno cercano a cero o negativo en el período, aunque no destrucción de capital.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2700000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 20.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 5
  - **prob**: 0.12
  - **ancla_tasa_base**: gr_sales_30_5y
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 15.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 5
  - **prob**: 0.53
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 375000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 25.0
  - **anios**: 5
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.335e+09 ≈ 1.335e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.79e+08 ≈ 4.79e+08)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.45e+08 ≈ 4.45e+08)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.669e+08 ≈ 4.669e+08)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_30_5y' no verificada contra la fuente — informa, no gatea