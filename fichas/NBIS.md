# NBIS — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Neoclouds / GPU clouds (CoreWeave, Nebius, IREN, etc.) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-20 · **Conocido hasta:** 2026-04-30 · **Visto hasta:** None


## Tesis (resumen de la ficha)

DELTA 2026-11-20. Lo único nuevo que pude verificar (llegué al límite de búsquedas después de una sola) es el precio: NBIS cayó casi 14% el 20-nov-26 en una venta generalizada del sector tecnológico. Pasó de $106 en el dossier previo a $81,31 (−23%). No encontré ningún filing ni evento propio de la empresa que explique la caída: el driver visible es el sector (beta de IA/neoclouds), no la empresa. La tesis de negocio queda IGUAL. Nebius (holding holandesa, reporta por 6-K) es un neocloud de GPU full-stack: data centers propios o arrendados, GPUs NVIDIA y software de nube/inferencia para hypers

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.32
- **deuda_neta**: 369300000.0
- **acciones**: 259597352.0
- **caja**: 3733900000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 679.7579, 'base': 134.8048, 'bear': 12.8969}, 'e_v': 110.2053, 'precio': 114.2, 'retorno_esperado': -0.0089, 'perdida_bear': -0.8871, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $63.01; hoy $114.20 (retorno esperado -1%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 33000000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 4
  - **prob**: 0.06
  - **fcf_cumulative**: -25000000000.0
  - **new_equity_proceeds**: 8000000000.0
  - **new_equity_shares**: 53000000.0
  - **new_debt**: 30000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 13000000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 4
  - **prob**: 0.47
  - **fcf_cumulative**: -35000000000.0
  - **new_equity_proceeds**: 6000000000.0
  - **new_equity_shares**: 75000000.0
  - **new_debt**: 30000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 5400000000.0
  - **multiplo_salida**: 4.0
  - **anios**: 4
  - **prob**: 0.47
  - **fcf_cumulative**: -20000000000.0
  - **new_equity_proceeds**: 4000000000.0
  - **new_equity_shares**: 133000000.0
  - **new_debt**: 15000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05

### Falsadores (ficha)
- [0]:
  - **id**: Nebius financia el capex 2027 mayormente
  - **afirmacion**: Nebius financia el capex 2027 mayormente con prepagos y deuda respaldada por contratos, sin depender de equity, y con un margen comparable al líder. Si al 2027-09-30 las acciones en circulación superan 300M (más de ~15% de dilución sobre ~260M), la tesis de autofinanciamiento cae.
  - **metrica**: shares_outstanding
  - **operador**: >
  - **umbral**: 300000000.0
  - **fecha_limite**: 2027-09-30
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 63.0102
- **recorte**: 81.0042
- **salida**: 499.6423

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-20


### Negocio y posicion en el cuello
DELTA 2026-11-20. Lo único nuevo que pude verificar (llegué al límite de búsquedas después de una sola) es el precio: NBIS cayó casi 14% el 20-nov-26 en una venta generalizada del sector tecnológico. Pasó de $106 en el dossier previo a $81,31 (−23%). No encontré ningún filing ni evento propio de la empresa que explique la caída: el driver visible es el sector (beta de IA/neoclouds), no la empresa. La tesis de negocio queda IGUAL. Nebius (holding holandesa, reporta por 6-K) es un neocloud de GPU full-stack: data centers propios o arrendados, GPUs NVIDIA y software de nube/inferencia para hyperscalers (Microsoft, Meta), labs de IA y empresas. Datos de Q3-26, que vienen del dossier previo y no pude re-verificar en sec.gov en esta pasada: revenue $980,8M, primer operating income positivo ($50,4M), adj. EBITDA $465,8M (47,5%), RPO ~$38,7B, caja $7,43B + $1,22B restringida. Cómo captura valor: renta de escasez mientras la demanda de cómputo energizado supere la oferta. Pero no es dueña del cuello: NVIDIA se queda con el margen del hardware, los hyperscalers pueden internalizar la capacidad y CoreWeave, IREN, Oracle y los propios hyperscalers resuelven el mismo cuello. Sus ventajas son ~75% de potencia propia contratada y prepagos que financian el capex. El riesgo estructural es que el cuello se libere hacia 2028-29 mientras carga $40-45B de capex en 2027. Ojo con el pack: caja $3,68B, revenue $529,8M, EV/revenue 45,6x y runway 12 meses salen del 10-K FY25 (known_at 2026-04-30, más de 120 días) y están desactualizados.


### Valuacion que exige el precio
A $81,31 (market cap $23,8B; EV ≈ $25,7B usando la caja y deuda de sep-26, net debt ≈ $1,9B) el precio paga ~3,7x el ARR guiado (>$7B a feb-27) y ~14x el adj. EBITDA anualizado de Q3. El EV/revenue de 45,6x del pack usa el revenue FY25 y no sirve. Con un múltiplo terminal de 6x EBITDA en 2030 y ~$30B+ de deuda neta adicional por el capex 2027-30, para justificar el precio actual con una tasa de descuento de ~15% hacen falta ~$10-11B de EBITDA en 2030 (≈ $19-20B de revenue al 55%). Eso es un CAGR de revenue de ~55%/año desde ~$3,2B en 2026. La exigencia baja respecto de $106 (~$12-13B de EBITDA) pero sigue siendo un CAGR que en la tabla de tasas base logra ≤2-3% de las empresas. El RPO (~$38,7B) cubre una parte y el resto depende de capacidad no construida ni financiada en firme.


### Conviccion: 0.36


### Caja neta terminal: -31000000000.0 · Dilucion esperada %: 0.32


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: El 20-nov-2026 NBIS cayó casi 14% en una venta generalizada del sector tecnológico; market cap ~$24,35B.
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9213147/nebius-group-nbis-shares-plunge-nearly-14-amid-tech-sector-selloff-on-november-20-2026
  - **cited_text**: came amid a widespread technology sector downturn
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [1]:
  - **claim_id**: c2
  - **contenido**: Revenue FY25 de $529,8M (FY24: $117,5M), +351% a/a.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=10-K
  - **cited_text**: Revenue 529.8 (XBRL companyfacts FY2025)
  - **source_date**: 2026-04-30
  - **known_at**: 2026-04-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 529.8
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: c3
  - **contenido**: Caja de $3.678M al cierre de FY25.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=10-K
  - **cited_text**: Cash and cash equivalents 3,678.1 (XBRL companyfacts)
  - **source_date**: 2026-04-30
  - **known_at**: 2026-04-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 3678.1
  - **escala**: M
  - **periodo**: instant
- [3]:
  - **claim_id**: c4
  - **contenido**: Pérdida operativa de $611,7M en FY25 y OCF FY25 negativo (−$384,8M), con capex de $4.066M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=10-K
  - **cited_text**: Operating loss (611.7) (XBRL companyfacts FY2025)
  - **source_date**: 2026-04-30
  - **known_at**: 2026-04-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -611.7
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: c5
  - **contenido**: Q3-26: revenue $980,8M (+571% a/a), operating income +$50,4M, adj. EBITDA $465,8M (47,5%). Dato del dossier previo, NO re-verificado en esta actualización.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=6-K
  - **cited_text**: Q3-26 revenue 980.8M; operating income 50.4M (6-K Q3-26, según dossier previo)
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-11
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: 980.8
  - **escala**: M
  - **periodo**: Q
- [5]:
  - **claim_id**: c6
  - **contenido**: Caja a 30-sep-26 de $7,43B + $1,22B restringida; RPO ~$38,7B concentrado en Microsoft/Meta; OCF 9M +$4,23B por prepagos (dossier previo, no re-verificado).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=6-K
  - **cited_text**: cash 7.43B; RPO 38.7B (6-K Q3-26, según dossier previo)
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-11
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: 7430.0
  - **escala**: M
  - **periodo**: instant
- [6]:
  - **claim_id**: c7
  - **contenido**: La empresa guía un ARR de más de $7B hacia feb-27, un capex 2027 de $40-45B y un payback de ~19 meses por MW (declaración de la empresa).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=6-K
  - **cited_text**: ARR guidance >$7B; 2027 capex $40-45B (según dossier previo)
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-11
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Al precio de $81,31, el market cap es ~$23,8B y el EV ajustado por la caja y la deuda de sep-26 es ≈ $25,7B: ≈3,7x el ARR guiado y ≈14x el adj. EBITDA anualizado de Q3.
  - **tipo**: inferencia
  - **source_url**: https://www.gurufocus.com/news/9213147/nebius-group-nbis-shares-plunge-nearly-14-amid-tech-sector-selloff-on-november-20-2026
  - **cited_text**: Market Cap: $24.35 billion
  - **source_date**: 2026-11-20
  - **known_at**: 2026-11-20
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c2
- c3
- c4

### bull
- **tesis**: La escasez de cómputo energizado dura hasta 2029+. Nebius convierte >4-5 GW de potencia contratada (75% propia) en capacidad vendida por adelantado, con prepagos que financian el capex, y el payback de ~19 meses transforma los $40-45B de capex 2027 en ~$30B+ de EBITDA hacia 2030. La caída de noviembre es beta sectorial: los contratos con Microsoft y Meta no cambiaron, así que el precio más bajo mejora el punto de entrada.
- **supuestos**:
  - El precio por GPU-hora de última generación no cae más de 25-30% hasta 2029
  - Al menos ~60% del capex 2027 se financia con prepagos y deuda respaldada por contratos
  - Margen de adj. EBITDA ≥60% a escala
  - Microsoft y Meta renuevan o amplían en lugar de internalizar
  - La dilución hasta 2030 se mantiene por debajo de ~25%
- **contraste_con_calculadoras**: El bull exige un CAGR de revenue de ~70-80% por 4 años (EBITDA de $33B en 2030). Contra la fila gr_sales_40_5y (~3%) es un evento de cola. Recibe P=0,06 (2x la tasa base) solo porque el RPO de ~$38,7B ya contratado da visibilidad que la cohorte no tiene.
- **evidencia**: []

### bear
- **tesis**: Nebius es un revendedor apalancado de GPUs NVIDIA en un ciclo de capex. La venta del 20-nov es una primera señal de que el mercado empieza a descontar el fin del ciclo de IA. El cuello de potencia y GPU se libera hacia 2028, los hyperscalers internalizan, el precio por GPU-hora colapsa como en cualquier commodity de capacidad, y los $40-45B de capex 2027 quedan financiados con deuda y dilución sobre activos que se deprecian en 5 años. El EBITDA de los contratos existentes no alcanza a cubrir la deuda y el equity queda como una opción fuera de dinero.
- **supuestos**:
  - El precio por GPU-hora cae más de 50% hacia 2028 por sobreoferta
  - Microsoft y Meta no renuevan al vencer y su capex propio absorbe la demanda
  - Para cerrar el capex hace falta emitir equity a precios bajos (>40% de dilución)
  - El EBITDA de 2030 queda en ~$5B, el que dan los contratos actuales
- **contraste_con_calculadoras**: El bear vale ≈ el EBITDA contratado de hoy (~$5,4B × 4x) menos ~$18B de deuda neta. El valor por acción queda en un dígito ($5-15) frente a $81. La caja de hoy no acota el downside porque la quema del capex comprometido la consume.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4-26/FY26 (6-K/20-F o 10-K): ARR vs. guía >$7B, margen y estructura del financiamiento del capex 2027
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [1]:
  - **descripcion**: Cierre del financiamiento del capex 2027 (deuda con colateral en contratos vs. equity/ATM)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Nuevos contratos multianuales con hyperscalers o labs (o la no renovación de alguno)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [3]:
  - **descripcion**: Energización de nuevos sitios propios (GW) en tiempo
  - **fecha_esperada**: 2027-09-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El precio cayó de $106 a $81,31 (−23%) desde el dossier previo. La única explicación encontrada es una venta sectorial del 20-nov (−14% ese día); no verifiqué si hubo un evento propio (emisión, guía, contrato) en las semanas anteriores.
    - **source_url**: https://www.gurufocus.com/news/9213147/nebius-group-nbis-shares-plunge-nearly-14-amid-tech-sector-selloff-on-november-20-2026
    - **source_date**: 2026-11-20
    - **verification**: media_report
- [1]:
  - **tipo**: datos_desactualizados
  - **severidad**: media
  - **cita**:
    - **claim**: El último filing periódico del pack es el 10-K FY25 (known_at 2026-04-30, más de 120 días). Los datos de Q3-26 vienen del dossier previo y no se re-verificaron en sec.gov en esta pasada.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845
    - **source_date**: 2026-04-30
    - **verification**: analyst_prior
- [2]:
  - **tipo**: financiamiento_capex
  - **severidad**: alta
  - **cita**:
    - **claim**: El capex 2027 guiado de $40-45B equivale a ~2x el market cap actual; buena parte se financiaría con deuda y equity.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=6-K
    - **source_date**: 2026-11-11
    - **verification**: company_statement
- [3]:
  - **tipo**: concentracion_clientes
  - **severidad**: media
  - **cita**:
    - **claim**: El RPO está concentrado en Microsoft y Meta, que además son competidores potenciales vía capex propio.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001513845&type=6-K
    - **source_date**: 2026-11-11
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Nebius financia el capex 2027 mayormente con prepagos y deuda respaldada por contratos, sin depender de equity, y con un margen comparable al líder. Si al 2027-09-30 las acciones en circulación superan 300M (más de ~15% de dilución sobre ~260M), la tesis de autofinanciamiento cae.
- **fecha_limite**: 2027-09-30
- **que_lo_mataria**: Emisiones de equity, ATM o conversiones que lleven las acciones por encima de 300M, o un margen de adj. EBITDA más de 15 pp por debajo del de CoreWeave por dos trimestres seguidos.
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Margen de adj. EBITDA trimestral de Nebius vs. CoreWeave
  - **umbral**: Nebius < CoreWeave − 15 pp en 2 trimestres consecutivos
  - **comparador**: CoreWeave (CRWV), el líder neocloud comparable
  - **fuente_medicion**: Resultados trimestrales reportados por ambas (6-K de Nebius, 10-Q/8-K de CoreWeave)
  - **accion_si_dispara**: Recorte de 50% de la posición y revisión de la tesis de captura de renta
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: shares_outstanding
- **operador**: >
- **umbral**: 300000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Cierre del financiamiento del capex 2027 con deuda respaldada por contratos y prepagos (sin equity material), más un ARR ≥$7B confirmado en los resultados FY26
- **months_to_inflection**: 7
- **fundamental_impact_if_successful**: Valida que el crecimiento se autofinancia y reduce la dilución esperada de ~30% a <15%; el EBITDA 2028 pasa a estar contratado y financiado
- **independent_evidence**: Contratos multianuales con Microsoft y Meta (contrapartes investment grade) dentro de un RPO de ~$38,7B; CoreWeave cerró financiamientos con colateral en contratos de hyperscalers, lo que muestra que el mercado de deuda existe. La venta sectorial del 20-nov muestra que el apetito de riesgo por neoclouds se está enfriando.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Parcial. La caja de sep-26 (~$7,4B + $1,2B restringida) más los prepagos cubren la construcción de 2026 y el inicio de 2027, pero no los $40-45B de 2027; para eso hace falta deuda nueva todavía no comprometida
- **stress_funding_gap**: Si el mercado de crédito o equity para IA se cierra (señal: la venta de nov-26), el gap 2027 es de ~$25-30B; habría que recortar o diferir capex y resignar crecimiento
- **subsequent_capital_need**: Alto: capex adicional 2028-30 de decenas de miles de millones y recambio de GPUs cada ~5 años
- **dilution_exposure**: Alta. Convertibles por ~$4,2B (parte in-the-money) y probable equity adicional; la dilución estimada al 2030 en el escenario base es ~30%
- **price_implied_requirements**: ~$10-11B de EBITDA en 2030 (CAGR de revenue ~55% por 4 años), un nivel que logra ≤2-3% de las empresas comparables (gr_sales_50_5y/gr_sales_40_5y)
- **dependencia_politica_publica**: Baja: no depende de subsidios. Hay riesgo indirecto por controles de exportación de GPUs y permisos de red eléctrica
- **critical_unverified_assumption**: Que el precio por GPU-hora no colapse antes de que el capex 2027 haga su payback (~19 meses según la empresa)
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el capex se financia con más equity a precios bajos, las GPUs de 2027 se deprecian mientras esperan clientes y el payback se corre a un mundo de sobreoferta. El atraso destruye buena parte del valor: con activos de vida corta y apalancamiento, un atraso de 2 años es casi el bear
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 33000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 60.0
  - **anios**: 4
  - **prob**: 0.06
  - **ancla_tasa_base**: gr_sales_40_5y
  - **fcf_cumulative**: -25000000000.0
  - **new_equity_proceeds**: 8000000000.0
  - **new_equity_shares**: 53000000.0
  - **new_debt**: 30000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 13000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 55.0
  - **anios**: 4
  - **prob**: 0.47
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -35000000000.0
  - **new_equity_proceeds**: 6000000000.0
  - **new_equity_shares**: 75000000.0
  - **new_debt**: 30000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 5400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 4.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 4
  - **prob**: 0.47
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -20000000000.0
  - **new_equity_proceeds**: 4000000000.0
  - **new_equity_shares**: 133000000.0
  - **new_debt**: 15000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05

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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.298e+08 ≈ 5.298e+08)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.678e+09 ≈ 3.678e+09)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-6.117e+08 ≈ -6.117e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central c5 sin procedencia
- no-central c6 sin procedencia
- no-central c7 sin procedencia
- calibración bull (D3): ancla 'gr_sales_40_5y' no verificada contra la fuente — informa, no gatea