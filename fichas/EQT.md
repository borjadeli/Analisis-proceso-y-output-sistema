# EQT — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Gas natural (producción y midstream) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-10-28 · **Visto hasta:** None


## Tesis (resumen de la ficha)

EQT es el mayor productor de gas natural de Appalachia (Marcellus/Utica) e integrado verticalmente en midstream (Equitrans/MVP). Cuello: suministro de gas para generación térmica que alimenta data centers en PJM. Captura de valor: parcial. El gas es un commodity y la mayor parte del ingreso sigue al Henry Hub y a la base local. EQT captura algo más que sus pares por tres vías: (1) costos unitarios bajos (~$1,09/Mcfe en el 3T26) y breakeven de FCF que la empresa declara cerca de $2/MMBtu; (2) midstream propio que le permite sacar el gas de una cuenca con poca capacidad de ductos; (3) contratos 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 5473837000.0
- **acciones**: 625549000.0
- **caja**: 78715000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 93.029, 'base': 60.5032, 'bear': 27.1067}, 'e_v': 60.2855, 'precio': 51.42, 'retorno_esperado': 0.0545, 'perdida_bear': -0.4728, 'horizonte': 3, 'exige_el_precio': 'rendir 12% a 3a pide ≤ $42.91; hoy $51.42 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **multiplo_salida**: 7.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 10000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 5500000000.0
  - **distributions**: 2000000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 6000000000.0
  - **multiplo_salida**: 6.5
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 6000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 4000000000.0
  - **distributions**: 1300000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3800000000.0
  - **multiplo_salida**: 5.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1700000000.0
  - **distributions**: 1300000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si el operating income de FY2026 reporta
  - **afirmacion**: Si el operating income de FY2026 reportado en el 10-K queda por debajo de $2,0B (vs $3,25B en FY25), la tesis de un productor de bajo costo que captura la prima de demanda se cae y pasa a ser un E&P cíclico común
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 2000000000.0
  - **fecha_limite**: 2027-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 42.91
- **recorte**: 47.8566
- **salida**: 73.8494

### Factores de carga
- **precio_commodity**: 1.0
- **ai_datacenter_capex**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
EQT es el mayor productor de gas natural de Appalachia (Marcellus/Utica) e integrado verticalmente en midstream (Equitrans/MVP). Cuello: suministro de gas para generación térmica que alimenta data centers en PJM. Captura de valor: parcial. El gas es un commodity y la mayor parte del ingreso sigue al Henry Hub y a la base local. EQT captura algo más que sus pares por tres vías: (1) costos unitarios bajos (~$1,09/Mcfe en el 3T26) y breakeven de FCF que la empresa declara cerca de $2/MMBtu; (2) midstream propio que le permite sacar el gas de una cuenca con poca capacidad de ductos; (3) contratos con precio ligado al mercado eléctrico PJM (CPV Shay: 325.000 Dth/d por 10 años) y suministro a Homer City. Ninguna de esas vías es un monopolio. EXE (Expand Energy) y otros productores apalaches compiten por los mismos clientes de generación, y el cuello se libera si se aprueban más ductos o crece la oferta del Haynesville/Permian. El crecimiento de la demanda de gas del sector NO equivale a crecimiento capturable por EQT: la parte capturable es la prima de base/precio PJM sobre el volumen contratado, una fracción chica de ~2,3 Tcfe/año. Evento dominante y abierto: la adquisición de Range Resources pagada 100% en acciones, anunciada junto con los resultados del 3T26. No pude verificar la relación de canje, las acciones a emitir ni la fecha de cierre porque se agotaron las búsquedas, así que el puente está modelado sobre EQT sola (stand-alone).


### Valuacion que exige el precio
EV de $37,7B. Revenue FY25 de $8,6B → 4,4x EV/ventas. EBITDA FY25 aproximado de $5,5B (operating income $3,25B + DD&A estimado en ~$2,3B), es decir ~6,8x EV/EBITDA. FCF yield del pack: 8,8%. Al precio actual alcanza con sostener el EBITDA en ~$5,5–6B con gas de ~$3,5/MMBtu y desapalancar con el FCF. NO exige crecimiento estructural de la demanda de los data centers: el precio descuenta un productor maduro de bajo costo, no un ganador de la IA. El riesgo está en el precio del commodity y en la dilución o los términos de Range, no en una demanda que el precio no exige.


### Conviccion: 0.45


### Caja neta terminal: -500000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue FY2025 de $8.644B (vs $5.273B FY2024, +64% YoY)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000033213&type=10-K
  - **cited_text**: Revenues 8,644,211 (thousands) FY2025, XBRL companyfacts
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 8644211000.0
  - **escala**: 
  - **periodo**: FY
- [1]:
  - **claim_id**: c2
  - **contenido**: Operating income FY2025 de $3.25B
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000033213&type=10-K
  - **cited_text**: Operating income 3,249,619 (thousands) FY2025, XBRL
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 3249619000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: c3
  - **contenido**: Flujo operativo FY2025 de $5.13B y capex de $2.29B → FCF ~$2.8B
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000033213&type=10-K
  - **cited_text**: Net cash provided by operating activities 5,125,952 (thousands) FY2025, XBRL
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 5125952000.0
  - **escala**: 
  - **periodo**: FY
- [3]:
  - **claim_id**: c4
  - **contenido**: 3T26: revenue de $1.77B y operating income de $459M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000033213&type=10-Q
  - **cited_text**: Revenues 1,770,394 (thousands) three months ended Sep 30, 2026, XBRL
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1770394000.0
  - **escala**: 
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: 3T26: flujo operativo de $1.083B, FCF atribuible de $283M, deuda total de $5.6B (vs $7.8B al cierre de 2025), deuda neta algo menor a $5.5B
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.nasdaq.com/press-release/eqt-reports-third-quarter-2026-results-2026-10-27
  - **cited_text**: Exited the quarter with $5.6 billion total debt and just under $5.5 billion net debt
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: c6
  - **contenido**: 3T26: 583 Bcfe vendidos, incluidos 21 Bcfe de recortes estratégicos de producción; costo operativo de $1.09/Mcfe; capex de $638M, 10% por debajo del piso de la guía
  - **tipo**: declaracion_empresa
  - **source_url**: https://ir.eqt.com/newsroom/news-releases/news-release-details/2026/EQT-Reports-Third-Quarter-2026-Results/default.aspx
  - **cited_text**: Sales volume of 583 Bcfe, inclusive of 21 Bcfe of strategic curtailments
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Contrato definitivo a 10 años con CPV para suministrar 325.000 Dth/d a la CPV Shay Energy Center (WV), con precio ligado a PJM
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000033213/000003321326000041/ex9916302026earningsrelease.htm
  - **cited_text**: Signed 10-year definitive agreement with Competitive Power Ventures (CPV) to supply 325,000 Dth/d of natural gas to the CPV Shay Energy Center
  - **source_date**: 2026-07-21
  - **known_at**: 2026-07-21
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: SPA de 5 años con una gran energética integrada asiática por 0,5 Mtpa de LNG
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000033213/000003321326000041/ex9916302026earningsrelease.htm
  - **cited_text**: Signed 5-year offtake agreement with a large Asian integrated energy company for 0.5 million tonnes per annum of LNG
  - **source_date**: 2026-07-21
  - **known_at**: 2026-07-21
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: RPO de $10.6B al 3T26 (backlog contractual)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000033213&type=10-Q
  - **cited_text**: RevenueRemainingPerformanceObligation 10,616,831 (thousands), XBRL
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 10616831000.0
  - **escala**: 
  - **periodo**: instant
- [9]:
  - **claim_id**: c10
  - **contenido**: EQT anunció la compra de Range Resources pagada 100% en acciones; según la empresa, baja su breakeven de FCF por debajo de $2/MMBtu y suma más de 30 años de inventario. No verifiqué relación de canje ni cierre
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/investing/2026/10/26/eqt-is-building-a-50-billion-natural-gas-giant-as-ai-power-demand-surges/
  - **cited_text**: The company says the deal lowers its free cash flow breakeven to under $2 per MMBtu.
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: Acuerdo de suministro exclusivo de 665.000 MMBtu/d para el campus Homer City (4,4 GW) en Pensilvania
  - **tipo**: declaracion_empresa
  - **source_url**: https://pgjonline.com/news/2025/july/eqt-to-supply-natural-gas-for-data-center-campus-in-pennsylvania
  - **cited_text**: EQT to supply 665,000 MMBtu/day of gas via Texas Eastern and Eastern pipelines to power the 4.4 GW Homer City data center campus
  - **source_date**: 2025-07-15
  - **known_at**: 2025-07-15
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: c12
  - **contenido**: Acción en $49,37 al 24-nov-2026, con rango de 52 semanas $47,94–68,24 (~-25% desde el máximo)
  - **tipo**: hecho
  - **source_url**: https://www.morningstar.com/stocks/xnys/eqt/quote
  - **cited_text**: 52-Week Range: $47.94–68.24
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: secundaria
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
- c7

### bull
- **tesis**: La demanda de gas para generación en PJM (data centers, más centrales como CPV Shay y Homer City) y la segunda ola de exportación de LNG ajustan el balance de gas de EE.UU. Eso sube el Henry Hub de forma sostenida a $4–4,5 y achica la base de Appalachia. EQT es el productor de menor costo, con midstream propio y contratos ligados a PJM, y transforma esa suba en FCF casi sin capex adicional. Con Range y su inventario profundo, sostiene volúmenes y paga deuda, y el múltiplo se re-califica hacia el de una utility de cuasi-infraestructura.
- **supuestos**:
  - Henry Hub promedio ≥$4,25 en 2027–2029
  - EBITDA stand-alone de ~$7,5B en 2029
  - Deuda neta cercana a cero en 2029 y distribuciones crecientes
  - Múltiplo de salida de 7,5x EV/EBITDA por contratos de largo plazo (RPO >$10B)
  - Range cierra con dilución por acción neutral o acretiva
- **contraste_con_calculadoras**: Con EV/EBITDA de 6,8x y FCF yield de 8,8% hoy, el bull pide ~36% más de EBITDA en 3 años (CAGR ~11%), atado al precio del gas y no al volumen. No hay tasa base de commodity en la tabla: uso sin_muestra y P(bull) de 0,25.
- **evidencia**: []

### bear
- **tesis**: El gas es un commodity y la ola de data centers no cambia eso. La oferta responde (Haynesville, gas asociado del Permian, nuevos ductos) y el Henry Hub vuelve a $2,5–3. Los propios recortes de producción del 3T26 (21 Bcfe) y la base que se ensanchó muestran que Appalachia sigue sobreofertada. Los contratos con data centers son una fracción chica del volumen y varios dependen de proyectos con riesgo de ejecución (turbinas, interconexión). La compra de Range en acciones diluye, agrega exposición al mismo commodity y repite el patrón de M&A grande en el pico del ciclo (Equitrans, Chevron Appalachia, Range).
- **supuestos**:
  - Henry Hub promedio ~$2,75 en 2027–2029
  - EBITDA stand-alone de ~$3,8B
  - Múltiplo de 5,5x, típico de un E&P de gas en la parte baja del ciclo
  - El FCF cubre el dividendo pero apenas baja deuda
  - Range diluye por acción o integra con fricción
- **contraste_con_calculadoras**: Con 5,5x × $3,8B = EV de $21B menos deuda neta de ~$4B → equity de ~$17B, ~-45% contra un market cap de $32,2B. No es cero: el negocio de hoy genera caja aun con gas bajo, y la empresa declara un breakeven cerca de $2.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Detalles del proxy/S-4 de Range: relación de canje, acciones a emitir, votos de accionistas y aprobación HSR
  - **fecha_esperada**: 2027-01 a 2027-06
  - **tipo**: otro
- [1]:
  - **descripcion**: Resultados 4T26/FY26 y guía 2027 (volumen, capex, recortes de producción)
  - **fecha_esperada**: 2027-02-18
  - **tipo**: earnings
- [2]:
  - **descripcion**: Primer gas a Homer City y a CPV Shay (inicio del volumen con prima PJM)
  - **fecha_esperada**: 2027-2028
  - **tipo**: contrato
- [3]:
  - **descripcion**: Nuevos acuerdos de suministro de gas para generación o data centers con precio indexado
  - **fecha_esperada**: 2027
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: No pude verificar en sec.gov la relación de canje, la cantidad de acciones a emitir ni el cierre esperado de la compra de Range (pagada 100% en acciones). El puente está modelado sobre EQT sola y la dilución real es desconocida
    - **source_url**: https://www.fool.com/investing/2026/10/26/eqt-is-building-a-50-billion-natural-gas-giant-as-ai-power-demand-surges/
    - **source_date**: 2026-10-26
    - **verification**: media_report
- [1]:
  - **tipo**: M&A_serial
  - **severidad**: media
  - **cita**:
    - **claim**: Tercera adquisición grande en ~2,5 años (Equitrans, activos de Chevron, Range), con riesgo de integración y de pagar en el pico del ciclo
    - **source_url**: https://www.panabee.com/news/eqt-q3-2026-results-highlight-deleveraging-and-strategic-scale-with-range-acquisition
    - **source_date**: 2026-10-27
    - **verification**: media_report
- [2]:
  - **tipo**: precio_commodity_basis
  - **severidad**: media
  - **cita**:
    - **claim**: Recortes estratégicos de 21 Bcfe y base que se ensanchó en el 3T26: señal de sobreoferta regional
    - **source_url**: https://ir.eqt.com/newsroom/news-releases/news-release-details/2026/EQT-Reports-Third-Quarter-2026-Results/default.aspx
    - **source_date**: 2026-10-27
    - **verification**: company_statement
- [3]:
  - **tipo**: brecha_informativa
  - **severidad**: baja
  - **cita**:
    - **claim**: Caída de ~25% desde el máximo de 52 semanas ($68,24) hasta ~$49–52. Probablemente se explica por el gas más débil y la reacción al deal de Range en acciones, pero no lo confirmé con datos de precio a 6 meses
    - **source_url**: https://www.morningstar.com/stocks/xnys/eqt/quote
    - **source_date**: 2026-11-24
    - **verification**: media_report

### falsador
- **afirmacion**: Si el operating income de FY2026 reportado en el 10-K queda por debajo de $2,0B (vs $3,25B en FY25), la tesis de un productor de bajo costo que captura la prima de demanda se cae y pasa a ser un E&P cíclico común
- **fecha_limite**: 2027-03-15
- **que_lo_mataria**: Operating income FY2026 < $2,0B en el 10-K, o Henry Hub a 12 meses < $3,00 sostenido junto con más recortes de producción
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Strip NYMEX Henry Hub a 12 meses (promedio)
  - **umbral**: 3.00 USD/MMBtu
  - **comparador**: menor a $3,00 durante 60 días seguidos, contra el ~$3,5 implícito en el precio actual
  - **fuente_medicion**: NYMEX/CME futures settlement; EIA STEO
  - **accion_si_dispara**: Despertar al PM; recortar 50% si coincide con el falsador XBRL
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 2000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Inicio de entregas con precio indexado a PJM (CPV Shay / Homer City) más cierre de Range con términos públicos
- **months_to_inflection**: 18
- **fundamental_impact_if_successful**: ~1 Bcf/d con prima sobre la base local: unos cientos de millones de USD al año de EBITDA incremental (estimación), material pero no transformador sobre un EBITDA de ~$5,5B
- **independent_evidence**: Contrato definitivo con CPV (tercero, presentado en 8-K); GE Vernova con turbinas para Homer City programadas para 2026; RPO de $10,6B en XBRL
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Total: el FCF propio (~$2,8B en FY25, $283M en el 3T26) financia capex y dividendo; no necesita capital externo para el hito
- **stress_funding_gap**: Con gas a $2,5 el FCF se acerca a cero pero sigue positivo según el breakeven declarado; deuda de $5,6B sin vencimientos críticos verificados. Gap bajo
- **subsequent_capital_need**: Ninguno para monetizar; el riesgo de dilución viene del M&A en acciones (Range), no de necesidad de caja
- **dilution_exposure**: Stand-alone casi nula (0,24% a 12m). La emisión por Range es material y sin cuantificar (estimo 25–35% más de acciones, hipótesis)
- **price_implied_requirements**: EV/EBITDA de ~6,8x y FCF yield de 8,8%: alcanza con un gas plano de ~$3,5 y EBITDA estable. No exige crecimiento de 20% CAGR (no aplica la tasa base gr_sales_20_3y)
- **dependencia_politica_publica**: Media-baja: permisos de ductos (MVP Southgate, expansiones) y de exportación de LNG; no depende de subsidios
- **critical_unverified_assumption**: Que la demanda de generación y LNG absorba la oferta y sostenga el Henry Hub ≥$3,5, y que Range no destruya valor por acción
- **test_de_atraso**: Si la demanda de los data centers llega dos años tarde, EQT sigue generando FCF con gas de ~$3 y paga deuda: el costo es retorno de oportunidad, no pérdida permanente. Diferencia clave con un pre-revenue
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: sin_muestra
  - **fcf_cumulative**: 10000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 5500000000.0
  - **distributions**: 2000000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 6000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 6000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 4000000000.0
  - **distributions**: 1300000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1700000000.0
  - **distributions**: 1300000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: precio_commodity
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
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
  - **motivo**: XBRL: coincide (8.644e+09 ≈ 8.644e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.25e+09 ≈ 3.25e+09)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.126e+09 ≈ 5.126e+09)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.77e+09 ≈ 1.77e+09)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (company_statement)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central c7: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 3/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central c9 sin procedencia
- calibración bull (D3): bull sin ancla empírica (sin_muestra): juicio del analista, no calibrable