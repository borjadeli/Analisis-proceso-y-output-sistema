# MTZ — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** EPC de T&D / contratistas eléctricos · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-23 · **Conocido hasta:** 2026-10-29 · **Visto hasta:** None


## Tesis (resumen de la ficha)

MasTec (MTZ) es un contratista de infraestructura en EE.UU. con cuatro segmentos: Power Delivery (transmisión y distribución, T&D), Clean Energy & Infrastructure, Pipeline y Communications. Está en el cuello de EPC de T&D: la escasez de cuadrillas calificadas para construir red eléctrica. Hoy es el motor del backlog: el backlog de Power Delivery creció 74% interanual en el 3T26. Captura de valor: MTZ cobra por mano de obra y ejecución, sin activos regulados. Puede capturar margen solo mientras falten cuadrillas, y compite por licitación y por acuerdos marco (MSA) con Quanta (líder y mejor comp

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.06
- **deuda_neta**: 3505945000.0
- **acciones**: 80304948.0
- **caja**: 481816000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 393.4772, 'base': 233.7088, 'bear': 83.3386}, 'e_v': 236.0584, 'precio': 196.54, 'retorno_esperado': 0.0469, 'perdida_bear': -0.576, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $150.02; hoy $196.54 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3300000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 4000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 2500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2400000000.0
  - **multiplo_salida**: 8.5
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1300000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06

### Falsadores (ficha)
- [0]:
  - **id**: Si el backlog a 18 meses reportado en el
  - **afirmacion**: Si el backlog a 18 meses reportado en el 10-Q del 2T27 cae por debajo de US$22.000M (-10% contra el récord de US$24.500M del 3T26), la tesis de conversión del backlog de red se rompe.
  - **metrica**: backlog_18m_2Q27
  - **operador**: <
  - **umbral**: 22000000000.0
  - **fecha_limite**: 2027-08-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 150.0193
- **recorte**: 173.5099
- **salida**: 289.2175

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **precio_commodity**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-23


### Negocio y posicion en el cuello
MasTec (MTZ) es un contratista de infraestructura en EE.UU. con cuatro segmentos: Power Delivery (transmisión y distribución, T&D), Clean Energy & Infrastructure, Pipeline y Communications. Está en el cuello de EPC de T&D: la escasez de cuadrillas calificadas para construir red eléctrica. Hoy es el motor del backlog: el backlog de Power Delivery creció 74% interanual en el 3T26. Captura de valor: MTZ cobra por mano de obra y ejecución, sin activos regulados. Puede capturar margen solo mientras falten cuadrillas, y compite por licitación y por acuerdos marco (MSA) con Quanta (líder y mejor comparable), MYR Group (MYRG), Primoris (PRIM) y contratistas regionales. Las utilities clientes capturan el retorno regulado; el contratista se queda con un margen EBITDA de un dígito alto. El crecimiento del sector (capex de red por la carga de datacenters) NO es todo capturable por MTZ: la competencia puede sumar cuadrillas y comprimir márgenes. Pipeline y Communications agregan volatilidad: en 2026 hubo demoras por permisos en Pipeline y recortes y salidas de mercados en Communications. El 20-nov-2026 anunció la compra de Murphy (contratista mecánico) por US$1.250M en efectivo, lo que suma apalancamiento y diversificación fuera del cuello.


### Valuacion que exige el precio
Las cuentas, a US$159,44: market cap US$12.800M y EV del pack US$16.300M, que pro forma con Murphy financiado con deuda queda en ~US$17.600M. Contra un EBITDA ajustado 2026E de ~US$1.550-1.600M más ~US$140M de Murphy (~US$1.700M), el múltiplo es ~10x EV/EBITDA corriente; EV/revenue es 1,14x y EV/backlog 0,85x (backlog récord de US$24.500M). Qué exige el precio: con un múltiplo de ciclo medio de 8x, hace falta un EBITDA sostenible de ~US$2.200M, apenas ~+28% sobre la base pro forma 2026, que el backlog actual (+46% a/a) cubre si convierte a márgenes de 2026. El precio NO exige crecimiento heroico; descuenta que el ciclo de red y pipeline se normaliza o que los márgenes se comprimen. El riesgo es de múltiplo y de ciclo, no de supervivencia.


### Conviccion: 0.5


### Caja neta terminal: -1750000000.0 · Dilucion esperada %: 0.06


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue 3T26 US$5.152M (+30% a/a); Adjusted EBITDA US$486M (+30% a/a)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000127/mtz930268-kex991.htm
  - **cited_text**: MasTec reported third quarter revenue of $5.2 billion and Adjusted EBITDA of $486 million, both up ~30% year-over-year.
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 5152336000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Backlog récord a 18 meses de US$24.500M: +US$7.800M a/a y +US$3.200M t/t, liderado por +74% a/a en Power Delivery
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000127/mtz930268-kex991.htm
  - **cited_text**: Record 18-month backlog of $24.5 billion increased $7.8 billion year-over-year and $3.2 billion from the prior quarter, led by significant 74% year-over-year growth in Power Delivery
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 24500000000.0
  - **escala**: 
  - **periodo**: instant
- [2]:
  - **claim_id**: c3
  - **contenido**: Revenue FY2025 US$14.300M (+16%), backlog a fin de 2025 de US$19.000M, Adjusted EBITDA FY25 de US$1.200M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/15615/000001561526000018/mtz1231258-kex991.htm
  - **cited_text**: Record full year revenue of $14.3 billion, increased 16% year-over-year
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 14299171000.0
  - **escala**: 
  - **periodo**: FY
- [3]:
  - **claim_id**: c4
  - **contenido**: Ingreso operativo 3T26 US$275,4M (XBRL)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000125/mtz-20260930.htm
  - **cited_text**: Operating income (10-Q, three months ended September 30, 2026)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 275448000.0
  - **escala**: 
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: Caja US$481,8M al 30-sep-2026; deuda de largo plazo ~US$3.990M (XBRL)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000125/mtz-20260930.htm
  - **cited_text**: Cash and cash equivalents (balance sheet, September 30, 2026)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 481816000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: Margen EBITDA de Communications -260pb por costos de salida de mercados de install-to-the-home y reestructuración
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000125/mtz-20260930.htm
  - **cited_text**: EBITDA decreased by approximately 260 basis points, or $65 million, primarily due to costs to exit certain markets in our install-to-the-home business
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Demoras de acceso por permisos en proyectos de Pipeline afectaron márgenes en el 3T26 (cuadrillas y equipos subutilizados)
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.mastec.com/news-releases/news-release-details/mastec-reports-third-quarter-2026-results-and-updates-full-year
  - **cited_text**: permitting related access delays on certain Pipeline projects impacted margins, as crews and equipment were underutilized
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: La acción cayó 59,5% entre el 8-may y el 4-nov-2026; los pares compartieron parte de la caída, pero MTZ perdió ~2x lo que perdió EMCOR
  - **tipo**: hecho
  - **source_url**: https://www.trefis.com/stock/mtz/articles/622874/does-the-fall-in-mastec-stock-change-anything/2026-11-05
  - **cited_text**: Between May 8 and November 4, 2026, MasTec (MTZ) stock fell 59.5%.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Tras el 2T26 la acción cayó 18,5% (a US$264) pese a superar en revenue y subir la guía; el máximo de 52 semanas fue US$441,43
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-mastec-beats-revenue-in-q2-2026-but-shares-sink-93CH-4828690
  - **cited_text**: Shares were last at $264.33, down 18.53% from $324.44.
  - **source_date**: 2026-07-31
  - **known_at**: 2026-07-31
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: El 20-nov-2026 MTZ acordó comprar Murphy Corporation (contratista mecánico) por ~US$1.250M en efectivo, ~8,9x el EBITDA ajustado proyectado de 2026; la acción cayó >10% a US$148,22
  - **tipo**: hecho
  - **source_url**: https://www.quantisnow.com/articles/mastec-buys-murphy-corporation-for-1-25-billion-cash-shares-fall-more-than-10
  - **cited_text**: MasTec agreed on Nov 20, 2026 to buy mechanical contractor Murphy Corporation for about $1.25 billion in cash, roughly 8.9 times its projected 2026 adjusted EBITDA.
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 1250000000.0
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: Guía de EPS ajustado FY26 subida a US$9,30 en el 2T26 (+42% a/a)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000095/mtz630268-kex991.htm
  - **cited_text**: Increased Full Year Adjusted Diluted EPS guidance to $9.30, a 42% year-over-year increase
  - **source_date**: 2026-07-30
  - **known_at**: 2026-07-30
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: c12
  - **contenido**: Acciones en circulación ~80,3M; dilución a 12 meses 1,77% (SBC, sin emisiones relevantes)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000125/mtz-20260930.htm
  - **cited_text**: Common stock outstanding (10-Q cover, 2026)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 80300833.0
  - **escala**: 
  - **periodo**: instant
- [12]:
  - **claim_id**: c13
  - **contenido**: Inferencia: EBITDA ajustado 9M26 ≈ US$1.154M (284+384+486); FY26E ≈ US$1.550-1.600M. Pro forma con Murphy (~US$140M) y la deuda de la compra, la deuda neta ≈ US$4.750M ≈ 2,7-2,8x EBITDA
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000127/mtz930268-kex991.htm
  - **cited_text**: Adjusted EBITDA of $486 million
  - **source_date**: 2026-10-29
  - **known_at**: 2026-11-23
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c4
- c5

### bull
- **tesis**: El backlog récord (US$24.500M; Power Delivery +74%) convierte en revenue de ~US$28-30B hacia 2030. El margen EBITDA sube a ~11% porque la escasez de cuadrillas de T&D da poder de precio y se diluyen las pérdidas de Communications y Pipeline. El FCF desapalanca tras Murphy y el múltiplo vuelve a ~10x, a la par de pares de grid.
- **supuestos**:
  - Revenue 2030 ~US$30B (~14% CAGR 2026-30, incluye Murphy)
  - Margen EBITDA 11% → EBITDA US$3.300M
  - FCF acumulado US$4.000M; deuda neta terminal ~US$0,8B
  - Múltiplo de salida 10x EV/EBITDA, consistente con un contratista de grid que crece ~10% con margen de dígito doble bajo
  - Murphy se integra sin pérdidas de proyecto
- **contraste_con_calculadoras**: El precio exige ~US$2.200M de EBITDA a 8x; el bull da US$3.300M a 10x, unas 2,4x el precio actual. Requiere expansión de margen sostenida (ancla margin_expand_5y ~20%), por eso P(bull)=0,25.
- **evidencia**: []

### bear
- **tesis**: El cuello de T&D es una promesa cíclica que MTZ no captura. El boom de capex de datacenters y red se enfría o se demora (interconexiones, permisos, tasas). Pipeline vuelve a su ciclo bajo y Communications sigue reestructurándose. Los competidores suman cuadrillas y comprimen márgenes. Con Murphy, la deuda neta queda en ~2,8x EBITDA justo cuando el EBITDA vuelve a niveles de 2025, y el múltiplo se comprime a 7x. La caída de 60% anticipaba esto: el mercado ve un pico de ciclo.
- **supuestos**:
  - EBITDA 2030 ~US$1.300M (≈ FY25 US$1.200M + Murphy, sin crecimiento orgánico neto)
  - Múltiplo 7x, típico de un contratista cíclico en baja
  - FCF acumulado solo US$1.500M (capital de trabajo, cargos de proyecto)
  - Sin emisión de equity; deuda neta terminal ~US$3.250M
- **contraste_con_calculadoras**: EV de ~US$9.100M menos deuda neta de ~US$3.250M deja un equity de ~US$5.900M, ~US$70/acción: -55% contra US$159. No es cero, porque el negocio genera caja; el downside lo fija el apalancamiento pro forma Murphy.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 4T26/FY26 y guía inicial 2027 (revenue, EBITDA, backlog de Power Delivery)
  - **fecha_esperada**: 2027-02-26
  - **tipo**: earnings
- [1]:
  - **descripcion**: Cierre de la compra de Murphy y estructura de financiación (deuda nueva vs caja)
  - **fecha_esperada**: 2027-03-31
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Resultados 1T27: normalización de márgenes de Pipeline tras las demoras por permisos
  - **fecha_esperada**: 2027-04-30
  - **tipo**: earnings
- [3]:
  - **descripcion**: Resultados 2T27: backlog a 18 meses, test del falsador
  - **fecha_esperada**: 2027-07-31
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción cayó 59,5% entre mayo y noviembre de 2026 mientras revenue y backlog crecían ~30-46%. Solo se explica en parte (recortes en Communications en el 2T, demoras por permisos en Pipeline en el 3T, caída sectorial y la compra de Murphy). No pude verificar si hubo un cambio de consenso o de guía de 2027 que explique el resto.
    - **source_url**: https://www.trefis.com/stock/mtz/articles/622874/does-the-fall-in-mastec-stock-change-anything/2026-11-05
    - **source_date**: 2026-11-05
    - **verification**: media_report
- [1]:
  - **tipo**: apalancamiento_MA
  - **severidad**: media
  - **cita**:
    - **claim**: Compra de Murphy por US$1.250M en efectivo, fuera del cuello de T&D (mecánico). Lleva la deuda neta estimada a ~2,8x EBITDA.
    - **source_url**: https://www.quantisnow.com/articles/mastec-buys-murphy-corporation-for-1-25-billion-cash-shares-fall-more-than-10
    - **source_date**: 2026-11-20
    - **verification**: media_report
- [2]:
  - **tipo**: ejecucion_margenes
  - **severidad**: media
  - **cita**:
    - **claim**: Costos de salida y reestructuración en Communications (-260pb de margen) y subutilización en Pipeline por permisos.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000015615/000001561526000125/mtz-20260930.htm
    - **source_date**: 2026-10-29
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el backlog a 18 meses reportado en el 10-Q del 2T27 cae por debajo de US$22.000M (-10% contra el récord de US$24.500M del 3T26), la tesis de conversión del backlog de red se rompe.
- **fecha_limite**: 2027-08-15
- **que_lo_mataria**: Backlog a 18 meses del 2T27 < US$22B, o Power Delivery sin crecimiento interanual de backlog
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual del backlog total de MTZ vs crecimiento interanual del backlog de Quanta Services (PWR)
  - **umbral**: MTZ por debajo de PWR por más de 15 pp durante dos trimestres consecutivos
  - **comparador**: Quanta Services (líder del mercado de T&D)
  - **fuente_medicion**: 10-Q / 8-K trimestrales de MTZ y PWR en sec.gov (backlog reportado)
  - **accion_si_dispara**: Recortar la posición 50% y revisar la captura de valor en T&D
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: backlog_18m_2Q27
- **operador**: <
- **umbral**: 22000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía 2027 (feb-2027) y conversión del backlog de Power Delivery en revenue y EBITDA con margen ≥ el de 2026, con Murphy cerrado y deuda neta en descenso
- **months_to_inflection**: 3
- **fundamental_impact_if_successful**: EBITDA 2027 de ~US$1.900-2.000M (pro forma), que valida que el precio de ~10x/8x forward descuenta un pico que no ocurre
- **independent_evidence**: El backlog creció 46% a/a y el de Power Delivery 74% (8-K en SEC). Revenue del 3T por encima del consenso (US$5,15B vs US$4,94B). Los pares (PWR, EME) también muestran demanda de red, aunque la caída sectorial matiza.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciada: genera caja operativa (~US$546M de CFO en FY25) y tiene caja de US$482M más líneas de crédito. Murphy se paga con caja y deuda; no hace falta equity para el hito.
- **stress_funding_gap**: Bajo estrés (EBITDA de vuelta a ~US$1.300M), la deuda neta de ~US$4.750M llegaría a ~3,6x: incómodo pero refinanciable. Gap de equity: bajo.
- **subsequent_capital_need**: Bajo: capex moderado de equipos y capital de trabajo. El riesgo es más M&A financiado con deuda.
- **dilution_exposure**: Baja: ~1,8% anual por SBC; sin convertibles ni warrants identificados
- **price_implied_requirements**: A 8x de ciclo medio, el precio requiere ~US$2.200M de EBITDA (≈ +28% sobre la base pro forma 2026, ~8-9% CAGR por 3 años). Es una exigencia modesta frente al backlog, pero depende de que los márgenes no reviertan (la reversión domina: margin_expand_5y ~20%).
- **dependencia_politica_publica**: Media-baja: la red la financian utilities por tarifa regulada y la demanda de datacenters. Clean Energy depende en parte de los créditos fiscales de la IRA, que se recortaron; Pipeline depende de permisos federales.
- **critical_unverified_assumption**: Que la demanda de T&D por carga de datacenters sea estructural y que MTZ mantenga márgenes frente a Quanta y otros contratistas que suman cuadrillas
- **test_de_atraso**: Si todo sale bien pero dos años más tarde: el backlog se estira, la deuda de Murphy se sirve con el FCF del negocio existente y el costo es de oportunidad, no de solvencia. El retorno a 4 años cae a ~1,2-1,3x MOIC, sin pérdida permanente probable, salvo que el atraso coincida con el ciclo bajo de Pipeline.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3300000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 11.0
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 4000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 2500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.5
  - **margen_terminal_pct**: 9.5
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1300000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: 7.5
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: precio_commodity
  - **intensidad**: 0.5
- [2]:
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
  - **motivo**: XBRL: coincide (5.152e+09 ≈ 5.152e+09)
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
  - **motivo**: XBRL: coincide (1.43e+10 ≈ 1.43e+10)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.754e+08 ≈ 2.754e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.818e+08 ≈ 4.818e+08)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (company_statement)
- [11]:
  - **claim_id**: c12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.03e+07 ≈ 8.03e+07)
- [12]:
  - **claim_id**: c13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central c2: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea