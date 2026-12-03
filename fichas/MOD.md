# MOD — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Chillers, torres de enfriamiento, HVAC industrial · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-11-04 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Modine (en proceso de cambiar de nombre a Modexus Solutions) es, desde el spin-off de Performance Technologies (combinado con Gentherm vía Reverse Morris Trust el 2026-10-01), un pure-play térmico con dos segmentos: Data Centers (chillers, CRAH/fan walls, coolant distribution para hyperscalers/colos) y Commercial HVAC. En el Q2 FY27 (sep-2026), Data Centers fue el 44% de las ventas: $439,7M, +95% interanual. La captura de valor es parcial. Modine vende hardware ingenieril a clientes concentrados y muy poderosos (hyperscalers), compite con Vertiv, Schneider, Carrier, Trane y Johnson Controls, y

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 526800000.0
- **acciones**: 53196918.0
- **caja**: 150600000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 395.1831, 'base': 224.0841, 'bear': 69.8486}, 'e_v': 228.3, 'precio': 147.84, 'retorno_esperado': 0.1559, 'perdida_bear': -0.5275, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $150.11; hoy $147.84 (retorno esperado 16%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1330000000.0
  - **multiplo_salida**: 16.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 935000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 650000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 456000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 250000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 100000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si el trimestre fiscal que cierra el 202
  - **afirmacion**: Si el trimestre fiscal que cierra el 2027-03-31 (reportado ~mayo de 2027) muestra ventas trimestrales por debajo de $950M para la empresa remanente, el crecimiento de DC guiado (+80-90%) no se materializó y la tesis de crecimiento cae.
  - **metrica**: revenue_q
  - **operador**: <
  - **umbral**: 950000000.0
  - **fecha_limite**: 2027-06-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 150.1109
- **recorte**: 181.2319
- **salida**: 313.7091

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
Modine (en proceso de cambiar de nombre a Modexus Solutions) es, desde el spin-off de Performance Technologies (combinado con Gentherm vía Reverse Morris Trust el 2026-10-01), un pure-play térmico con dos segmentos: Data Centers (chillers, CRAH/fan walls, coolant distribution para hyperscalers/colos) y Commercial HVAC. En el Q2 FY27 (sep-2026), Data Centers fue el 44% de las ventas: $439,7M, +95% interanual. La captura de valor es parcial. Modine vende hardware ingenieril a clientes concentrados y muy poderosos (hyperscalers), compite con Vertiv, Schneider, Carrier, Trane y Johnson Controls, y el cuello térmico se puede liberar por otro camino: liquid cooling directo al chip, que favorece a los fabricantes de CDU/cold plates, o ampliaciones de capacidad de los competidores. La prueba de que no captura todo el valor: en el Q2 la margen bruta cayó 160 pb a 20,7% con ventas +35%, así que el crecimiento del sector no se tradujo en poder de precio. Ventajas: capacidad instalada en EE.UU. y Europa, libro de pedidos récord (más de $1B de órdenes en un trimestre) y foco total después del spin. El precio de hoy ($136) incluye una prima por un reporte de prensa (13-nov-2026) de que Samsung Electronics estaría negociando adquirir la empresa; no hay transacción anunciada.


### Valuacion que exige el precio
Market cap de $7,25B y EV de ~$7,8B (deuda neta de ~$574M). Contra el punto medio de la guía FY27 de EBITDA ajustado ($485M, que es guía de la empresa), cotiza a ~16x EV/EBITDA. Contra las ventas anualizadas de la empresa remanente (~$4,0B), el múltiplo es ~1,9-2,0x EV/ventas. El FCF yield es de 1,45% (pack). Para que el precio rinda ~10% anual sin depender de una OPA, hace falta un EBITDA de ~$0,9-1,0B al FY30 con un múltiplo de 12-13x. Eso equivale a ~20% CAGR de ventas por 3 años, con margen EBITDA de ~17%, frente al ~12% actual. La tasa base (gr_sales_20_3y) es de ~22%. Además, el precio incorpora una prima por la eventual compra de Samsung (+28% en un día), que no está anunciada.


### Conviccion: 0.4


### Caja neta terminal: -100000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Ventas netas del Q2 FY27 (trimestre al 2026-09-30) de $994,4M, +35% interanual
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
  - **cited_text**: Net sales of $994.4 million increased $255.5 million, or 35 percent, from the prior year
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 994.4
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Ventas del segmento Data Centers de $439,7M vs $225,0M un año antes (+95%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
  - **cited_text**: Data Centers segment sales were $439.7 million, compared with $225.0 million one year ago
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: Resultado operativo del Q2 de $97,8M, +33%
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
  - **cited_text**: Operating income increased 33 percent to $97.8 million
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 97.8
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Margen bruta de 20,7% en el Q2 (−160 pb); utilidad bruta de $205,4M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
  - **cited_text**: Gross profit increased 25 percent to $205.4 million and gross margin decreased by 160 basis points to 20.7 percent
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 205.4
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: Caja de $150,6M, deuda total de $724,3M y deuda neta de $573,7M (+$210,9M contra el cierre del FY26)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
  - **cited_text**: Cash and cash equivalents totaled $150.6 million as of September 30, 2026. Net debt was $573.7 million
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 150.6
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: El spin-off de Performance Technologies y su combinación con Gentherm (Reverse Morris Trust) se completaron el 2026-10-01
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122523/mod-20260930x10q.htm
  - **cited_text**: On October 1, 2026, the Company and Gentherm Incorporated (“Gentherm”) completed the previously-announced spin-off of its Performance Technologies business
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Gentherm emitió 23.735.961 acciones a los accionistas de Modine registrados al 2026-09-28 (≈0,45 acciones THRM por acción MOD), lo que explica parte de la caída del precio
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000903129/000119312526428998/thrm-20260930.htm
  - **cited_text**: The Company issued 23,735,961 shares of the Company’s common stock, no par value ... to the Modine shareholders of record
  - **source_date**: 2026-11
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Guía FY27: EBITDA ajustado de $470-500M, ventas de Data Centers +80-90% y Commercial HVAC +10-15%
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/mod-q2-earnings-call-highlights-140000436.html
  - **cited_text**: Adjusted EBITDA guidance of $470 million to $500 million implies growth exceeding 50%.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-25
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Cuarto trimestre consecutivo de órdenes récord en data centers, por primera vez más de $1B en un trimestre
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9170847/modine-manufacturing-mod-posts-95-data-center-revenue-surge-backlog-hits-record
  - **cited_text**: fourth consecutive quarter of record orders and surpassing $1 billion in quarterly order intake
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: La acción cayó ~24% después del Q2 (BPA ajustado de $1,35 vs $1,42 esperado)
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-modine-posts-mixed-q2-2026-results-as-shares-sink-24-93CH-5000744
  - **cited_text**: adjusted earnings of $1.35 a share below the $1.42 Wall Street expected
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: La acción subió 27,86% el 2026-11-13 (cierre $135,66) por reportes de que Samsung negocia adquirirla; no hay transacción anunciada
  - **tipo**: hecho
  - **source_url**: https://www.tradingview.com/symbols/NYSE-MOD/
  - **cited_text**: surging 27.86% following reports that Samsung Electronics is in talks to acquire the company, although no transaction has been announced
  - **source_date**: 2026-11-13
  - **known_at**: 2026-11-25
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: c12
  - **contenido**: Ventas FY26 de $3.181,1M vs $2.583,5M en el FY25 (+23%), consolidado previo al spin
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926066795/mod-20260331x10k.htm
  - **cited_text**: MODINE MANUFACTURING COMPANY 10-K fiscal year ended March 31, 2026
  - **source_date**: 2026-05-27
  - **known_at**: 2026-05-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3181.1
  - **escala**: M
  - **periodo**: FY
- [12]:
  - **claim_id**: c13
  - **contenido**: El 18-nov-2026 la empresa anunció objetivos de largo plazo hasta el FY29 con crecimiento de ventas y expansión de márgenes, liderados por Data Centers
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9208629/modine-manufacturing-co-mod-sets-ambitious-revenue-growth-targets-through-2029
  - **cited_text**: announced long-term financial objectives projecting robust revenue growth and margin expansion through fiscal 2029
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3
- c4
- c5
- c6

### bull
- **tesis**: Modine es un proveedor de térmica para data centers con capacidad en EE.UU. y Europa y órdenes récord (>$1B por trimestre). Después del spin es un pure-play: la guía es DC +80-90% en el FY27. Si los márgenes se recuperan cuando se normalice el ramp de plantas nuevas, el EBITDA podría más que duplicarse al FY30. Encima, un comprador estratégico (Samsung) le pone un piso al valor.
- **supuestos**:
  - Ventas FY30 de ~$7B (≈20%+ CAGR), con DC mayor al 60% del mix
  - Margen EBITDA del 19%: recupera margen bruta >23% al bajar los costos de ramp
  - Capex de hyperscalers en IA sostenido hasta 2029
  - Múltiplo de salida de 16x EBITDA, en línea con pares térmicos de crecimiento (Vertiv)
  - Sin emisión de acciones; capex financiado con FCF
- **contraste_con_calculadoras**: El bull exige un EBITDA de $1,33B, ~2,7x el punto medio de la guía FY27, y ~20%+ CAGR de ventas por 3 años (tasa base ~22%, gr_sales_20_3y). Con 16x y caja neta positiva, el MOIC ronda 2,8x. Le asigno una P(bull) de 0,25, cerca de la tasa base: no la supera porque la margen va en la dirección contraria.
- **evidencia**: []

### bear
- **tesis**: Modine es un fabricante de equipos HVAC con clientes muy concentrados y sin poder de precio: las ventas suben 35% pero la margen bruta cae 160 pb y la deuda neta sube $211M en dos trimestres. El cuello térmico lo capturan Vertiv, Schneider, Trane y los proveedores de liquid cooling directo al chip. Si el capex de IA se desacelera o los hyperscalers re-licitan, los pedidos caen y la acción vuelve a un múltiplo de HVAC industrial, sin la prima de OPA.
- **supuestos**:
  - Ventas FY30 de ~$3,8B: la empresa remanente casi no crece después de un pico en el FY27-28
  - Margen EBITDA del 12%: competencia de precios y absorción de costos fijos de las plantas nuevas
  - Múltiplo de 9x EBITDA, un múltiplo de HVAC/industrial cíclico
  - El rumor de Samsung no se concreta
  - FCF acumulado bajo por capital de trabajo (inventarios de ~$700M)
- **contraste_con_calculadoras**: EBITDA de ~$456M × 9 = EV de ~$4,1B; menos ~$0,4B de deuda neta da un equity de ~$3,7B, ≈ −49% frente a hoy. Hoy el precio exige 16x sobre la guía, así que solo con la compresión de múltiplo a 9-10x el valor cae ~40%. La caja no acota la caída: el negocio genera caja pero está apalancado ~1,2x.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q3 FY27: órdenes y margen bruta de DC
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: Confirmación o desmentida de una oferta de Samsung Electronics
  - **fecha_esperada**: 2027-03-31
  - **tipo**: otro
- [2]:
  - **descripcion**: Resultados del FY27 y guía del FY28 (prueba de los objetivos al FY29)
  - **fecha_esperada**: 2027-05-27
  - **tipo**: earnings
- [3]:
  - **descripcion**: Ramp de las capacidades nuevas de DC en EE.UU. y su efecto en margen
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: compresion_margen
  - **severidad**: media
  - **cita**:
    - **claim**: Margen bruta del Q2 a 20,7% (−160 pb) pese a ventas +35%
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
    - **source_date**: 2026-11-03
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: apalancamiento_creciente
  - **severidad**: media
  - **cita**:
    - **claim**: Deuda neta de $573,7M, +$210,9M desde el cierre del FY26
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122032/mod-ex99d1.htm
    - **source_date**: 2026-11-03
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: precio_sostenido_por_rumor
  - **severidad**: alta
  - **cita**:
    - **claim**: +27,86% en un día por un reporte de talks con Samsung, sin transacción anunciada
    - **source_url**: https://www.tradingview.com/symbols/NYSE-MOD/
    - **source_date**: 2026-11-13
    - **verification**: media_report
- [3]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: En 6 meses la acción pasó de ~$280-290 (ventas de un director) a un mínimo de ~$88 el 5-nov y hoy a $136. Lo explican parcialmente la distribución de ~0,45 acciones de THRM por acción, la caída de 24% post-Q2 y el rumor de Samsung. No pude verificar el valor de las acciones THRM distribuidas ni el resto de la caída (límite de búsqueda).
    - **source_url**: https://seekingalpha.com/symbol/MOD
    - **source_date**: 2026-07-17
    - **verification**: search_summary
- [4]:
  - **tipo**: base_no_comparable
  - **severidad**: baja
  - **cita**:
    - **claim**: Las cifras FY del pack (revenue $3,18B, OI $342M) incluyen Performance Technologies, ya escindido el 2026-10-01; la base del negocio remanente es menor
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000067347/000110465926122523/mod-20260930x10q.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el trimestre fiscal que cierra el 2027-03-31 (reportado ~mayo de 2027) muestra ventas trimestrales por debajo de $950M para la empresa remanente, el crecimiento de DC guiado (+80-90%) no se materializó y la tesis de crecimiento cae.
- **fecha_limite**: 2027-06-15
- **que_lo_mataria**: revenue_q < $950M en el Q4 FY27, o margen bruta de DC sin recuperar con órdenes en caída secuencial
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento orgánico interanual de ventas de DC de Modine vs. el crecimiento orgánico de Vertiv (principal par térmico de DC)
  - **umbral**: El crecimiento de DC de Modine queda más de 10 pp por debajo del de Vertiv en 2 trimestres consecutivos
  - **comparador**: Vertiv Holdings (VRT), crecimiento orgánico de ventas en Americas/térmica
  - **fuente_medicion**: Segment reporting del 10-Q/10-K de Modine en sec.gov vs. 10-Q y earnings release de Vertiv
  - **accion_si_dispara**: Recortar la posición al 50% y revisar la tesis de captura de valor
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_q
- **operador**: <
- **umbral**: 950000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Recuperación de la margen bruta de DC (vuelta a ≥22% consolidada) con órdenes sostenidas por encima de $1B/trimestre, visible en los resultados del FY27
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Valida la guía de EBITDA FY27 de $470-500M y el camino a los objetivos del FY29; el EBITDA podría llegar a ~$0,9-1,0B al FY30
- **independent_evidence**: Capex de hyperscalers en IA récord. El 10-Q (sec.gov) confirma DC +95% interanual. Que un estratégico (Samsung) esté evaluando comprarla es evidencia externa de valor, aunque no confirmada.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Cubierto: el negocio genera resultado operativo (~$98M por trimestre) y caja operativa; el capex se financia con FCF y deuda bancaria existente. No depende de emitir acciones.
- **stress_funding_gap**: Bajo estrés (caída de pedidos de DC), el apalancamiento de ~1,2x deuda neta/EBITDA sube a ~2x. Es manejable, sin riesgo de solvencia, pero limita recompras y capex.
- **subsequent_capital_need**: Moderado: el capex de expansión (~$140M/año) y el capital de trabajo (inventarios de ~$700M) se financian internamente.
- **dilution_exposure**: Baja: ~1%/año por SBC; sin convertibles ni warrants identificados.
- **price_implied_requirements**: ~16x EV/EBITDA sobre la guía FY27. Exige ~20% CAGR de ventas por 3 años con expansión de margen para justificarse sin OPA; la tasa base de sostener ≥20% por 3 años es de ~22% (gr_sales_20_3y).
- **dependencia_politica_publica**: Baja: no depende de subsidios. Exposición indirecta a aranceles y a la política energética/de permisos de data centers en EE.UU.
- **critical_unverified_assumption**: Que Modine retenga cuota y poder de precio en térmica de DC frente a Vertiv, Schneider y Trane y a la migración a liquid cooling directo al chip, de modo que el crecimiento del sector se traduzca en margen.
- **test_de_atraso**: Si todo sale bien pero dos años tarde, el negocio sigue siendo rentable y no hace falta diluir. El daño viene del múltiplo: de 16x hacia 10-12x mientras el EBITDA se estanca, y el retorno queda cerca de cero o negativo por 2-3 años, más todavía si se pincha la prima de Samsung. No hay pérdida permanente de capital por financiamiento.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1330000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: 19.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 935000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 17.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 650000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 456000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 12.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 250000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 100000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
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
  - **motivo**: XBRL: coincide (9.944e+08 ≈ 9.944e+08)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.78e+07 ≈ 9.78e+07)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.054e+08 ≈ 2.054e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.506e+08 ≈ 1.506e+08)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [11]:
  - **claim_id**: c12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.181e+09 ≈ 3.181e+09)
- [12]:
  - **claim_id**: c13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central c2: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea