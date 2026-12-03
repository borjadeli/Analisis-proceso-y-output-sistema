# IESC — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Construcción y EPC de datacenters · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-20 · **Visto hasta:** None


## Tesis (resumen de la ficha)

IES Holdings (IESC) es un contratista eléctrico y de infraestructura de EE.UU. con 4 segmentos. Communications hace cableado y baja tensión para data centers. Infrastructure Solutions fabrica envolventes y equipos de potencia a medida, sobre todo para DC. Commercial & Industrial está cada vez más expuesto a DC. Residential depende de los housing starts. En el cuello dc_build no es EPC ni GC: es subcontratista especializado y fabricante de equipos de potencia. Captura valor por la escasez de mano de obra calificada y de capacidad de fabricación. Esa captura tiene límites: el poder de compra de 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: -75770000.0
- **acciones**: 39911931.0
- **caja**: 75770000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 470.2637, 'base': 257.4165, 'bear': 93.1566}, 'e_v': 250.0371, 'precio': 209.095, 'retorno_esperado': 0.0457, 'perdida_bear': -0.5545, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $142.96; hoy $209.09 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1300000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.22
  - **fcf_cumulative**: 2400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1000000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 850000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 4
  - **prob**: 0.45
  - **fcf_cumulative**: 1600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 3500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **multiplo_salida**: 7.5
  - **anios**: 4
  - **prob**: 0.33
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 3000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: El EBIT de IES no es un pico de un año: 
  - **afirmacion**: El EBIT de IES no es un pico de un año: el operating income FY27 (10-K esperado ~nov-2027) se mantiene ≥ $550M. Si cae por debajo, la tesis de margen de mitad de ciclo alto queda invalidada.
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 550000000.0
  - **fecha_limite**: 2027-11-30
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 142.9595
- **recorte**: 183.7847
- **salida**: 345.6579

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
IES Holdings (IESC) es un contratista eléctrico y de infraestructura de EE.UU. con 4 segmentos. Communications hace cableado y baja tensión para data centers. Infrastructure Solutions fabrica envolventes y equipos de potencia a medida, sobre todo para DC. Commercial & Industrial está cada vez más expuesto a DC. Residential depende de los housing starts. En el cuello dc_build no es EPC ni GC: es subcontratista especializado y fabricante de equipos de potencia. Captura valor por la escasez de mano de obra calificada y de capacidad de fabricación. Esa captura tiene límites: el poder de compra de hyperscalers y colos, la capacidad que suman FIX, EME, STRL y los privados, y una demanda incremental atada casi toda al capex de IA. Es un negocio de servicios cíclico, no un peaje. DELTA 2026-12-02: no hay filings nuevos desde el 10-K del 2026-11-20. El cambio material es el precio: pasó de $166,04 a $204,90 (+23%) en una semana y quedó en ~el máximo post-split (~$204). No pude verificar la causa porque la herramienta de búsqueda no estuvo disponible en esta corrida. Los fundamentales del 10-K siguen válidos; lo que se deterioró es la asimetría.


### Valuacion que exige el precio
A $204,90 con 39,91M de acciones, el market cap es de $8,18B. Con caja más inversiones de corto plazo de ~$444M y sin deuda, el EV es de ~$7,73B. El EV del pack ($8,10B) usa una "liquidez" vieja de 2023 y la subestima.
- EV/EBIT FY26 ($606M): ~12,8x (antes 10,8x).
- EV/Q4 anualizado ($869M): ~8,9x.
- EV/RPO: ~2,2x.
- FCF yield (pack): 4,4%.
A ~11–12x, múltiplo ya alto para un contratista, el precio exige un EBIT sostenido de ~$650–700M. Eso es ~15% por encima del FY26: requiere que el margen de ~13,5–15% no revierta y que el revenue siga creciendo. Antes alcanzaba con que el EBIT no cayera por debajo de $450–500M. Con un EBIT de mitad de ciclo de $500–650M y un múltiplo de 11–13x, el valor por acción es de ~$149–223: el precio está en el tercio alto del rango. Ya no hay margen de seguridad sobre el escenario de reversión.


### Conviccion: 0.38


