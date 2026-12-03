# CRWV — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-12 · **Visto hasta:** None


## Tesis (resumen de la ficha)

CoreWeave (CRWV) es el neocloud más grande: alquila capacidad de GPU NVIDIA, sobre todo con contratos plurianuales de laboratorios de IA (OpenAI), hyperscalers (Meta, Microsoft) y cada vez más empresas. Q3-26: revenue $3,66B (+168% interanual), ingreso operativo GAAP $207M, backlog $132,5B, más de 1,7 GW de potencia activa y más de 4,6 GW contratados. Por qué captura valor: tiene escala de ejecución (rating Platinum ClusterMAX de SemiAnalysis tres veces seguidas), acceso prioritario a NVIDIA y potencia contratada, en un momento en que el cuello real es energía + GPUs entregadas. Captura parcia

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: 13128000000.0
- **acciones**: 465847732.0
- **caja**: 4184000000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 460.3081, 'base': 164.4842, 'bear': 8.3489}, 'e_v': 169.0016, 'precio': 55.673, 'retorno_esperado': 0.32, 'perdida_bear': -0.85, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $96.63; hoy $55.67 (retorno esperado 32%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 36000000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 4
  - **prob**: 0.2
  - **fcf_cumulative**: -50000000000.0
  - **new_equity_proceeds**: 5000000000.0
  - **new_equity_shares**: 50000000.0
  - **new_debt**: 45000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 24000000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 4
  - **prob**: 0.45
  - **fcf_cumulative**: -60000000000.0
  - **new_equity_proceeds**: 10000000000.0
  - **new_equity_shares**: 160000000.0
  - **new_debt**: 50000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 9000000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 4
  - **prob**: 0.35
  - **fcf_cumulative**: -30000000000.0
  - **new_equity_proceeds**: 8000000000.0
  - **new_equity_shares**: 670000000.0
  - **new_debt**: 22000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FY2026 reportado en el 
  - **afirmacion**: Si el revenue de FY2026 reportado en el 10-K queda por debajo de $12.500M (≈4% debajo del piso de la guía de $13,0B dada en noviembre), la conversión de backlog a revenue (energización/entrega) está fallando y la tesis infra contratada se debilita
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 12500000000.0
  - **fecha_limite**: 2027-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 96.6272
- **recorte**: 124.2212
- **salida**: 338.3402

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
CoreWeave (CRWV) es el neocloud más grande: alquila capacidad de GPU NVIDIA, sobre todo con contratos plurianuales de laboratorios de IA (OpenAI), hyperscalers (Meta, Microsoft) y cada vez más empresas. Q3-26: revenue $3,66B (+168% interanual), ingreso operativo GAAP $207M, backlog $132,5B, más de 1,7 GW de potencia activa y más de 4,6 GW contratados. Por qué captura valor: tiene escala de ejecución (rating Platinum ClusterMAX de SemiAnalysis tres veces seguidas), acceso prioritario a NVIDIA y potencia contratada, en un momento en que el cuello real es energía + GPUs entregadas. Captura parcial: el margen lo comparte con NVIDIA (proveedor con poder de precio) y con clientes concentrados que tienen poder de negociación y pueden construir su propia capacidad. El cuello está en estado de 'promesa': si la potencia y las GPUs dejan de escasear (los hyperscalers construyen lo suyo, entran NBIS/IREN/APLD), el precio del alquiler de GPU tiende al costo de capital. En ese caso CRWV es una utility apalancada (~$47B de deuda), no un compounder. Lo que acá es tesis es el diferencial entre el retorno del activo y el costo de su deuda (interés neto de $846M por trimestre), no el crecimiento del sector.


### Valuacion que exige el precio
Market cap de $30,8B. El EV del pack ($43,9B, 8,6x revenue) usa una deuda vieja de $17,3B. Con la deuda real (~$47B) y caja de $4,1B, el EV ronda los $73-74B: ~5,6x el revenue guiado para 2026 ($13,15B) y ~5,0x el run-rate del Q3. Con un margen EBITDA ajustado de ~60% (típico del modelo), el múltiplo ronda 8-9x EBITDA 2026. El precio exige convertir el backlog de $132B a margen sostenido mientras se refinancian ~$40B+ por año de capex con un spread positivo sobre el costo de la deuda. Implícitamente, alcanza revenue ≥$35-45B y EBITDA ≥$20B hacia 2029-30 con deuda neta estabilizada en ~$90-100B. Si el ROIC del activo GPU (vida útil de 4-6 años) cae debajo del ~9-10% que cuesta la deuda, el equity no vale nada aunque el revenue crezca.


### Conviccion: 0.35


### Caja neta terminal: -93000000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue Q3 2026 de $3.661M vs $1.365M en Q3 2025; ingreso operativo $207M
  - **tipo**: hecho
  - **source_url**: https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx
  - **cited_text**: Revenue · $ · 3,661 · $ · 1,365 Operating expenses · 3,454 · 1,313 Operating income · $ · 207
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3661.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Ingreso operativo GAAP Q3 2026 de $207M
  - **tipo**: hecho
  - **source_url**: https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx
  - **cited_text**: Operating income · $ · 207 · $ · 52
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 207.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: RPO de $132,3B al 30/09/2026 (backlog $132,5B); 36% se reconoce en ≤24 meses y 38% entre los meses 25 y 48 (10-Q Q3 2026)
  - **tipo**: hecho
  - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
  - **cited_text**: Revenue backlog $132.5bn and RPO $132.3bn at 30 Sep 2026 ... 36% of RPO is expected to be recognized within 24 months
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 132.3
  - **escala**: B
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Pérdida neta Q3 2026 de $709M después de $846M de gasto neto por intereses
  - **tipo**: hecho
  - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
  - **cited_text**: net loss $709m after $846m interest
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: -709.0
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: Deuda total cercana a $47B al cierre del Q3 2026 (el long_term_debt del pack, de $17,3B, está desactualizado: es de mayo)
  - **tipo**: hecho
  - **source_url**: https://www.cnbc.com/2026/11/10/coreweave-crwv-q3-earnings-report-2026.html
  - **cited_text**: CoreWeave owed almost $47 billion in debt at the end of the third quarter
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-10
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 47.0
  - **escala**: B
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Capex 2026 guiado en $37-39B
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx
  - **cited_text**: We now expect full year 2026 capital expenditures of $37 billion to $39 billion
  - **source_date**: 2026-11-10
  - **known_at**: 2026-11-10
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 38.0
  - **escala**: B
  - **periodo**: FY
- [6]:
  - **claim_id**: C7
  - **contenido**: Guía de revenue FY2026 de $13,0-13,3B
  - **tipo**: declaracion_empresa
  - **source_url**: https://vestedfinance.com/blog/us-stocks/coreweave-q3-earnings-2026/
  - **cited_text**: Full-year 2026 revenue is now expected at $13.0 to $13.3 billion.
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-11
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 13.15
  - **escala**: B
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: Convertibles 2,875% con vencimiento 2033 por $4,2B, conversión ~$97,85 (10,2194 acciones por $1.000) y capped call con cap de $199,70
  - **tipo**: hecho
  - **source_url**: https://blockspace.media/insight/coreweave-closes-4-2-billion-convertible-notes-offering/
  - **cited_text**: The notes initially convert at 10.2194 Class A shares per $1,000 of principal, equal to about $97.85 per share.
  - **source_date**: 2026-09-23
  - **known_at**: 2026-09-23
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 4.2
  - **escala**: B
  - **periodo**: instant
- [8]:
  - **claim_id**: C9
  - **contenido**: Más de 1,7 GW de potencia activa, más de 4,6 GW contratados; meta del CEO: más de 8 GW activos en 2030
  - **tipo**: declaracion_empresa
  - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
  - **cited_text**: more than 1.7 GW active, more than 4.6 GW contracted (Q3 2026) | more than 8 GW active by 2030 (CEO target)
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: La acción cayó ~40% en el mes previo a los resultados, junto con el sector de infraestructura de IA, por la suba de tasas; sigue 57% debajo del máximo de 52 semanas ($138,25)
  - **tipo**: hecho
  - **source_url**: https://www.cnbc.com/2026/11/10/coreweave-crwv-q3-earnings-report-2026.html
  - **cited_text**: The stock has lost about 40% of its value in the past month, alongside a broader slide in the AI infrastructure trade.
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
  - **contenido**: El principal cliente pesó 30% del revenue en Q3 2026 (67% en FY2025): la concentración baja pero sigue siendo alta
  - **tipo**: hecho
  - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
  - **cited_text**: Top Customer Share 67% in FY2025 and 30% in Q3 2026
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Caja de $4.122M al 30/09/2026
  - **tipo**: hecho
  - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
  - **cited_text**: CoreWeave Q3 2026 revenue rose 168% to $3.66bn
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 4122.0
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- C1
- C3
- C12

### bull
- **tesis**: CRWV es el operador de referencia de la ola de compute de IA. El backlog contratado ($132B, 36% en ≤24 meses) asegura crecer >60% anual hasta 2028, y el margen operativo ya pasó a doble dígito ajustado un trimestre antes de lo previsto. La deuda es mayormente DDTL ligada a contratos específicos, autoamortizable con el flujo de cada contrato. Cuando baje la intensidad de capex (2029-30), el FCF gira a positivo y el mercado revaloriza a múltiplos de infraestructura contratada. La diversificación (más de la mitad de los clientes nuevos de 2026 vienen de fuera de IA/tech; top cliente 67%→30%) reduce el riesgo de contraparte.
- **supuestos**:
  - Revenue 2030 ~$60B y EBITDA ~$36B (margen 60%)
  - Múltiplo de salida 9x EBITDA (infra contratada con crecimiento todavía >15%)
  - El precio del alquiler de GPU se mantiene sobre el costo de capital en Blackwell/Rubin
  - Refinanciación disponible a <9%; dilución por equity limitada (~50M acciones)
  - OpenAI y los demás laboratorios cumplen sus compromisos
- **contraste_con_calculadoras**: El EV real de ~$74B contra un EBITDA terminal de $36B×9 = $324B, menos una deuda neta terminal de ~$85B, da un equity de ~$240B, ~4-5x el actual. El ancla de tasa base (líder tecnológico que captura la ola, ~25%) limita la P(bull) a ≤0,2. El pack muestra runway de 6,9 meses (5,3 en estrés): el bull depende de que los mercados de deuda sigan abiertos; no es autofinanciado.
- **evidencia**: []

### bear
- **tesis**: CRWV es un carry trade apalancado sobre un activo que se deprecia rápido. Pierde $709M por trimestre con $846M de intereses, y la deuda (~$47B) crece más rápido que el EBITDA porque el capex de 2026 ($37-39B) triplica el revenue. Cuando la oferta de GPUs y potencia se normalice (hyperscalers con capacidad propia, NBIS/IREN/APLD sumando GW, chips propios de los clientes), el precio por hora cae y los contratos que vencen se renuevan con descuento. La contraparte más grande de varios años (OpenAI) no es investment grade y depende de seguir levantando capital. Con suba de tasas, los refinanciamientos se encarecen y aparecen ventas de equity a precios bajos o covenants que se gatillan. Como 64% del RPO se reconoce después de 24 meses, el backlog no protege el equity si se renegocia.
- **supuestos**:
  - EBITDA 2030 ~$9B (precio de GPU a costo de capital; renovaciones con -40%)
  - Múltiplo 5x EBITDA (activo commodity apalancado)
  - Capex recortado: FCF acumulado de -$30B igual, por compromisos ya firmados
  - Emisión de ~$8B de equity a ~$12/acción (≈670M acciones nuevas) para evitar default
  - Deuda neta terminal ≥ EV → equity ≈ 0
- **contraste_con_calculadoras**: EV terminal de $45B contra deuda neta ~$80B+: el equity del común vale ~0 y la dilución es masiva. El pack ya marca un runway de 6,9 meses (estrés: 5,3) y flag de instrumentos dilutivos = 1. La caída de ~57% desde el máximo de $138 y de ~40% en un mes alrededor de octubre-noviembre, con el sector, muestra que el mercado ya precia parte de este riesgo de tasas.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados de Q4/FY2026 y guía de revenue y capex 2027 + plan de financiamiento 2027
  - **fecha_esperada**: 2027-02/03
  - **tipo**: earnings
- [1]:
  - **descripcion**: Cumplir 1,85 GW activos a fin de 2026 (energización de sitios)
  - **fecha_esperada**: 2026-12-31
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Nuevas facilidades DDTL / emisión de high yield o convertibles para el capex de 2027
  - **fecha_esperada**: 2027-H1
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: Renovaciones o ampliaciones de contratos con hyperscalers investment grade y nuevos laboratorios
  - **fecha_esperada**: 2027
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: apalancamiento_extremo
  - **severidad**: alta
  - **cita**:
    - **claim**: Deuda de casi $47B e interés neto de $846M en el trimestre, que se come todo el ingreso operativo ($207M)
    - **source_url**: https://www.cnbc.com/2026/11/10/coreweave-crwv-q3-earnings-report-2026.html
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [1]:
  - **tipo**: dato_pack_desactualizado
  - **severidad**: media
  - **cita**:
    - **claim**: El long_term_debt del pack ($17,3B, mayo 2026) subestima la deuda (~$47B al Q3): EV/revenue de 8,57x mal calculado; el EV real es ~$74B
    - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
    - **source_date**: 2026-11-11
    - **verification**: media_report
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Movimiento de >30% en 6 meses (de ~$80 en septiembre y $138 de máximo a ~$49-55). Se atribuye a tasas y a la caída del sector de infraestructura de IA, sin un evento idiosincrático identificado; tampoco pude confirmar el detalle del rebote posterior a $55
    - **source_url**: https://www.cnbc.com/2026/11/10/coreweave-crwv-q3-earnings-report-2026.html
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [3]:
  - **tipo**: inventario_instrumentos_incompleto
  - **severidad**: media
  - **cita**:
    - **claim**: Solo verifiqué los convertibles 2033 ($4,2B). Hay 158M de acciones antidilutivas en el XBRL: puede haber otros convertibles u opciones que no inventarié
    - **source_url**: https://blockspace.media/insight/coreweave-closes-4-2-billion-convertible-notes-offering/
    - **source_date**: 2026-09-23
    - **verification**: media_report
- [4]:
  - **tipo**: concentracion_contraparte
  - **severidad**: media
  - **cita**:
    - **claim**: Top cliente con 30% del revenue en Q3-26 (67% en FY25); compromisos grandes de OpenAI, que no es investment grade
    - **source_url**: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
    - **source_date**: 2026-11-11
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue de FY2026 reportado en el 10-K queda por debajo de $12.500M (≈4% debajo del piso de la guía de $13,0B dada en noviembre), la conversión de backlog a revenue (energización/entrega) está fallando y la tesis infra contratada se debilita
- **fecha_limite**: 2027-03-31
- **que_lo_mataria**: Revenue FY2026 < $12,5B en el 10-K, o, por el lado externo, precio de alquiler de H100/B200 con caída >40% interanual en índices de terceros (sobreoferta de compute)
- **id**: F-CRWV-REV-FY26
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Precio de mercado por hora de alquiler de GPU H100/B200 (USD por GPU-hora)
  - **umbral**: Caída >40% interanual o H100 < $1,50 por GPU-hora
  - **comparador**: Costo de capital por GPU-hora implícito de CRWV (depreciación a 6 años + interés ~9%)
  - **fuente_medicion**: Índices de precios de GPU de terceros (SemiAnalysis, Ornn/GPU price indices) y listas de precio públicas de neoclouds comparables (NBIS, Lambda)
  - **accion_si_dispara**: Despertar al PM: recorte 50% y revisión del supuesto de renovación de contratos
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 12500000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el margen operativo GAAP sostenga >10% con revenue trimestral >$5B y que el gasto por intereses baje como % del EBITDA (cobertura EBIT/interés >1x) en 2027
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Probaría que el spread retorno-del-activo vs costo-de-deuda es positivo a escala: el equity pasa de opción apalancada a infraestructura contratada refinanciable a menor costo
- **independent_evidence**: Rating Platinum ClusterMAX de SemiAnalysis por tercera vez; backlog de $132,5B con hyperscalers (Meta, Microsoft) además de OpenAI; Q3 superó el consenso ($3,66B vs $3,55B)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Parcial. Caja de $4,1B más DDTL comprometidas (por ejemplo la DDTL 5.5 de $2,6B) financian los contratos ya firmados. El capex de 2027 (probablemente >$40B) no está totalmente comprometido.
- **stress_funding_gap**: El pack da runway de 6,9 meses (5,3 en estrés). Si se cierran los mercados de deuda, el gap 2027 es de ~$30-40B y depende de facilidades nuevas.
- **subsequent_capital_need**: Llegar a 8 GW en 2030 exige del orden de $100B+ de capex adicional, financiado mayormente con deuda garantizada por contratos
- **dilution_exposure**: Convertibles 2033 a $97,85 (cubiertos con capped call hasta $199,70), equity compensation (158M acciones antidilutivas en XBRL) y riesgo de ampliación de capital si se cierra el crédito
- **price_implied_requirements**: Revenue ≥$35-45B y EBITDA ≥$20B hacia 2029-30 sin dilución masiva: CAGR de ventas >50% por 5 años desde $5,1B (FY25). La tasa base gr_sales_50_5y es ~2%, mitigada por el backlog contratado.
- **dependencia_politica_publica**: Baja de forma directa (sin subsidios). Indirecta: política energética e interconexión de la red en EE.UU., y controles de exportación de chips para la expansión en Asia.
- **critical_unverified_assumption**: Que los contratos de los meses 25-48+ (64% del RPO) se cumplan y se renueven a precios por encima del costo de capital, sin renegociaciones de contrapartes no investment grade
- **test_de_atraso**: Si todo sale bien pero dos años tarde, el capex ya comprometido sigue devengando intereses (~$3,4B anuales al ritmo actual) sin el revenue correspondiente. Aparecen covenants y refinanciamientos caros y probablemente equity a precio bajo: el atraso destruye una parte grande del valor por acción y no solo lo posterga. Muy sensible al atraso.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 36000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 60.0
  - **anios**: 4
  - **prob**: 0.2
  - **ancla_tasa_base**: tech_leader_captura
  - **fcf_cumulative**: -50000000000.0
  - **new_equity_proceeds**: 5000000000.0
  - **new_equity_shares**: 50000000.0
  - **new_debt**: 45000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 24000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: 55.0
  - **anios**: 4
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -60000000000.0
  - **new_equity_proceeds**: 10000000000.0
  - **new_equity_shares**: 160000000.0
  - **new_debt**: 50000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 9000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 4
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -30000000000.0
  - **new_equity_proceeds**: 8000000000.0
  - **new_equity_shares**: 670000000.0
  - **new_debt**: 22000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.1

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5
- [2]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: infra
- **arquetipo_confirmado**: infra
- **override_razon**: None
- **metrica_obligatoria_nombre**: cobertura del EV (~$74B, deuda real) por backlog de contrapartes investment grade
- **metrica_obligatoria_bajo**: 0.6
- **metrica_obligatoria_alto**: 1.0
- **banda_inputs**:
  - **cobertura_ig_bajo**: 0.6
- **precio_referencia**: 55.42
- **financing_gap**: 40000000000.0
- **permanent_loss_mechanism**: Que el retorno de las GPUs, a precios de renovación, caiga debajo del costo de la deuda (~$47B, creciendo) y obligue a refinanciar con equity a precios de crisis o a reestructurar, dejando al común subordinado sin valor.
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
  - **motivo**: XBRL: coincide (3.661e+09 ≈ 3.661e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.07e+08 ≈ 2.07e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.323e+11 ≈ 1.323e+11)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.122e+09 ≈ 4.122e+09)

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'tech_leader_captura' no verificada contra la fuente — informa, no gatea