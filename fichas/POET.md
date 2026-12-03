# POET — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** especulativa · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-03-31 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Diseñador de motores ópticos integrados (Optical Interposer / EOI) para interconexión de datacenters AI (800G/1.6T). El cuello: integrar láser+óptica+electrónica en un interposer de bajo costo vs la óptica discreta. Captura de valor INCIERTA: compite contra incumbentes (Coherent/Lumentum) y la silicon photonics de los propios hyperscalers/Marvell; aún pre-comercial a escala (revenue $1M/trim).

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.05
- **deuda_neta**: -766105315.0
- **acciones**: 132290739.0
- **caja**: 774372800.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'base': 5.9473, 'bull': 11.6346, 'bear': 4.1475}, 'e_v': 6.3648, 'precio': 4.94, 'retorno_esperado': 0.0881, 'perdida_bear': -0.1604, 'horizonte': 3, 'exige_el_precio': 'rendir 20% a 3a pide ≤ $3.68; hoy $4.94 (retorno esperado 9%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: base
  - **metrica_terminal**: 60000000.0
  - **multiplo_salida**: 4.0
  - **anios**: 3
  - **prob**: 0.4
  - **fcf_cumulative**: -180000000.0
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
  - **nombre**: bull
  - **metrica_terminal**: 200000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: -150000000.0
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
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 15000000.0
  - **multiplo_salida**: 2.0
  - **anios**: 3
  - **prob**: 0.4
  - **fcf_cumulative**: -220000000.0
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

### Falsadores (ficha)
- [0]:
  - **id**: La adopción comercial del EOI es real: s
  - **afirmacion**: La adopción comercial del EOI es real: si al cierre de 2027 el revenue trimestral anualizado no supera ~$40M (el PO de $50M no se materializó en ramp), la tesis de captura de valor en óptica AI está fallando.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 40000000.0
  - **fecha_limite**: 2028-02-28
  - **tipo**: BLANDO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 2.3269
- **recorte**: 5.0526
- **salida**: 9.2359

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Diseñador de motores ópticos integrados (Optical Interposer / EOI) para interconexión de datacenters AI (800G/1.6T). El cuello: integrar láser+óptica+electrónica en un interposer de bajo costo vs la óptica discreta. Captura de valor INCIERTA: compite contra incumbentes (Coherent/Lumentum) y la silicon photonics de los propios hyperscalers/Marvell; aún pre-comercial a escala (revenue $1M/trim).


### Valuacion que exige el precio
EV del negocio ~$83M (market cap $857M − caja $774M): el precio valúa la óptica casi en cero. El reverse-underwriting no exige crecimiento heroico, solo que la tesis NO sea cero — con un piso de caja de ~$4.4/acción.


### Conviccion: 0.38


### Caja neta terminal: 550000000.0 · Dilucion esperada %: 0.05


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Caja + inversiones de corto plazo $774.3M al cierre del Q3'26 (efectivo $276M + inversiones ST $498M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
  - **cited_text**: cash and short-term investments were $774.3 million
  - **source_date**: 2026-11-13
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: liquidez
  - **valor_num**: 774.3
  - **escala**: M
  - **periodo**: instant
- [1]:
  - **claim_id**: c2
  - **contenido**: Caja usada en operaciones $12.7M en el trimestre (~$51M/año) → runway ~15 años con la caja actual.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
  - **cited_text**: cash used in operations ... $12.7 million
  - **source_date**: 2026-11-13
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [2]:
  - **claim_id**: c3
  - **contenido**: Revenue Q3'26 récord de $1.03M (+244% interanual, +80% secuencial) — todavía pre-comercial a escala.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
  - **cited_text**: record revenue of $1,026,087 ... up 244%
  - **source_date**: 2026-11-13
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [3]:
  - **claim_id**: c4
  - **contenido**: Orden de compra inicial de $50M por motores basados en EOI, con roadmap que podría escalar a $500M+ acumulado en 5 años.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000149315226023471/ex99-2.htm
  - **cited_text**: initial $50 million purchase order ... scale to $500+ million
  - **source_date**: 2026-08-01
  - **known_at**: None
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [4]:
  - **claim_id**: c5
  - **contenido**: Capital levantado ~$830M vía private placements (66M acciones) entre may-2025 y may-2026; el tramo de $400M cerró a $21.00/acción con warrant a $26.25.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
  - **cited_text**: $830 million ... private placements ... $21.00 a share ... Warrant ... $26.25
  - **source_date**: 2026-11-13
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [5]:
  - **claim_id**: c6
  - **contenido**: Motores ópticos 800G/1.6T calificados y diseñados en módulos transceptores de varios clientes (hyperscale AI) durante 2024-2025.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.poet-technologies.com/news/poet-technologies-reports-record-q3-2026-revenue-of-1-03m-up-244
  - **cited_text**: 800G Rx engine ... fully qualified ... designed into ... several customers
  - **source_date**: 2026-11-13
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [6]:
  - **claim_id**: c7
  - **contenido**: A $4.92 con ~174M acciones, market cap ~$857M vs $774M de caja → EV del NEGOCIO ~$83-93M (el mercado valúa la óptica casi como cero sobre la caja).
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
  - **cited_text**: trades near its $774 million cash pile
  - **source_date**: 2026-12-03
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None

### tesis_claims_soporte
- c1
- c2
- c3

### bull
- **tesis**: La transición 800G→1.6T en interconexión óptica de datacenters AI adopta los motores EOI de POET; el PO de $50M ramifica hacia el roadmap de $500M y suma design wins → de EV ~$83M (casi cero) a un negocio real.
- **supuestos**:
  - adopción del EOI por 1+ hyperscaler/módulo a volumen en 2027-28
  - POET captura contenido vs la óptica discreta
  - ejecuta el ramp sin quemar la ventaja de costo del interposer
- **contraste_con_calculadoras**: EV ~$83M implica éxito ~nulo; incluso una fracción del roadmap de $500M vale múltiplos del EV actual. El piso: $774M de caja (~$4.4/acción) amortigua el downside.
- **evidencia**: []

### bear
- **tesis**: La óptica integrada de POET NO gana volumen frente a los incumbentes (Coherent/Lumentum) y la silicon photonics de los propios hyperscalers/Marvell; el revenue se estanca en millones y la gerencia quema los $774M por años persiguiendo la tesis.
- **supuestos**:
  - los incumbentes resuelven 1.6T por otro camino
  - el PO de $50M no convierte a revenue material
  - destrucción lenta de caja (burn creciente con el ramp fallido)
- **contraste_con_calculadoras**: El negocio vale ~poco; el valor ≈ caja remanente. Downside acotado por los ~$774M de caja (no es un pre-revenue sin red: el piso es el efectivo, no cero) — pero la caja se erosiona si la tesis no monetiza.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Conversión del PO de $50M (EOI) a revenue reconocido en 2027
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [1]:
  - **descripcion**: Nuevos design wins 1.6T de hyperscalers
  - **fecha_esperada**: 2027-03-31
  - **tipo**: producto

### red_flags
- [0]:
  - **tipo**: brecha_narrativa_vs_revenue
  - **severidad**: alta
  - **cita**:
    - **claim**: roadmap de $500M vs revenue real de $1M/trim; acción cayó de $21 (raise) a $4.92
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
    - **source_date**: 2026-11-13
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: riesgo_destruccion_de_caja
  - **severidad**: media
  - **cita**:
    - **claim**: $774M de caja en manos de una pre-revenue: el riesgo es quemarla por años sin monetizar
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
    - **source_date**: 2026-11-13
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: acciones_feed_vs_xbrl_divergen
  - **severidad**: baja
  - **cita**:
    - **claim**: acciones feed 174M vs XBRL 132M (mar-26, stale) por los raises → ficha datos_conflicted hasta reconciliar
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001437424/000117184326007469/exh_991.htm
    - **source_date**: 2026-11-13
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: La adopción comercial del EOI es real: si al cierre de 2027 el revenue trimestral anualizado no supera ~$40M (el PO de $50M no se materializó en ramp), la tesis de captura de valor en óptica AI está fallando.
- **fecha_limite**: 2028-02-28
- **que_lo_mataria**: El revenue sigue en millones mientras la caja se quema → la óptica de POET no gana volumen vs incumbentes/silicon photonics; la optionality decae a una pila de caja menguante.
- **id**: F-POET-EOIRAMP-2027
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: revenue reconocido del PO de EOI + design wins a volumen
  - **umbral**: PO de $50M convertido a ≥$40M de revenue run-rate en 2027
  - **comparador**: vs el roadmap propio ($500M/5a) y vs la penetración de óptica integrada de Coherent/Lumentum
  - **fuente_medicion**: revenue reportado en los 6-K de POET + disclosures de clientes hyperscaler
  - **accion_si_dispara**: RECORTE_50 y re-evaluar si el piso de caja sigue justificando la opción
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 40000000.0
- **tipo**: BLANDO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Conversión del PO de $50M (EOI) a revenue reconocido + nuevos design wins de hyperscalers a volumen durante 2027
- **months_to_inflection**: 15
- **fundamental_impact_if_successful**: Prueba la tesis de motor óptico integrado → re-rateo desde EV ~$83M (casi la caja) hacia la valuación de un negocio real de óptica AI
- **independent_evidence**: Transición 800G→1.6T en interconexión óptica de datacenters AI (TAM creciente); PO de $50M; motores calificados en hyperscalers
- **traccion_0_4**: 2
- **milestone_funding_coverage**: Sobre-financiado: $774M caja vs ~$51M/año de burn → ~15 años de runway; NO necesita capital por años
- **stress_funding_gap**: Ninguno material: aun doblando el burn, la caja dura ~7 años; no hay riesgo de financiamiento forzado
- **subsequent_capital_need**: Ninguno por años; el capex de escalado cabe holgado en la caja existente
- **dilution_exposure**: Dilución fuerte YA ocurrida (66M acciones, $830M levantado 2025-26); warrants a $26.25 MUY out-of-the-money (precio $4.92) → inmateriales hoy. Riesgo de dilución futura BAJO (sobre-financiado)
- **price_implied_requirements**: EV ~$83M implica éxito casi nulo; una fracción del roadmap de $500M vale múltiplos del EV → el precio implica MENOS éxito del razonable (optionality elegible). Base rate de pre-revenue óptico monetizando a escala: baja, por eso optionality y no core
- **dependencia_politica_publica**: Baja: no depende de subsidio directo (tracción = capex privado de hyperscalers)
- **critical_unverified_assumption**: Que la gerencia despliegue los $774M productivamente y el motor óptico gane volumen REAL vs incumbentes/silicon photonics — el riesgo central es destrucción lenta de caja sin tracción comercial
- **test_de_atraso**: Si la tesis de óptica AI es real pero llega 2 años tarde, los $774M amortiguan la espera (~15a de runway) SIN forzar dilución — ventaja rara en pre-revenue. PERO el riesgo es que la caja se sangre ~$120M en 2 años perdidos hacia una tesis que los incumbentes capturan, y la opción decae
- **analyst_classification**: especulativa

### escenarios
- [0]:
  - **nombre**: base
  - **metrica_terminal**: 60000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 4.0
  - **margen_terminal_pct**: 0.35
  - **anios**: 3
  - **prob**: 0.4
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -180000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: bull
  - **metrica_terminal**: 200000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 0.4
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: sin_muestra
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 15000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.0
  - **margen_terminal_pct**: 0.2
  - **anios**: 3
  - **prob**: 0.4
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -220000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: pre_revenue
- **arquetipo_confirmado**: pre_revenue
- **override_razon**: None
- **metrica_obligatoria_nombre**: funding_gap
- **metrica_obligatoria_bajo**: 0.0
- **metrica_obligatoria_alto**: 0.0
- **banda_inputs**:
  - **p_implicita_alto**: 0.1
  - **p_razonada_bajo**: 0.25
- **precio_referencia**: 4.92
- **financing_gap**: 0.0
- **permanent_loss_mechanism**: La gerencia quema los $774M por años persiguiendo adopción óptica que capturan los incumbentes → el piso de caja se erosiona sin que el negocio alcance escala comercial.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.743e+08 ≈ 7.744e+08)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): bull sin ancla empírica (sin_muestra): juicio del analista, no calibrable