### Caja neta terminal: 1340000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue FY26 (cierre sep-2026) de $4.478B, +32.8% vs $3.371B FY25
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Revenues 4,477,915 (miles USD), FY2026 10-K
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 4477915000.0
  - **escala**: 
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Operating income FY26 de $605.7M (margen ~13.5%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Operating income 605,697 (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 605697000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Remaining performance obligations de $3.483B al cierre FY26 (vs ~$2.8B en Q3)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Remaining performance obligations 3,482,958 (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 3482958000.0
  - **escala**: 
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Flujo operativo FY26 de $364.5M (~68% del net income: capital de trabajo absorbe caja)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Net cash provided by operating activities 364,516 (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 364516000.0
  - **escala**: 
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja $155.1M + inversiones de corto plazo $288.9M, deuda de largo plazo 0
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Cash and cash equivalents 155,102; Short-term investments 288,929 (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 155102000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Acciones en circulación 39.91M vs 19.85M un año antes; consistente con split 2:1, no emisión (dilución 12m de 101% del pack es artefacto)
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Shares outstanding 39,911,931
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 39911931.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: Gross profit FY26 de $1.189B (margen bruto ~26.6%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
  - **cited_text**: Gross profit 1,189,334 (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 1189334000.0
  - **escala**: 
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: Q4 FY26: revenue ~$1.39B (+55% a/a), operating income ~$217M (margen ~15.6%) — derivado de FY menos 9M
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=8-K
  - **cited_text**: Derivado: revenue FY 4,477,915 menos 9M; operating income FY 605,697 menos 9M (miles USD)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: El board autorizó $350M adicionales de recompra
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=8-K
  - **cited_text**: Board authorized an additional $350 million share repurchase (8-K/press release 2026-11-20, según dossier previo)
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Precio $204.90 al 2026-12-02 (+23% vs $166.04 del 2026-11-25); market cap $8.18B
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/IESC
  - **cited_text**: precio = 204.9 USD (data pack, Yahoo Finance)
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C5

### bull
- **tesis**: IES es el subcontratista eléctrico, de comunicaciones y de equipos de potencia que gana share en la construcción de data centers de IA. El Q4 FY26 aceleró: revenue +55%, EBIT +108% y margen de 15,6%. Las RPO de $3,48B crecen más rápido de lo que se convierten: visibilidad hasta FY28. Sin deuda, con ~$444M de liquidez y $350M nuevos de recompra. Si el margen de Q4 resulta estructural (mix de equipos de potencia fabricados, escasez de mano de obra), el EBITDA llega a ~$1,3B en FY30 y el precio actual es <9x el Q4 anualizado.
- **supuestos**:
  - Revenue ~$8B en FY30 (~16% CAGR) con margen EBITDA ~16%
  - El capex de IA y DC sigue creciendo hasta 2029 sin pausa
  - La capacidad de fabricación de Infrastructure Solutions escala sin erosionar margen
  - Recompras de ~$1B a precios medios ~$250
- **contraste_con_calculadoras**: El bull (EBITDA de $1,3B a 12x más ~$1,8B de caja neta) da ~$480/acción en 4 años: MOIC ~2,3x desde $205. El ancla margin_expand_5y (~20%) limita la P(bull) a 0,22: sostener márgenes de pico durante 4–5 años es la excepción.
- **evidencia**: []

### bear
- **tesis**: IES es un subcontratista cíclico sin foso que reporta márgenes de pico de un solo ciclo, el del capex de IA. Los hyperscalers y los GCs licitan proyecto a proyecto, y FIX, EME, STRL y los privados suman capacidad. Cuando la mano de obra se normalice o el capex de IA se pause, el margen vuelve al 8–10%. Las RPO se convierten sin reposición y el múltiplo se comprime a 7–8x EBITDA. La conversión de caja ya es floja (OCF ~68% del NI), Residential sigue débil y el accionista controlante decide la asignación de capital. Tras un +23% en una semana sin catalizador verificado, el precio descuenta el bull más que el base.
- **supuestos**:
  - EBITDA FY30 de ~$400M (revenue ~$4,5B, margen ~9%)
  - Múltiplo de 7,5x de contratista en baja de ciclo
  - FCF acumulado de ~$0,9B, ~$0,5B en recompras a precios altos que destruyen valor
- **contraste_con_calculadoras**: El bear da ~$3,0B de EV más ~$0,84B de caja neta, ~$105/acción: −49% desde $205 (antes −37% desde $166). El precio de hoy amplió el downside relativo al upside.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Earnings Q1 FY27 (10-Q dic-2026): margen operativo vs 15.6% de Q4 y RPO vs $3.48B
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: Guías de capex 2027 de hyperscalers (MSFT/GOOGL/AMZN/META) en earnings de enero-febrero
  - **fecha_esperada**: 2027-02-15
  - **tipo**: otro
- [2]:
  - **descripcion**: Ejecución de la recompra de $350M (acciones retiradas en 10-Q)
  - **fecha_esperada**: 2027-05-10
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: 10-K FY27: operating income y RPO (falsador)
  - **fecha_esperada**: 2027-11-20
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El precio subió de $166.04 (2026-11-25) a $204.90 (2026-12-02), +23% en una semana, sin filing nuevo; la búsqueda no estuvo disponible para explicarlo
    - **source_url**: https://finance.yahoo.com/quote/IESC
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: margen_pico_ciclo
  - **severidad**: media
  - **cita**:
    - **claim**: Margen operativo Q4 ~15.6% vs histórico 8-10%; ciclo único de capex de IA
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
    - **source_date**: 2026-11-20
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: conversion_caja
  - **severidad**: baja
  - **cita**:
    - **claim**: OCF FY26 $364.5M ~68% del net income por capital de trabajo
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
    - **source_date**: 2026-11-20
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: gobierno_controlante
  - **severidad**: baja
  - **cita**:
    - **claim**: Accionista controlante (Tontine/Jeffrey Gendell) decide asignación de capital
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=DEF+14A
    - **source_date**: 2026-01-01
    - **verification**: analyst_prior
- [4]:
  - **tipo**: dato_pack_stale
  - **severidad**: baja
  - **cita**:
    - **claim**: liquidez/cash_and_sti del pack son de 2023 (75.8M); EV del pack sobreestimado ~$370M; dilucion_12m 101% es artefacto del split
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001048268&type=10-K
    - **source_date**: 2026-11-20
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: El EBIT de IES no es un pico de un año: el operating income FY27 (10-K esperado ~nov-2027) se mantiene ≥ $550M. Si cae por debajo, la tesis de margen de mitad de ciclo alto queda invalidada.
- **fecha_limite**: 2027-11-30
- **que_lo_mataria**: Un operating income FY27 < $550M (margen revirtiendo hacia 10% con revenue plano) mientras pares como EME/FIX sostienen márgenes: pérdida de pricing o share, no solo ciclo.
- **id**: F-IESC-EBIT-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: operating_income_loss FY27 y margen operativo IESC vs margen operativo FY de EME y FIX
  - **umbral**: EBIT < $550M, o margen IESC más de 300 pb por debajo del promedio EME/FIX
  - **comparador**: Promedio de margen operativo reportado de EMCOR (EME) y Comfort Systems (FIX) en sus 10-K del mismo año
  - **fuente_medicion**: XBRL SEC companyfacts (OperatingIncomeLoss, Revenues) de IESC, EME y FIX
  - **accion_si_dispara**: Despertar al PM: recorte 50% y revisión de la tesis de margen estructural
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 550000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Q1-Q2 FY27: confirmar margen operativo ≥14% con RPO ≥$3.3B, lo que mostraría que el Q4 no fue un pico puntual
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Valida un EBIT run-rate de ~$800M+ (EV/EBIT ~9-10x) y sostiene el valor de mitad de ciclo en el extremo alto (~$220+)
- **independent_evidence**: RPO en el 10-K de $3,48B (+~25% t/t). Pares FIX y EME reportan backlogs de DC récord. Capex de hyperscalers en alza (evidencia de la industria; no re-verificada en esta corrida).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente financiado: sin deuda, ~$444M de liquidez, OCF de $365M/año. No necesita capital externo.
- **stress_funding_gap**: Ninguno: aun con el margen al 8%, sigue generando caja. El riesgo es de valuación, no de solvencia.
- **subsequent_capital_need**: Solo capex de capacidad de fabricación, autofinanciable
- **dilution_exposure**: Baja: sin convertibles ni warrants; recompra activa. La dilución del pack es un artefacto del split 2:1.
- **price_implied_requirements**: A ~12,8x EV/EBIT FY26, el precio exige un EBIT sostenido de ~$650–700M: mantener el margen de 13,5–15% con crecimiento. Es expansión o sostenimiento de margen pico, que logra ~20% de las empresas (margin_expand_5y).
- **dependencia_politica_publica**: Baja. Indirecta vía permisos y energía para DC y vía tasas (Residential).
- **critical_unverified_assumption**: Que el margen de 13,5–15,6% sea parcialmente estructural (mix de equipos de potencia fabricados) y no solo escasez cíclica de mano de obra.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el negocio sigue generando caja y recomprando: no hay riesgo de financiamiento y el retorno se diluye en el tiempo pero no desaparece. El riesgo real no es el atraso sino la reversión: llegar a FY29 con el ciclo de DC enfriándose y el múltiplo comprimido.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1300000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 16.0
  - **anios**: 4
  - **prob**: 0.22
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 2400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1000000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 850000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 13.0
  - **anios**: 4
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 3500000.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.5
  - **margen_terminal_pct**: 9.0
  - **anios**: 4
  - **prob**: 0.33
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 3000000.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: EBIT normalizado de mitad de ciclo (USD)
- **metrica_obligatoria_bajo**: 500000000.0
- **metrica_obligatoria_alto**: 650000000.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 149.0
  - **valor_mitad_ciclo_alto**: 223.0
- **precio_referencia**: 204.9
- **financing_gap**: None
- **permanent_loss_mechanism**: Comprar a múltiplo de pico sobre márgenes de pico: si el capex de DC se pausa y el margen revierte al 8-10%, el EBIT cae a la mitad y el múltiplo se comprime, sin que la caja compense (pérdida estimada ~50%).
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** review


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.478e+09 ≈ 4.478e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.057e+08 ≈ 6.057e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.483e+09 ≈ 3.483e+09)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.645e+08 ≈ 3.645e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.551e+08 ≈ 1.551e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.991e+07 ≈ 3.991e+07)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.189e+09 ≈ 1.189e+09)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C8 sin procedencia
- no-central C9 sin procedencia
- no-central C10 sin procedencia
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea