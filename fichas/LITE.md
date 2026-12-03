# LITE — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-26 · **Conocido hasta:** 2026-11-03 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Lumentum (LITE) fabrica láseres InP/EML, transceptores y componentes ópticos (200G/lane, CPO/láseres para co-packaged optics, OCS) para datacenters de IA, más telecom e industrial. El cuello es la capacidad de láseres de fosfuro de indio de alta velocidad: hay pocos proveedores calificados (LITE, Coherent, Broadcom y japoneses), las fabs tardan años y la calificación con NVIDIA y los hyperscalers es pegajosa. Por qué LITE captura valor (y no solo el sector): (1) el margen bruto non-GAAP pasó a ~53% y la guía de margen operativo non-GAAP es de 45-46%, lo que muestra poder de precio y no solo vo

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.06
- **deuda_neta**: -1940300000.0
- **acciones**: 90700000.0
- **caja**: 1979600000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 778.9044, 'base': 342.5533, 'bear': 63.5318}, 'e_v': 381.8857, 'precio': 629.445, 'retorno_esperado': -0.1534, 'perdida_bear': -0.8991, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $251.10; hoy $629.45 (retorno esperado -15%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 13000000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 9000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8500000000.0
  - **multiplo_salida**: 4.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 4500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 4000000000.0
  - **multiplo_salida**: 2.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.07

### Falsadores (ficha)
- [0]:
  - **id**: La demanda de láseres para IA y la captu
  - **afirmacion**: La demanda de láseres para IA y la captura de LITE siguen: los ingresos trimestrales se mantienen ≥US$1,3B en el trimestre fiscal que cierra en marzo de 2027 (reportado ~mayo de 2027).
  - **metrica**: revenue_q
  - **operador**: <
  - **umbral**: 1300000000.0
  - **fecha_limite**: 2027-05-31
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 251.096
- **recorte**: 303.1532
- **salida**: 618.3194

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-26


### Negocio y posicion en el cuello
Lumentum (LITE) fabrica láseres InP/EML, transceptores y componentes ópticos (200G/lane, CPO/láseres para co-packaged optics, OCS) para datacenters de IA, más telecom e industrial. El cuello es la capacidad de láseres de fosfuro de indio de alta velocidad: hay pocos proveedores calificados (LITE, Coherent, Broadcom y japoneses), las fabs tardan años y la calificación con NVIDIA y los hyperscalers es pegajosa. Por qué LITE captura valor (y no solo el sector): (1) el margen bruto non-GAAP pasó a ~53% y la guía de margen operativo non-GAAP es de 45-46%, lo que muestra poder de precio y no solo volumen; (2) NVIDIA, el cliente que domina el cuello, puso US$2B en preferidas a $695,31 y firmó un compromiso de compra plurianual. Eso es capital del cliente para asegurarse oferta, y prueba que el escaso es LITE. Riesgo estructural: el mismo cliente puede integrarse verticalmente o diversificarse (Coherent, fabs asiáticas, CPO con láseres externos de otros), y la capacidad que todos están agregando puede liberar el cuello en 2028+. El crecimiento del capex de IA NO es todo capturable: la parte transceptor es más commoditizable que el láser.


### Valuacion que exige el precio
EV ≈ US$41,3B según el pack. Ojo: el pack muestra deuda de largo plazo de solo US$39M, así que el EV NO incluye ~US$2,0B de convertibles remanentes (muy in-the-money) ni las preferidas de NVIDIA. El EV económico ronda los US$43-45B. Contra la guía del Q2 anualizada (ingresos ~US$6,4B, EBIT non-GAAP ~US$2,9B), eso es ~6,7x ventas y ~15x EBIT non-GAAP run-rate. Contra el GAAP trailing es caro (EV/ventas FY26 13,7x; FCF yield 0,69%). Qué exige el precio: sostener un run-rate ≥US$6B y márgenes operativos ≥40% por 3+ años sin una reversión cíclica. Con un múltiplo terminal de ~12x EBIT (el de un proveedor de hardware maduro), hace falta un EBIT de ~US$3,7B, es decir ventas de ~US$9-10B al 38% de margen hacia FY29: ~20-25% de CAGR desde el run-rate actual. Lo logra ~22% de las empresas en 3 años (gr_sales_20_3y). El FCF actual es mínimo por el capex: el precio paga ganancias que todavía no se convirtieron en caja.


### Conviccion: 0.5


### Caja neta terminal: 4500000000.0 · Dilucion esperada %: 0.06


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos del Q1 FY27 (trimestre al 26-sep-2026): US$1,26B; ganancia neta GAAP de US$360,3M (US$3,54 por acción); un año antes fueron US$533,8M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026068655/lite_ex991xq1fy27.htm
  - **cited_text**: Net revenue for the first quarter of fiscal year 2027 was $1.26 billion, with GAAP net income of $360.3 million
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1262600000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Ganancia operativa GAAP del Q1 FY27 ≈ US$359,8M (margen operativo GAAP 28,5%; non-GAAP 42,3%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026068655/lite_ex991xq1fy27.htm
  - **cited_text**: GAAP operating margin of 28.5%; Non-GAAP operating margin of 42.3%
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 359800000.0
  - **escala**: 
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Ingresos FY26 (al 27-jun-2026): US$3,014B (+83% interanual).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026057358/lite-20260627.htm
  - **cited_text**: results for its fiscal fourth quarter and full fiscal year ended June 27, 2026
  - **source_date**: 2026-08-17
  - **known_at**: 2026-08-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3014000000.0
  - **escala**: 
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Guía del Q2 FY27: ingresos de US$1,575-1,625B, margen operativo non-GAAP de 45-46%, EPS non-GAAP de US$5,90-6,20.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investor.lumentum.com/financial-news-releases/news-details/2026/Lumentum-Announces-First-Quarter-of-Fiscal-Year-2027-Financial-Results/default.aspx
  - **cited_text**: Forecasting second quarter of fiscal year 2027 revenue of $1.575 billion to $1.625 billion; non-GAAP operating margin of 45.0% to 46.0%
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Pérdida neta GAAP del Q4 FY26 de US$7,2B, por un cargo no-cash de US$7,8B por extinción de deuda al equitizar convertibles.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026055726/lite_ex991xq4fy26.htm
  - **cited_text**: contributed to a one-time, non-cash loss on debt extinguishment of $7.8 billion
  - **source_date**: 2026-08-17
  - **known_at**: 2026-08-17
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: En el Q4 FY26 se emitieron ~10,6M de acciones a cambio de US$264,8M / US$650,4M / US$209,7M de principal de las notas 2026, 2028 y 2029.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026057358/lite-20260627.htm
  - **cited_text**: we issued an aggregate of approximately 10.6 million shares of our common stock in exchange for approximately $264.8 million, $650.4 million, and $209.7 million
  - **source_date**: 2026-08-17
  - **known_at**: 2026-08-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Precios de conversión al 26-sep-2026: notas 2032 US$187,77; notas 2029 US$69,54; notas 2028 US$131,03.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026069615/lite-20260926.htm
  - **cited_text**: 2032 Notes — Conversion price (in usd per share) — as of 2026-09-26 ... 187.77/share
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Principal original de los convertibles al 28-jun-2025: notas 2026 US$1.050M, 2028 US$861M, 2029 US$603,7M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026030777/lite-20260328.htm
  - **cited_text**: Principal — as of 2025-06-28, Debt Instrument: 2026 Notes, Long-term Debt, Type: Convertible notes: $1,050,000,000
  - **source_date**: 2026-05-01
  - **known_at**: 2026-05-01
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Emitió US$1,265B en notas convertibles al 0,375% con vencimiento en 2032 y entró en operaciones de capped call (el precio tope no se pudo recuperar en esta investigación).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1633978/000119312525198329/d863090d8k.htm
  - **cited_text**: issued $1.265 billion in aggregate principal amount of its 0.375% Convertible Senior Notes due 2032
  - **source_date**: 2025-09-08
  - **known_at**: 2025-09-08
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: NVIDIA invirtió US$2B en 2.876.415 acciones preferidas convertibles Serie A a US$695,31 (convertibles 1:1) y firmó un compromiso de compra plurianual de varios miles de millones.
  - **tipo**: hecho
  - **source_url**: https://convergedigest.com/lumentum-expands-u-s-photonics-manufacturing-with-north-carolina-facility/
  - **cited_text**: purchase of 2,876,415 shares of Series A Convertible Preferred Stock at $695.31 per share, convertible one-for-one into common stock
  - **source_date**: 2026-07-28
  - **known_at**: 2026-07-28
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Caja + inversiones de corto plazo de ~US$2,0B al cierre del Q1 FY27.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026068655/lite_ex991xq1fy27.htm
  - **cited_text**: The Company held $2.0 billion in total cash, cash equivalents, and short-term investments
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Caja operativa del Q1 FY27: US$267,7M, con capex de US$229,8M → FCF ≈ US$38M. El capex se come casi toda la caja operativa.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026069615/lite-20260926.htm
  - **cited_text**: cash_used_ops_q = 267.7M; capex_q = 229.8M (XBRL 10-Q Q1 FY27)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 267700000.0
  - **escala**: 
  - **periodo**: Q
- [12]:
  - **claim_id**: C13
  - **contenido**: Según el CFO, la equitización redujo la deuda en US$1,1B, ~35% de la deuda convertible: quedan ~US$2,0B de convertibles (inferido).
  - **tipo**: declaracion_empresa
  - **source_url**: https://404kresearch.substack.com/p/lumentum-fiscal-2026-fourth-quarter
  - **cited_text**: This action reduced the company's debt by $1.1 billion, equivalent to approximately 35% of outstanding convertible debt.
  - **source_date**: 2026-08-12
  - **known_at**: 2026-08-12
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: Acciones en circulación: 90,7M contra 70,9M un año antes (+28%), por conversiones y canjes de notas.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026069615/lite-20260926.htm
  - **cited_text**: shares_outstanding 90.7M (2026-09-26) vs 70.9M (1y prior)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 90700000.0
  - **escala**: 
  - **periodo**: instant

### tesis_claims_soporte
- C1
- C2
- C3
- C6
- C7

### bull
- **tesis**: LITE es el proveedor de láseres InP de alta velocidad con más ventaja en el momento de máxima escasez. El paso a 200G/lane y luego a CPO y OCS mantiene el cuello en el láser, no en el módulo. El compromiso de compra de NVIDIA más los US$2B de capital aseguran volumen y financian la fab de EE.UU. Los ingresos pasan del run-rate de ~US$6,4B a US$12-14B en FY29 con margen operativo ~40%, y a ~15x EBIT el equity duplica o más.
- **supuestos**:
  - El capex de IA de hyperscalers sigue creciendo hasta 2028 sin una pausa mayor a 2 trimestres
  - El margen operativo non-GAAP se mantiene ≥40% aunque Coherent y otros sumen capacidad de EML/CW
  - CPO adopta láseres externos de LITE (y NVIDIA no los internaliza)
  - Los convertibles se liquidan sin dilución adicional mayor a ~15M de acciones
- **contraste_con_calculadoras**: El bull exige ventas de ~US$13B en 3 años (~60% de CAGR desde FY26 y ~27% desde el run-rate de la guía). Es más agresivo que gr_sales_20_3y (~22%), por eso asigno P(bull)=0,25 (≈1,1x la tasa base). El EV de salida bull (~US$78B) sobre ~108M de acciones fully diluted da un MOIC de ~1,7-1,9x en 3 años.
- **evidencia**: []

### bear
- **tesis**: Es un pico cíclico de óptica, como en 2000 y 2018. Lumentum tiene historia de boom-bust. Los ingresos se triplicaron en un año por escasez de EML; cuando entra la capacidad nueva (Coherent, Broadcom, fabs chinas y japonesas, más la propia de LITE) y el capex de IA se digiere, los precios caen y el margen vuelve a 15-20%. NVIDIA diversifica proveedores o internaliza láseres para CPO. Además, el inventario de US$808M y el capex de ~US$900M anualizado quedan como capacidad ociosa. El mercado vuelve a pagar 2-3x ventas sobre ~US$4B.
- **supuestos**:
  - Digestión del capex de IA en 2027-28 o cambio de arquitectura (más cobre o LPO) que reduce el contenido óptico por GPU
  - Competidores califican EML de 200G/lane en 2027 y erosionan precio
  - El margen operativo vuelve a ~15% y las ventas caen a ~US$4B
  - Las conversiones remanentes ya diluyeron; no hay recompras
- **contraste_con_calculadoras**: Valor bear: ~2x sobre US$4B = EV de US$8B, más ~US$2,5B de caja neta, sobre ~105M de acciones → ~US$100/acción. Es ~-80% desde US$476, o sea que el precio actual no tiene piso de balance: el book es de US$4,6B contra un market cap de US$43B. P(bear)=0,25: los ciclos ópticos históricos (2001, 2019, 2023) castigaron igual de fuerte.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q2 FY27 frente a la guía (US$1,575-1,625B y margen operativo de 45-46%) y guía del Q3
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: Liquidación al vencimiento de las notas 2026 (in-the-money, conversión ~US$99): dilución neta
  - **fecha_esperada**: 2026-12-15
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Guías de capex 2027 de Microsoft, Alphabet, Amazon y Meta (resultados del Q4 2026)
  - **fecha_esperada**: 2027-02-05
  - **tipo**: otro
- [3]:
  - **descripcion**: Ramp de láseres para CPO y OCS con NVIDIA; avance de la fab de EE.UU. (North Carolina)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude reconstruir la trayectoria del precio de los últimos 6 meses (se agotó el límite de búsquedas). NVIDIA compró preferidas a US$695,31 en marzo de 2026 y el precio hoy es US$476,58: sugiere una caída mayor al 30% desde máximos que no puedo explicar con evidencia.
    - **source_url**: https://convergedigest.com/lumentum-expands-u-s-photonics-manufacturing-with-north-carolina-facility/
    - **source_date**: 2026-07-28
    - **verification**: hypothesis
- [1]:
  - **tipo**: dilucion
  - **severidad**: media
  - **cita**:
    - **claim**: Acciones +28% interanual por canjes de convertibles (10,6M de acciones solo en el Q4 FY26). Quedan ~US$2B de convertibles in-the-money.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026057358/lite-20260627.htm
    - **source_date**: 2026-08-17
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: calidad_ganancias_fcf
  - **severidad**: media
  - **cita**:
    - **claim**: El FCF del Q1 FY27 fue ~US$38M contra ~US$360M de EBIT GAAP: el capex y el inventario (US$808M) absorben la caja.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001633978/000162828026069615/lite-20260926.htm
    - **source_date**: 2026-11-03
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: concentracion_cliente
  - **severidad**: media
  - **cita**:
    - **claim**: Alta dependencia de NVIDIA y de pocos hyperscalers; NVIDIA es a la vez cliente, accionista preferido y posible integrador vertical.
    - **source_url**: https://finance.yahoo.com/news/why-lumentum-lite-down-5-061644254.html
    - **source_date**: 2026-03-12
    - **verification**: media_report
- [4]:
  - **tipo**: instrumentos_incompletos
  - **severidad**: baja
  - **cita**:
    - **claim**: No verifiqué el precio tope del capped call de las notas 2032 ni el principal remanente exacto de las notas 2026; los estimé a partir del 10-K y del call.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1633978/000119312525198329/d863090d8k.htm
    - **source_date**: 2025-09-08
    - **verification**: hypothesis

### falsador
- **afirmacion**: La demanda de láseres para IA y la captura de LITE siguen: los ingresos trimestrales se mantienen ≥US$1,3B en el trimestre fiscal que cierra en marzo de 2027 (reportado ~mayo de 2027).
- **fecha_limite**: 2027-05-31
- **que_lo_mataria**: Ingresos trimestrales (revenue_q) menores a US$1,3B en el Q3 FY27: implicaría una caída de ≥18% contra la guía del Q2 y señalaría el giro cíclico o la pérdida de participación.
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Capex agregado guiado para 2027 por MSFT+GOOGL+AMZN+META frente al capex real de 2026
  - **umbral**: crecimiento interanual guiado < 0%
  - **comparador**: capex agregado real de 2026 de los 4 hyperscalers
  - **fuente_medicion**: 10-K/10-Q y earnings calls de los hyperscalers (enero-febrero y abril de 2027)
  - **accion_si_dispara**: Revisión con el PM; si coincide con revenue_q < US$1,3B, salida
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_q
- **operador**: <
- **umbral**: 1300000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Sostener ingresos de ≥US$1,5B por trimestre con margen operativo non-GAAP ≥45% en el Q2-Q3 FY27, más los primeros volúmenes del compromiso de compra de NVIDIA (CPO/OCS).
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Confirma un run-rate de ventas de ≥US$6B y de EBIT de ~US$2,8-3B: valida que el precio actual (~15x EBIT run-rate) no descuenta un pico.
- **independent_evidence**: Inversión de US$2B de NVIDIA a US$695/acción y compromiso de compra multianual. La guía de capex 2026 de los hyperscalers sigue en alza (referencia externa no verificada en esta sesión).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente cubierta: liquidez de ~US$2,0B, EBIT positivo y capex financiado con la caja operativa. No necesita capital externo para llegar al hito.
- **stress_funding_gap**: Bajo estrés (ventas -40%), el capex comprometido de la fab y ~US$2B de convertibles (principal pagadero en caja al vencer 2028/2029/2032) podrían presionar la liquidez, pero hay margen: no hay gap inmediato.
- **subsequent_capital_need**: Bajo: la expansión se financia con FCF. Riesgo de refinanciar convertibles 2028-2032 si la acción cae por debajo de los precios de conversión.
- **dilution_exposure**: Convertibles remanentes ~US$2B (conversión US$69-188, muy in-the-money: ~14-16M de acciones if-converted) más las preferidas de NVIDIA (2,88M de acciones, conversión US$695, fuera del dinero). Dilución de los últimos 12 meses: 28%.
- **price_implied_requirements**: Requiere ~20-25% de CAGR de ventas desde el run-rate por 3 años con margen operativo ≥38% y sin reversión cíclica. Tasa base: ~22% de las empresas sostiene ≥20% de CAGR por 3 años (gr_sales_20_3y); la reversión de márgenes domina (margin_expand_5y ~20%).
- **dependencia_politica_publica**: Baja. La fab de EE.UU. puede tener incentivos estatales, pero la tesis no depende de subsidios. Hay exposición a controles de exportación y aranceles (China como cliente y como competidor).
- **critical_unverified_assumption**: Que el láser InP siga siendo el cuello hasta 2028 y que la capacidad nueva de los competidores no erosione precios y márgenes antes de que LITE amortice su capex.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (pausa de capex de IA en 2027-28 y reanudación en 2029), el precio de hoy, que paga márgenes pico, probablemente cae 50-70% en el bache (precedentes de 2001, 2019 y 2023). La empresa sobrevive (caja, EBIT positivo), pero el retorno a 3 años de quien compra hoy sería negativo o nulo. El atraso destruye retorno, no la empresa.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 13000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 9000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8500000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 4.0
  - **margen_terminal_pct**: 33.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 4500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 4000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.0
  - **margen_terminal_pct**: 15.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.07

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.263e+09 ≈ 1.263e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.598e+08 ≈ 3.598e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.014e+09 ≈ 3.014e+09)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.677e+08 ≈ 2.677e+08)
- [12]:
  - **claim_id**: C13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [13]:
  - **claim_id**: C14
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.07e+07 ≈ 9.07e+07)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea