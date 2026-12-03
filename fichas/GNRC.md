# GNRC — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Generadores de respaldo diésel/gas · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-17 · **Conocido hasta:** 2026-11-03 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Generac (GNRC) es el líder en EE.UU. de generadores de respaldo residenciales (home standby, ~60% de las ventas) y ahora también vende generadores grandes de varios megawatts (diésel/gas) a data centers dentro del segmento C&I. Cuello: la capacidad de producir y armar generadores grandes de respaldo para data centers está restringida, y los fabricantes establecidos (Cummins, Caterpillar, Rolls-Royce mtu, Rehlko) tienen listas de espera largas. Generac entra como nuevo proveedor que suma capacidad y ya tiene acuerdos globales de suministro con dos hyperscalers. Uno es Amazon: hasta US$8B, con U

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.05
- **deuda_neta**: 796329000.0
- **acciones**: 58988982.0
- **caja**: 393671000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 537.1553, 'base': 310.1144, 'bear': 134.1557}, 'e_v': 322.885, 'precio': 234.915, 'retorno_esperado': 0.0828, 'perdida_bear': -0.4289, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $205.20; hoy $234.91 (retorno esperado 8%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2100000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 2800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 600000000.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 5000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1450000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 800000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 800000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 2000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02

### Falsadores (ficha)
- [0]:
  - **id**: Las ventas de Generac a data centers en 
  - **afirmacion**: Las ventas de Generac a data centers en FY2027 superan US$1,6B (≥80% de la guía de >US$2B) sin que caiga el margen EBITDA ajustado consolidado por debajo del 17%.
  - **metrica**: Las ventas de Generac a data centers en FY2027 superan US$1,
  - **operador**: None
  - **umbral**: None
  - **fecha_limite**: 2028-03-15
  - **tipo**: BLANDO
  - **consecuencia**: REVISION
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 205.1992
- **recorte**: 237.3301
- **salida**: 394.8252

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-17


### Negocio y posicion en el cuello
Generac (GNRC) es el líder en EE.UU. de generadores de respaldo residenciales (home standby, ~60% de las ventas) y ahora también vende generadores grandes de varios megawatts (diésel/gas) a data centers dentro del segmento C&I. Cuello: la capacidad de producir y armar generadores grandes de respaldo para data centers está restringida, y los fabricantes establecidos (Cummins, Caterpillar, Rolls-Royce mtu, Rehlko) tienen listas de espera largas. Generac entra como nuevo proveedor que suma capacidad y ya tiene acuerdos globales de suministro con dos hyperscalers. Uno es Amazon: hasta US$8B, con US$2,4B de entregas iniciales en 2027-28. El backlog de data centers es de ~US$4,5B. ¿Quién se queda con el valor? Generac lo captura solo en parte. (a) Le da a Amazon un warrant por 1,69M de acciones a US$200,93. Ese warrant funciona como un descuento implícito y muestra que el cliente tiene poder de negociación. (b) El cuello es de capacidad, no de tecnología. A medida que los fabricantes establecidos amplíen planta (todos están invirtiendo), el cuello se libera y los márgenes vuelven a lo normal. (c) Riesgo estructural: si el respaldo de los data centers migra a baterías, celdas de combustible o turbinas que se instalan en el sitio, el cuello deja de existir. La ventaja de Generac es haber llegado a tiempo y tener capacidad disponible, no un foso tecnológico. El negocio residencial (con ventaja de marca y distribución) es la pata del presente y genera caja.


### Valuacion que exige el precio
El enterprise value (EV) es de US$11,8B: market cap de US$11,0B más deuda de largo plazo de US$1,19B menos caja de US$0,39B. Eso da 2,8x ventas FY25 y ~2,4x ventas 2026E (~US$4,9B con la guía de crecimiento mid-to-high teens). A un múltiplo de salida de 12x EBITDA, el precio exige un EBITDA sostenible de ~US$1,0B. Hoy el EBITDA ajustado run-rate 2026 es de ~US$0,9B (estimación propia), así que el precio ya descuenta que el negocio de data centers pasa de ~US$0,5B a ≥US$2B en 2027 con márgenes de C&I razonables. No exige el bull completo, pero sí que la rampa ocurra. Para un exit en 2030 que genere retorno, las ventas tendrían que crecer ~13% anual compuesto en 2026-30 (base).


### Conviccion: 0.5


### Caja neta terminal: 600000000.0 · Dilucion esperada %: 0.05


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ventas netas del 3T26 de US$1,29B (+16% interanual, récord). Free cash flow de US$132M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926033685/ex_1032565.htm
  - **cited_text**: Net sales increased 16% to a record $1.29 billion during the third quarter of 2026 as compared to $1.11 billion in the prior year third quarter.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1.29
  - **escala**: B
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Backlog de productos para data centers de ~US$4,5B, tras el acuerdo con Amazon y otros pedidos nuevos.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926033685/ex_1032565.htm
  - **cited_text**: our backlog for products to be sold to the data center market has now grown to approximately $4.5 billion
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 4.5
  - **escala**: B
  - **periodo**: instant
- [2]:
  - **claim_id**: C3
  - **contenido**: Acuerdo de suministro de largo plazo con Amazon para generadores de respaldo. Las entregas iniciales suman US$2,4B en 2027-2028.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926033685/ex_1032565.htm
  - **cited_text**: Initial deliveries are expected to total a combined $2.4 billion in 2027 and 2028.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 2.4
  - **escala**: B
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Ventas totales del segmento C&I +28% a US$553,0M en el 3T26, impulsadas por data centers. Residencial +9% a US$744,1M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926034665/gnrc20260930_10q.htm
  - **cited_text**: Commercial & Industrial segment total sales increased approximately 28% to $553.0 million from $432.4 million in the prior year quarter
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 553.0
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: El primer hyperscaler ya fijó condiciones de producto que comprometen casi US$700M de volumen para 2027.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926024731/ex_994826.htm
  - **cited_text**: product specific terms related to this agreement were recently finalized, which committed nearly $700 million of volume for 2027.
  - **source_date**: 2026-07-29
  - **known_at**: 2026-07-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 700.0
  - **escala**: M
  - **periodo**: FY
- [5]:
  - **claim_id**: C6
  - **contenido**: Warrant a favor de Amazon por hasta 1.693.745 acciones a US$200,93, que se van liberando a medida que hay entregas. El contrato total llega hasta US$8B. La acción subió más de 40% en el after-hours del anuncio (16-sep-2026).
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/amazon-takes-warrant-stake-generac-123324020.html
  - **cited_text**: Generac Holdings issued Amazon warrants to purchase up to 1,693,745 shares of its common stock at $200.93 per share
  - **source_date**: 2026-09-17
  - **known_at**: 2026-09-17
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 1693745.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: El margen bruto del 2T26 (44,5%) estuvo inflado ~6 pp por reintegros de aranceles, que no se repiten. En el 3T26 el margen fue 39,9%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926024731/ex_994826.htm
  - **cited_text**: The increase was primarily driven by tariff refunds which contributed approximately 6% to gross margin during the quarter.
  - **source_date**: 2026-07-29
  - **known_at**: 2026-07-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La gerencia espera que las ventas a data centers 2027 superen con holgura los US$2B, contra ~US$500M en 2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-generac-tops-q3-2026-eps-forecast-as-revenue-misses-93CH-4980064
  - **cited_text**: Looking ahead to 2027, Generac said data center revenue should well exceed $2 billion, compared with about $500 million expected in 2026.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 2.0
  - **escala**: B
  - **periodo**: FY
- [8]:
  - **claim_id**: C9
  - **contenido**: Ventas FY2025 de US$4,21B (-2% interanual). El negocio de base venía cayendo antes de la rampa de data centers.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1474735/000143774926003700/ex_919348.htm
  - **cited_text**: Domestic segment total sales (including inter-segment sales) decreased approximately 17% to $889 million
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 4.209
  - **escala**: B
  - **periodo**: FY

### tesis_claims_soporte
- C1
- C2
- C3
- C4
- C5

### bull
- **tesis**: Generac se consolida como el tercer o cuarto proveedor de generadores grandes para hyperscalers. Entrega el contrato de Amazon (US$2,4B en 2027-28, ampliable a US$8B) y el del primer hyperscaler, y suma más hyperscalers. Las ventas a data centers llegan a ~US$5B en 2030. Con el apalancamiento operativo, el margen EBITDA consolidado pasa de ~18-19% a ~21%. El residencial crece al ritmo de los cortes de luz. La caja se usa para recomprar acciones y bajar deuda.
- **supuestos**:
  - Ventas 2030 de ~US$10B (data centers ~US$5B, residencial ~US$3,3B, resto de C&I ~US$1,7B)
  - Margen EBITDA del 21% → EBITDA de ~US$2,1B
  - Múltiplo de salida de 14x EBITDA (comparable con Cummins/Vertiv en ciclo alto, con crecimiento del 10-15% en 2030)
  - La ampliación de capacidad se ejecuta sin problemas de calidad ni penalidades
  - El capex de IA de los hyperscalers sigue alto hasta 2029
- **contraste_con_calculadoras**: El bull exige ~20% anual compuesto de ventas en 2026-30 (ancla gr_sales_20_3y, ~22% de tasa base). Le asigno P(bull)=0,25, por debajo de 2x la tasa base. EV terminal ~US$29B contra US$11,8B hoy.
- **evidencia**: []

### bear
- **tesis**: El cuello es transitorio y lo captura el cliente. Los fabricantes establecidos (Cummins, CAT, mtu, Rehlko) amplían capacidad en 2027-28, los plazos de entrega se normalizan y Generac, como proveedor marginal sin escala ni historial en unidades de 2-3 MW+, pierde precio. Los hyperscalers recortan o postergan el capex de IA, o migran el respaldo a soluciones en sitio (gas/turbinas/baterías), y el backlog de ~US$4,5B se recorta o se posterga (es backlog anunciado por la empresa, no ventas). El warrant de Amazon ya muestra el poder de precio del comprador. El residencial vuelve a su ciclo débil (en FY25 las ventas cayeron 2%). Queda el negocio de hoy: ~US$5B de ventas, ~16% de margen EBITDA, ~9-10x.
- **supuestos**:
  - Ventas 2030 de ~US$5,0B, con data centers estancados en ~US$1B
  - Margen EBITDA del 16% → ~US$0,8B
  - Múltiplo de 10x (industrial cíclico sin crecimiento)
  - Capex de ampliación ya hundido, con capacidad ociosa
  - FCF positivo pero bajo, sin necesidad de emitir acciones
- **contraste_con_calculadoras**: El EV del bear es de ~US$8B contra US$11,8B hoy: −30% a −40% en la acción. La deuda neta de ~US$0,8B no presiona porque el residencial genera caja; el downside viene del múltiplo, no de la solvencia.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 4T26 y guía 2027 (ventas a data centers >US$2B; cuantificación del backlog)
  - **fecha_esperada**: 2027-02-17
  - **tipo**: earnings
- [1]:
  - **descripcion**: Firma de condiciones de producto y volúmenes 2027-28 con el segundo hyperscaler
  - **fecha_esperada**: 2027-03-31
  - **tipo**: contrato
- [2]:
  - **descripcion**: Arranque de la capacidad nueva de producción y armado de generadores grandes
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [3]:
  - **descripcion**: Primeras entregas materiales a Amazon (US$2,4B en 2027-28)
  - **fecha_esperada**: 2027-09-30
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: poder_del_cliente
  - **severidad**: media
  - **cita**:
    - **claim**: Warrant a Amazon por 1,69M de acciones a US$200,93, que se liberan con las entregas: concesión de equity al cliente, descuento implícito
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/amazon-takes-warrant-stake-generac-123324020.html
    - **source_date**: 2026-09-17
    - **verification**: media_report
- [1]:
  - **tipo**: concentracion_backlog_no_auditado
  - **severidad**: media
  - **cita**:
    - **claim**: El backlog de data centers de ~US$4,5B es una declaración de la gerencia, no RPO auditado (el RPO del XBRL es de US$211M a 2025)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926033685/ex_1032565.htm
    - **source_date**: 2026-10-28
    - **verification**: company_statement
- [2]:
  - **tipo**: calidad_de_margen
  - **severidad**: baja
  - **cita**:
    - **claim**: En el 2T26, ~6 pp del margen bruto vinieron de reintegros de aranceles que no se repiten
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926024731/ex_994826.htm
    - **source_date**: 2026-07-29
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: movimiento_precio_explicado
  - **severidad**: baja
  - **cita**:
    - **claim**: Suba de >40% al anunciarse el acuerdo con Amazon (16-sep-2026); el movimiento de 6 meses queda explicado por ese evento
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/amazon-takes-warrant-stake-generac-123324020.html
    - **source_date**: 2026-09-17
    - **verification**: media_report
- [4]:
  - **tipo**: brecha_informativa
  - **severidad**: baja
  - **cita**:
    - **claim**: No pude verificar los términos de la deuda (US$1,19B), el capex comprometido de la ampliación ni el dato antidilutive_shares=129M del pack (probable error de escala); se agotaron las búsquedas
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001474735/000143774926034665/gnrc20260930_10q.htm
    - **source_date**: 2026-11-03
    - **verification**: hypothesis

### falsador
- **afirmacion**: Las ventas de Generac a data centers en FY2027 superan US$1,6B (≥80% de la guía de >US$2B) sin que caiga el margen EBITDA ajustado consolidado por debajo del 17%.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Que el 10-K FY2027 o el 8-K de resultados del 4T27 muestren ventas a data centers <US$1,6B, cancelaciones o postergaciones materiales del backlog, o margen EBITDA ajustado <17%. Eso indicaría que el cuello lo capturan los fabricantes establecidos o el cliente.
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Ventas FY2027 de productos a data centers y margen EBITDA ajustado consolidado
  - **umbral**: <US$1,6B de ventas a data centers o margen EBITDA ajustado <17%
  - **comparador**: Guía de la empresa (>US$2B) y crecimiento de la línea de generación de energía para data centers de Cummins en el mismo período (si Cummins crece y Generac no, pierde participación)
  - **fuente_medicion**: 10-K FY2027 y 8-K de resultados 4T27 de Generac en sec.gov; 10-K de Cummins (segmento Power Systems)
  - **accion_si_dispara**: Bajar de core a watchlist y reducir la posición a cero o a tamaño de opción
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: None
- **operador**: None
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: REVISION

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que las ventas a data centers de 2027 pasen de ~US$0,5B a >US$2B, con las entregas a Amazon y al primer hyperscaler visibles trimestre a trimestre
- **months_to_inflection**: 15
- **fundamental_impact_if_successful**: Ventas consolidadas +30-40% en 2027, mezcla hacia C&I, EBITDA hacia ~US$1,2-1,3B: valida el EV actual y abre espacio al bull
- **independent_evidence**: Contrato con contraparte de grado de inversión (Amazon, hasta US$8B; US$2,4B en 2027-28) con un warrant que se libera según entregas; volúmenes 2027 de ~US$700M fijados con otro hyperscaler. Fuente: 8-K y 10-Q en sec.gov. La escasez de generadores grandes en toda la industria es conocida.
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Cubierto: el CFO es positivo (US$171M en el 3T26) y la caja es de US$394M; la ampliación se financia con flujo propio y la línea existente. No depende de emitir acciones.
- **stress_funding_gap**: Bajo: aun si data centers se demora, el residencial genera caja; la deuda neta es de ~US$0,8B frente a un EBITDA de ~US$0,9B (<1x).
- **subsequent_capital_need**: Capex adicional si se suman hyperscalers (estimo cientos de millones), financiable con FCF; sin necesidad de equity.
- **dilution_exposure**: Baja: el warrant de Amazon equivale a ~2,9% de las acciones a US$200,93, más una SBC de ~0,5% anual.
- **price_implied_requirements**: Con un EV de US$11,8B y un exit a ~12x, el precio exige ~US$1,0B de EBITDA sostenible, es decir, que la rampa de data centers 2027 ocurra. Para generar retorno hay que crecer ~13% anual compuesto en 2026-30; el bull exige ~20% anual compuesto (tasa base ~22% a 3 años, ~12% a 5 años).
- **dependencia_politica_publica**: Baja. Depende del capex privado de IA; los aranceles afectan costos (ya hubo reintegros en 2026), pero no hay subsidios en el camino crítico.
- **critical_unverified_assumption**: Que Generac pueda producir y entregar generadores de varios megawatts a escala hyperscale con calidad y margen, y que el backlog anunciado sea firme (no auditado como RPO).
- **test_de_atraso**: Si todo sale bien pero dos años tarde (rampa en 2029 en vez de 2027), la caja no está en riesgo porque el residencial sostiene el FCF. Pero para entonces los fabricantes establecidos habrían ampliado capacidad, el cuello se cerraría y la ventana de captura de Generac se achicaría. El múltiplo se comprimiría a ~10x y el retorno a 4 años sería cercano a cero. Es pérdida de costo de oportunidad, no de capital permanente.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 21.0
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 2800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 600000000.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 5000000.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1450000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 18.5
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 800000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.02
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 16.0
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 2000000.0
  - **dilucion_sbc**: 0.02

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
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.29e+09 ≈ 1.295e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: XBRL: coincide (4.209e+09 ≈ 4.209e+09)

### Flags de supervivencia


### Motivos / notas
- central C5: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea