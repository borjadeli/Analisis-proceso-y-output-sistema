# SANM — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-17 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Sanmina es un EMS/ODM con sede en EE.UU. que en FY2026 (cerrado el 3-oct-2026) pasó a ser un integrador de racks de IA a partir de la compra del negocio de manufactura de ZT Systems a AMD. Revenue FY26: $14.53B (+79%). Cloud & AI: $9.25B (+198%). En Q4 ZT aportó $884M. ¿Por qué captura valor? Tiene manufactura de racks en EE.UU./México, integración vertical (PCB, backplanes, enclosures, cables) y es el socio de manufactura de AMD Helios, ganado con hyperscalers, labs de IA y OEMs. ¿Por qué capturaría POCO? En la integración de racks el poder de precio lo tienen el dueño de la plataforma (AMD/N

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 239887000.0
- **acciones**: 52782702.0
- **caja**: 1675641000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 418.736, 'base': 233.163, 'bear': 77.5093}, 'e_v': 240.6428, 'precio': 169.715, 'retorno_esperado': 0.1234, 'perdida_bear': -0.5433, 'horizonte': 3, 'exige_el_precio': 'rendir 12% a 3a pide ≤ $171.28; hoy $169.72 (retorno esperado 12%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2080000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 2400000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1400000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 3500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 660000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 2500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si en el 10-K FY2027 el operating income
  - **afirmacion**: Si en el 10-K FY2027 el operating income GAAP de FY2027 queda por debajo de $750M (es decir, el salto de revenue a ~$18.5B no se traduce en más ganancia que FY26), la tesis de mitad de ciclo cae: el revenue de IA es pass-through sin captura.
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 750000000.0
  - **fecha_limite**: 2027-12-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 171.2848
- **recorte**: 191.03
- **salida**: 332.4061

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Sanmina es un EMS/ODM con sede en EE.UU. que en FY2026 (cerrado el 3-oct-2026) pasó a ser un integrador de racks de IA a partir de la compra del negocio de manufactura de ZT Systems a AMD. Revenue FY26: $14.53B (+79%). Cloud & AI: $9.25B (+198%). En Q4 ZT aportó $884M. ¿Por qué captura valor? Tiene manufactura de racks en EE.UU./México, integración vertical (PCB, backplanes, enclosures, cables) y es el socio de manufactura de AMD Helios, ganado con hyperscalers, labs de IA y OEMs. ¿Por qué capturaría POCO? En la integración de racks el poder de precio lo tienen el dueño de la plataforma (AMD/NVIDIA) y el hyperscaler. Competidores como CLS, JBL, Foxconn, Quanta, Wiwynn y SMCI resuelven el mismo cuello. El margen operativo GAAP es de 4,7% (non-GAAP guiado en 7–7,5% para FY27), o sea que hoy captura volumen, no renta. El crecimiento del sector no es automáticamente capturable: depende de que gane plataformas (hoy tiene 2 aseguradas y una 3ª en discusión, fuera de la guía).


### Valuacion que exige el precio
A $170,12 el market cap es de $8.98B y el EV de $9.22B. Eso da EV/revenue de 0,63x y EV/GP de 6,6x. El FCF FY26 (~$540M) rinde ~6%. Con el EPS non-GAAP guiado para FY27 (punto medio $16.50) la acción cotiza a ~10,3x. El precio NO exige hipercrecimiento: alcanza con que la base FY27 (~$18.5B, margen non-GAAP ~7%) se sostenga como nivel de mitad de ciclo, con conversión de FCF de ~60–70% del resultado neto. Lo que sí exige es que el revenue de IA (~55–60% del total, concentrado en AMD/hyperscalers) no revierta a niveles pre-ZT. A 6–7x EBITDA de EMS estándar sobre EBITDA FY26 (~$0.9B) el precio queda cerca del valor; está descontando la guía, no el bull.


### Conviccion: 0.5


### Caja neta terminal: 600000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue Q4 FY2026 (trimestre cerrado el 3-oct-2026): $3.86B; margen operativo GAAP 6,0%, non-GAAP 9,0%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: Revenue: $3.86 billion ... GAAP operating margin: 6.0%
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue FY2026: $14.525B (vs $8.128B en FY2025, +78,7%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: Fiscal Year 2026 Financial Highlights
  - **source_date**: 2026-11-17
  - **known_at**: 2026-11-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 14525002000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Operating income GAAP FY2026: $681.5M (margen ~4,7%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: GAAP operating margin
  - **source_date**: 2026-11-17
  - **known_at**: 2026-11-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 681517000.0
  - **escala**: 
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Flujo de caja operativo FY2026: $944M; capex $404M → FCF de ~$540M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: Cash flow from operations
  - **source_date**: 2026-11-17
  - **known_at**: 2026-11-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 944094000.0
  - **escala**: 
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja al cierre de FY2026: $1.676B; deuda de largo plazo: $1.916B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: Ending cash and cash equivalents
  - **source_date**: 2026-11-17
  - **known_at**: 2026-11-17
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 1675641000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Guía FY2027: revenue de $17.5–19.5B, margen operativo non-GAAP de 7–7,5%, EPS non-GAAP de $15.50–17.50.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.benzinga.com/markets/equities/26/11/63078761/sanmina-surges-20-after-hours-as-q4-earnings-beat-estimates-fiscal-q1-outlook-tops-expectations
  - **cited_text**: the company expects revenue of $17.5 billion to $19.5 billion (midpoint at $18.5 billion), non-GAAP operating margin of 7% to 7.5%
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-10
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Cloud & AI Infrastructure FY2026: $9.25B (+198%). Guía de cloud & AI para FY27: ~$8.25B (systems).
  - **tipo**: declaracion_empresa
  - **source_url**: https://in.investing.com/news/stock-market-news/earnings-call-transcript-sanmina-tops-q4-2026-forecasts-shares-jump-20-93CH-5692201
  - **cited_text**: For fiscal 2027, you are guiding to a strong $8.25 billion of Cloud & AI Infrastructure revenue.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-10
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Sanmina ganó programas de AMD Helios con hyperscalers, labs de IA y OEMs. Tiene una 2ª plataforma que rampea en FY27; la 3ª no está en la guía.
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/sanm-q4-earnings-beat-estimates-120700252.html
  - **cited_text**: Sanmina secured business for AMD's Helios accelerated compute platform from hyperscalers, frontier AI laboratories and original equipment manufacturers.
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-10
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: FCF de Q3 FY2026: solo $24M (CFO $124M). El capital de trabajo absorbe caja en el ramp.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000036/sanmina_exx991xjune272026.htm
  - **cited_text**: Free cash flow(2): $24 million
  - **source_date**: 2026-07-27
  - **known_at**: 2026-07-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Rango de 52 semanas: $118.10–$288.68. Cerró en $149.64 antes del reporte de Q4 y subió ~20% after-hours.
  - **tipo**: hecho
  - **source_url**: https://www.benzinga.com/markets/equities/26/11/63078761/sanmina-surges-20-after-hours-as-q4-earnings-beat-estimates-fiscal-q1-outlook-tops-expectations
  - **cited_text**: Sanmina shares have traded between a 52-week high of $288.68 and a 52-week low of $118.10.
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-10
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Inventarios por $3.61B al cierre de FY26: alrededor de 25% de las ventas anuales, capital de trabajo intensivo.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
  - **cited_text**: Fiscal Year 2026 Financial Highlights
  - **source_date**: 2026-11-17
  - **known_at**: 2026-11-17
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C2
- C3
- C4
- C1

### bull
- **tesis**: Sanmina se vuelve el integrador de racks 'no taiwanés' de referencia, con manufactura en EE.UU./México que conviene ante aranceles y relocalización. AMD Helios + una 2ª plataforma + una 3ª llevan el revenue a ~$26B en FY2029. La integración vertical (PCB, enclosures) sube el margen EBITDA a ~8%. El mercado re-ratea de múltiplo EMS (6–7x) a múltiplo de infraestructura de IA (~10x), como pasó con CLS.
- **supuestos**:
  - Revenue FY2029 de ~$26B (CAGR ~21% desde $14.5B)
  - Margen EBITDA de 8% (non-GAAP op. de ~7,5% + D&A)
  - Múltiplo de salida 10x EV/EBITDA, en línea con CLS en ciclo alto
  - FCF acumulado de $1.8B tras el capital de trabajo del ramp; recompras por $600M
- **contraste_con_calculadoras**: El precio actual (~10x EV/EBITDA FY26 y ~10x P/E FY27) no exige el bull. El bull exige sostener ≥20% de CAGR por 3 años, algo que logra ~22% de las empresas (gr_sales_20_3y). Para un EMS con concentración de clientes esa tasa base debería verse con escepticismo.
- **evidencia**: []

### bear
- **tesis**: Sanmina pagó por un negocio (ZT) cuyo valor depende de que AMD gane share en aceleradores, y de que los hyperscalers no lleven la integración a ODMs taiwaneses (Quanta, Wiwynn, Foxconn) ni la hagan en casa. La integración de racks es un negocio de pass-through: el revenue infla pero el margen GAAP es de 4,7%. Si Helios no escala o un hyperscaler cambia de proveedor, el revenue de IA cae, el inventario de $3.6B se vuelve un riesgo de write-down y el múltiplo cae a 5–6x de un EMS cíclico. El drawdown desde $288 a $118 dentro del año muestra que el mercado ya dudó de esto una vez.
- **supuestos**:
  - Revenue FY2029 de ~$12B (pérdida parcial de programas de IA, vuelve a core + IA residual)
  - Margen EBITDA de 5,5%
  - Múltiplo 6x EV/EBITDA (EMS sin crecimiento)
  - El capital de trabajo libera caja: FCF acumulado de ~$600M
- **contraste_con_calculadoras**: En el bear el EV terminal es ~$4.0B contra $9.2B de hoy: el equity cae ~50%. No es pérdida total, porque el core EMS sigue generando caja y la deuda neta es baja (~$0.24B). El precio de hoy asume implícitamente que la guía FY27 es nivel recurrente, no pico.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q1 FY2027 (guía: $3.8–4.1B; cloud & AI systems $1.3–1.5B)
  - **fecha_esperada**: 2027-01-26
  - **tipo**: earnings
- [1]:
  - **descripcion**: Ramp de la 2ª plataforma de cómputo acelerado y despliegues de AMD Helios (MI450) en hyperscalers
  - **fecha_esperada**: 2027-06-30
  - **tipo**: producto
- [2]:
  - **descripcion**: Posible anuncio de la 3ª plataforma (hoy fuera de la guía)
  - **fecha_esperada**: 2027-07-31
  - **tipo**: contrato
- [3]:
  - **descripcion**: 10-K FY2027: confirma o no la guía de $17.5–19.5B
  - **fecha_esperada**: 2027-11-30
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción cotizó entre $118.10 y $288.68 en 52 semanas (caída de >50% desde el máximo antes del rebote post-Q4). No pude documentar con fuente la causa de la caída desde $288 (se habla de 'heavy selling pressure' previo al Q4); el movimiento >30% en 6 meses no está explicado.
    - **source_url**: https://www.benzinga.com/markets/equities/26/11/63078761/sanmina-surges-20-after-hours-as-q4-earnings-beat-estimates-fiscal-q1-outlook-tops-expectations
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [1]:
  - **tipo**: concentracion_cliente_plataforma
  - **severidad**: alta
  - **cita**:
    - **claim**: El crecimiento de IA depende de AMD Helios y de pocos hyperscalers/labs
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/sanm-q4-earnings-beat-estimates-120700252.html
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [2]:
  - **tipo**: conversion_caja
  - **severidad**: media
  - **cita**:
    - **claim**: FCF de Q3 FY26 de solo $24M; inventario de $3.6B
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000036/sanmina_exx991xjune272026.htm
    - **source_date**: 2026-07-27
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: brecha_gaap_nongaap
  - **severidad**: baja
  - **cita**:
    - **claim**: Margen operativo Q4 de 6,0% GAAP vs 9,0% non-GAAP (amortización de intangibles de ZT y costos de integración)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000897723/000089772326000044/sanmina_exx991xoctober32026.htm
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si en el 10-K FY2027 el operating income GAAP de FY2027 queda por debajo de $750M (es decir, el salto de revenue a ~$18.5B no se traduce en más ganancia que FY26), la tesis de mitad de ciclo cae: el revenue de IA es pass-through sin captura.
- **fecha_limite**: 2027-12-15
- **que_lo_mataria**: Operating income GAAP FY2027 < $750M (FY26: $681.5M)
- **id**: F-SANM-OPINC-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Margen operativo GAAP FY2027 de SANM vs Celestica y Jabil
  - **umbral**: SANM < 4,5% mientras CLS/JBL ≥ 5,5%
  - **comparador**: Celestica (CLS) y Jabil (JBL), mismo cuello de integración de racks/EMS
  - **fuente_medicion**: 10-K/10-Q en SEC EDGAR (XBRL OperatingIncomeLoss / Revenues) de SANM, CLS (40-F/6-K) y JBL
  - **accion_si_dispara**: Despertar al PM; recorte de 50% de la posición y revisión de la tesis de captura
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 750000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Cumplir la guía FY27 ($17.5–19.5B con margen non-GAAP de 7–7,5%) con conversión de FCF positiva, y rampear la 2ª plataforma de cómputo acelerado.
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: EBIT non-GAAP de ~$1.3B y EPS de ~$16.50 validan que el nivel post-ZT es recurrente. Con eso, el valor de mitad de ciclo se mueve al extremo alto de la banda.
- **independent_evidence**: Revenue de cloud & AI de $9.25B ya reportado en el 8-K (no es solo pipeline). Los programas de Helios ganados con hyperscalers/labs son declaración de la empresa. La guía FY27 quedó 11% por encima del consenso.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente financiado: CFO FY26 de $944M, caja de $1.68B, deuda neta de ~$0.24B. No necesita capital externo para el hito.
- **stress_funding_gap**: Bajo estrés (pérdida de programas) el capital de trabajo se libera y genera caja. El riesgo no es de financiamiento sino de write-downs de inventario.
- **subsequent_capital_need**: Capex de ~$400M/año más capital de trabajo del ramp, autofinanciable con el CFO.
- **dilution_exposure**: Baja: el conteo de acciones cayó 3,3% en 12 meses por recompras. No identifiqué convertibles (no verificado en la nota de deuda por límite de búsqueda).
- **price_implied_requirements**: A ~10x P/E FY27 y ~10x EV/EBITDA FY26, el precio exige que la guía FY27 sea sostenible (no pico), no un CAGR >20%. Sostener ≥20% de CAGR por 3 años (que es el bull) lo logra ~22% de las empresas.
- **dependencia_politica_publica**: Indirecta: los aranceles y la relocalización favorecen la manufactura en EE.UU./México. Si la política se revierte, se pierde una ventaja frente a los ODMs taiwaneses. No depende de subsidios.
- **critical_unverified_assumption**: Que los hyperscalers y AMD mantengan a Sanmina/ZT como integrador de Helios y de las plataformas siguientes, en lugar de migrar a ODMs taiwaneses o de integrar en casa.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el core EMS y el FCF (~$500M/año) sostienen el valor cerca del extremo bajo de la banda. Un retraso de 2 años erosiona el múltiplo pero no destruye capital, salvo que el retraso venga con exceso de inventario.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2080000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 8.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 2400000.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 7.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 3500000.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 660000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 5.5
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 2500000.0
  - **dilucion_sbc**: 0.03

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: valor por acción a mitad de ciclo (owner-FCF normalizado ~$550–750M × 12–14x, más/menos deuda neta)
- **metrica_obligatoria_bajo**: 125.0
- **metrica_obligatoria_alto**: 200.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 125.0
  - **valor_mitad_ciclo_alto**: 200.0
- **precio_referencia**: 170.12
- **financing_gap**: None
- **permanent_loss_mechanism**: Que la pérdida de las plataformas de IA (Helios u otras) deje a Sanmina con inventario y capacidad sobredimensionada, write-downs y un core EMS de bajo margen valuado a 5–6x EBITDA, sin recuperar el valor pagado por ZT.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.453e+10 ≈ 1.453e+10)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.815e+08 ≈ 6.815e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.441e+08 ≈ 9.441e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.676e+09 ≈ 1.676e+09)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea