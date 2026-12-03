# NVT — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Liquid cooling: CDUs, manifolds, cold plates · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-10-30 · **Visto hasta:** None


## Tesis (resumen de la ficha)

nVent (NVT) es un fabricante de equipos eléctricos de conexión y protección: gabinetes Hoffman/Schroff, enfriamiento líquido para data centers (CDUs, manifolds, racks), distribución de energía (Avail EPG desde 2025 y Maverick Power desde el 1/10/2026, a $1,75B), y además fijaciones y térmico industrial. En Q3 2026 vendió $1,515B (+44% orgánico) con margen ajustado de 22,1%. La dirección dice que en 2026 data center supera los $2B, más de un tercio de las ventas.

El cuello de botella es el enfriamiento líquido. Que nVent capture ese valor no está garantizado. Su ventaja real es otra: puede int

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 1982500000.0
- **acciones**: 161598060.0
- **caja**: 185100000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 250.8416, 'base': 144.2913, 'bear': 51.267}, 'e_v': 137.6941, 'precio': 119.758, 'retorno_esperado': 0.0476, 'perdida_bear': -0.5719, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $90.54; hoy $119.76 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2470000000.0
  - **multiplo_salida**: 16.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: 3300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 900000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1800000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 2400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1200000000.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 3000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 950000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 450000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si las ventas trimestrales (revenue_q) d
  - **afirmacion**: Si las ventas trimestrales (revenue_q) del Q2 2027, que se reportan cerca del 31/7/2027, son menores a $1.400M (caída interanual contra los ~$1,5B de Q2 2026, aun con Maverick consolidado), la tesis de crecimiento capturable del data center cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1400000000.0
  - **fecha_limite**: 2027-08-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 90.5361
- **recorte**: 109.306
- **salida**: 199.1261

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
nVent (NVT) es un fabricante de equipos eléctricos de conexión y protección: gabinetes Hoffman/Schroff, enfriamiento líquido para data centers (CDUs, manifolds, racks), distribución de energía (Avail EPG desde 2025 y Maverick Power desde el 1/10/2026, a $1,75B), y además fijaciones y térmico industrial. En Q3 2026 vendió $1,515B (+44% orgánico) con margen ajustado de 22,1%. La dirección dice que en 2026 data center supera los $2B, más de un tercio de las ventas.

El cuello de botella es el enfriamiento líquido. Que nVent capture ese valor no está garantizado. Su ventaja real es otra: puede integrar enfriamiento, distribución de energía y gabinetes con escala de fabricación y canal global. Pero el diseño lo fijan los hyperscalers y las arquitecturas de referencia de NVIDIA, que compran a varios proveedores. Además compite con jugadores grandes: Vertiv, Schneider/Motivair, CoolIT, Boyd. Hoy captura bien porque la demanda supera a la capacidad. Riesgo estructural: si la capacidad de CDUs se normaliza, el cuello se libera y el margen vuelve a niveles de industrial (~18-20%).

Ojo: no hay que confundir el crecimiento del capex de IA con crecimiento que nVent pueda capturar. Una parte del +44% viene de una cartera de pedidos alimentada por escasez.


### Valuacion que exige el precio
Market cap de $16,8B. EV del pack ~$18,7B, que sube a ~$19,5-20B si se suma la deuda de Maverick (estimación).

Ventas 2026 estimadas en ~$5,7B (Q1 ~1,2 + Q2 ~1,5 + Q3 1,515 + Q4 con Maverick). Contra eso, el precio implica ~3,4x EV/ventas y ~13-14x EV/EBITDA forward (EBITDA ajustado estimado ~$1,45B), unas 19-20x el EPS ajustado 2026 (~$5,3-5,4).

El FCF yield trailing del pack, 2,2%, mide FY2025 y subestima: el FCF de 2026 corre bastante más alto.

Qué exige el precio: más o menos sostener el nivel de 2026 sin colapso de margen, con crecimiento de un dígito alto. No hace falta otro +40%, pero sí que el pico de capex de IA no revierta. Un EBITDA que vuelva a niveles de 2025 (~$0,8-0,9B) a 10-12x implicaría -40/-50%.


### Conviccion: 0.45


### Caja neta terminal: -1400000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Ventas Q3 2026 de $1,5B, +44% reportado y orgánico; EPS GAAP $1,23 (+68%), EPS ajustado $1,52 (+67%); guía FY2026 elevada otra vez.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1720635/000162828026068391/q32026nvtpressrelease.htm
  - **cited_text**: Reported sales of $1.5 billion, both reported and organic sales up 44%
  - **source_date**: 2026-10-30
  - **known_at**: 2026-10-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1514.9
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Resultado operativo GAAP Q3 2026 de $282,3M (XBRL del 10-Q del período cerrado el 30/9/2026).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
  - **cited_text**: Quarterly Report on Form 10-Q ... for the Period Ended September 30, 2026
  - **source_date**: 2026-10-30
  - **known_at**: 2026-10-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 282.3
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Q2 2026: ventas de $1,5B, +53% reportado y +47% orgánico; la empresa subió la guía de ventas y EPS del año.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026051203/q22026nvtpressrelease.htm
  - **cited_text**: Reported sales of $1.5 billion up 53%, organically up 47%
  - **source_date**: 2026-07-31
  - **known_at**: 2026-07-31
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: c4
  - **contenido**: Ventas FY2025 de $3.893M, +29,5% contra los $3.006M de FY2024.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
  - **cited_text**: SEC XBRL companyfacts Revenues FY2025 3,893.1M
  - **source_date**: 2026-02-17
  - **known_at**: 2026-02-17
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3893.1
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: c5
  - **contenido**: El 17/9/2026 firmó un nuevo Term Loan Agreement y enmendó su línea de crédito; ambos ligados al financiamiento de Maverick.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
  - **cited_text**: Term Loan Agreement, dated September 17, 2026, among nVent Electric plc, nVent Finance S.à r.l.
  - **source_date**: 2026-10-30
  - **known_at**: 2026-10-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: c6
  - **contenido**: Compra de Maverick Power (plataforma de distribución de energía para data centers) por $1,75B, pagada con caja y deuda nueva; cerró el 1/10/2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.nvent.com/press-releases/press-release-details/2026/nVent-to-Acquire-Maverick-Power/default.aspx
  - **cited_text**: nVent expects to fund the acquisition with a combination of available cash on hand and new debt.
  - **source_date**: 2026-08-24
  - **known_at**: 2026-08-24
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: La dirección espera ventas de data center por encima de $2B en 2026; el enfriamiento líquido es el motor principal.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-nvent-electric-q2-2026-beats-estimates-raises-outlook-93CH-4828684
  - **cited_text**: Data center demand remained a major driver, with expected 2026 sales above $2 billion.
  - **source_date**: 2026-07-31
  - **known_at**: 2026-07-31
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Margen operativo ajustado Q3 2026 de 22,1% (+190 pb); los productos nuevos aportaron ~30 puntos del crecimiento.
  - **tipo**: declaracion_empresa
  - **source_url**: https://in.investing.com/news/stock-market-news/earnings-call-transcript-nvent-tops-q3-2026-estimates-but-shares-fall-93CH-5670029
  - **cited_text**: New products contributed approximately 30 points to our sales growth
  - **source_date**: 2026-10-30
  - **known_at**: 2026-10-30
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: La acción cayó tras el beat de Q3. Morningstar: "las expectativas estaban demasiado estiradas". El 24/11 cerró en $104,58 (-6,6%); mínimo de 52 semanas $93,22. Baird bajó su precio objetivo de $200 a $125 (23/11), lo que sugiere una caída grande desde los máximos.
  - **tipo**: hecho
  - **source_url**: https://www.morningstar.com/stocks/xnys/nvt/quote
  - **cited_text**: Results Outperformed Prior Guidance, but Expectations Were Too Stretched
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Deuda de largo plazo al 30/9/2026 de $2.167,6M, antes de la deuda del cierre de Maverick (1/10).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
  - **cited_text**: XBRL LongTermDebt 2,167.6M at 2026-09-30
  - **source_date**: 2026-10-30
  - **known_at**: 2026-10-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 2167.6
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- c1
- c2
- c3
- c4

### bull
- **tesis**: nVent se consolida como proveedor integral de infraestructura física para data centers de IA: enfriamiento líquido, distribución de energía (EPG + Maverick) y gabinetes. El paso de racks de ~130kW a racks de 600kW+ hace obligatorio el enfriamiento líquido y suma contenido en dólares por MW. Los productos nuevos, ~30 puntos del crecimiento, más la palanca operativa llevan el margen EBITDA a ~26%. Las ventas llegan a ~$9,5B en 2029 (~18% CAGR desde ~$5,7B). Con la baja de ~40-50% desde máximos, la acción cotiza a ~19x un EPS que todavía crece al 50%+.
- **supuestos**:
  - El capex de IA de los hyperscalers sigue creciendo hasta 2028.
  - El enfriamiento líquido pasa a ser estándar en los racks nuevos y nVent mantiene su share frente a Vertiv/Schneider.
  - Maverick y EPG se integran sin destruir margen.
  - Margen EBITDA del 26% en 2029 y múltiplo de salida 16x.
- **contraste_con_calculadoras**: El bull exige ~18% CAGR de ventas por 3 años desde una base que ya saltó 44%. La tasa base gr_sales_20_3y (~22%) apoya una P(bull) de ~0,2. El pack muestra crecimiento de 29,5% en FY2025, y 2026 corre por encima de 40%: el momentum es real, pero la reversión a la media está en contra.
- **evidencia**: []

### bear
- **tesis**: El salto de 2026 es una cartera de pedidos inflada por escasez en un pico de ciclo, no ventas recurrentes. El enfriamiento líquido se commoditiza: las arquitecturas de referencia de NVIDIA y los hyperscalers compran a varios proveedores, y entran Vertiv, Schneider/Motivair y fabricantes asiáticos. Cuando el capex de IA se digiere en 2027-28, data center (más de un tercio de las ventas) cae y el margen vuelve a ~19%. La empresa queda con más deuda por Maverick (~$1,75B a múltiplo de pico) y con goodwill+intangibles de ~$4,4B expuestos a deterioros. La caída de la acción tras un beat-and-raise es la señal de que el mercado ya ve el pico.
- **supuestos**:
  - Las ventas de 2029 bajan a ~$5,0B: el data center se corrige ~30% y el industrial queda plano.
  - Margen EBITDA del 19% y múltiplo de 10x, de industrial maduro.
  - Deuda neta de ~$2,2B al terminal: el FCF se va en dividendos y en repagar la deuda de las adquisiciones.
- **contraste_con_calculadoras**: La deuda de largo plazo es de $2,17B antes de Maverick, y goodwill+intangibles suman $4,43B (pack) contra un market cap de $16,8B. Un EV de ~$9,5B menos la deuda deja unos $45/acción: -55%. En este escenario la caja no limita la caída; lo que hay es apalancamiento.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4/FY2026 y guía 2027: lo clave es el crecimiento orgánico guiado para data center y las órdenes contra ventas
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Guías de capex 2027 de los hyperscalers (MSFT/GOOGL/AMZN/META) en sus resultados de enero-febrero
  - **fecha_esperada**: 2027-02-05
  - **tipo**: otro
- [2]:
  - **descripcion**: Primeros trimestres con Maverick consolidado: margen e integración
  - **fecha_esperada**: 2027-05-01
  - **tipo**: earnings
- [3]:
  - **descripcion**: Lanzamiento y ramp de la plataforma modular de enfriamiento líquido
  - **fecha_esperada**: 2027-06-30
  - **tipo**: producto

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción tocó un mínimo de 52 semanas de $93,22 y Baird recortó su objetivo de $200 a $125, señal de una caída de más del 30% en 6 meses pese a un beat-and-raise en Q3. No pude identificar del todo la causa: la búsqueda se cortó por límite de herramientas. Hipótesis: expectativas estiradas y/o miedo a un pico del capex de IA.
    - **source_url**: https://www.morningstar.com/stocks/xnys/nvt/quote
    - **source_date**: 2026-11-24
    - **verification**: media_report
- [1]:
  - **tipo**: apalancamiento_por_MA
  - **severidad**: media
  - **cita**:
    - **claim**: Maverick por $1,75B pagado con caja y deuda nueva (term loan del 17/9/2026), sobre una deuda de largo plazo de $2,17B; compra hecha a múltiplos de pico del ciclo.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
    - **source_date**: 2026-10-30
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: concentracion_ciclica
  - **severidad**: media
  - **cita**:
    - **claim**: Ventas de data center por encima de $2B en 2026 (más de un tercio del total), según la dirección; alta dependencia del capex de IA.
    - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-nvent-electric-q2-2026-beats-estimates-raises-outlook-93CH-4828684
    - **source_date**: 2026-07-31
    - **verification**: media_report
- [3]:
  - **tipo**: dato_pack_desactualizado
  - **severidad**: baja
  - **cita**:
    - **claim**: La caja y la liquidez del pack ($185M) son de 2024-02; el RPO es de 2018. No reflejan el balance actual después de Maverick.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001720635/000162828026068596/nvt-20260930.htm
    - **source_date**: 2026-10-30
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si las ventas trimestrales (revenue_q) del Q2 2027, que se reportan cerca del 31/7/2027, son menores a $1.400M (caída interanual contra los ~$1,5B de Q2 2026, aun con Maverick consolidado), la tesis de crecimiento capturable del data center cae.
- **fecha_limite**: 2027-08-15
- **que_lo_mataria**: Una caída interanual de las ventas con Maverick ya consolidado implica una caída orgánica fuerte, del orden de -15%: es decir, que 2026 fue un pico de cartera de pedidos y no un nivel sostenible.
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Diferencia entre el crecimiento orgánico interanual de ventas de nVent y el de Vertiv (VRT), el comparable líder en enfriamiento líquido
  - **umbral**: nVent más de 15 pp por debajo de Vertiv durante 2 trimestres consecutivos
  - **comparador**: Crecimiento orgánico de Vertiv Holdings reportado en sus 8-K trimestrales
  - **fuente_medicion**: Press releases de resultados (8-K Ex.99.1) de NVT y VRT en sec.gov
  - **accion_si_dispara**: Despertar al PM: posible pérdida de share en enfriamiento líquido; revisar o recortar 50%
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1400000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía 2027 (febrero 2027) que confirme crecimiento orgánico del data center y órdenes por encima de las ventas, con Maverick integrado sin erosionar el margen
- **months_to_inflection**: 3
- **fundamental_impact_if_successful**: Confirmaría que el EPS de ~$5,3+ es una base y no un pico. A ~19x, eso sostendría el precio y le daría recorrido si 2027 crece más de 10%.
- **independent_evidence**: Dos trimestres seguidos con +44-47% orgánico y beats contra el consenso, reportados en 8-K en sec.gov. El crecimiento es amplio, en todos los verticales y geografías. La demanda de enfriamiento líquido también la confirman terceros (los pares del sector).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: la empresa genera FCF (más de $167M solo en Q2 2026) y no necesita capital externo para el hito.
- **stress_funding_gap**: No hay brecha de caja. Bajo estrés, el riesgo es de apalancamiento (deuda post-Maverick de ~$3B+) y de covenants, no de liquidez.
- **subsequent_capital_need**: Bajo. El capex es moderado (~$93M en FY2025, que subiría con la expansión de capacidad de enfriamiento líquido). Las adquisiciones adicionales son opcionales.
- **dilution_exposure**: Baja: la dilución a 12 meses es de -0,08% (hay recompras netas) y no hay convertibles ni warrants conocidos.
- **price_implied_requirements**: Mantener EBITDA de ~$1,4-1,5B con crecimiento de un dígito alto. No exige un CAGR heroico, pero sí que no haya reversión del ciclo de capex de IA. La reversión a la media de márgenes pico pesa (margin_expand_5y ~20%).
- **dependencia_politica_publica**: Baja. Es demanda privada (hyperscalers y colocation); los permisos de energía y redes son un riesgo indirecto.
- **critical_unverified_assumption**: Que el enfriamiento líquido de nVent mantenga share y margen cuando la capacidad del sector se normalice; es decir, que no se commoditice frente a Vertiv/Schneider/proveedores de bajo costo.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el negocio industrial y el FCF sostienen el valor y no hay riesgo de financiamiento. El costo sería un múltiplo comprimido a ~15-16x y un retorno de un dígito durante la espera, más el riesgo de que la deuda de Maverick pese. Es resistente al atraso, aunque no a un pico de ciclo.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2470000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: 26.0
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 3300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 900000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 24.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 2400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1200000000.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 3000000.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 950000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 19.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 450000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5


---
## VERIFICADOR

**Veredicto:** review


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.515e+09 ≈ 1.515e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.823e+08 ≈ 2.823e+08)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.893e+09 ≈ 3.893e+09)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
- central c3: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea