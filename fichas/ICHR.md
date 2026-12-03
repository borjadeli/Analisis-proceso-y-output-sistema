# ICHR — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Subsistemas WFE (RF power, vacío, flujo, válvulas, piezas) · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-03 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Proveedor de subsistemas de entrega de gases y fluidos (RF power, vacío, flujo, válvulas, módulos) para el equipamiento de fabricación de semiconductores (WFE). El cuello: es el contenido crítico outsourceado por los OEMs (Lam, AMAT) que prefieren comprar el subsistema integrado. Captura de valor FRÁGIL: 76% de las ventas en 2 clientes que podrían insourcear o presionar precio.

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.12
- **deuda_neta**: -199386000.0
- **acciones**: 37576306.0
- **caja**: 312209000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'base': 71.5065, 'bull': 118.7913, 'bear': 29.4493}, 'e_v': 72.8134, 'precio': 29.785, 'retorno_esperado': 0.3471, 'perdida_bear': -0.0113, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $47.88; hoy $29.79 (retorno esperado 35%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: base
  - **metrica_terminal**: 1900000000.0
  - **multiplo_salida**: 1.4
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12
- [1]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **multiplo_salida**: 1.8
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1100000000.0
  - **multiplo_salida**: 0.9
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 50000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12

### Falsadores (ficha)
- [0]:
  - **id**: La palanca operativa normalizada del cic
  - **afirmacion**: La palanca operativa normalizada del ciclo es real: si en 2 trimestres consecutivos de 2027 el operating income trimestral queda por debajo de $15M con revenue trimestral ≥$340M, el modelo de margen (base del valor mid-cycle) no se sostiene.
  - **metrica**: operating_income_loss_q
  - **operador**: <
  - **umbral**: 15000000.0
  - **fecha_limite**: 2027-11-30
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 47.876
- **recorte**: 57.8016
- **salida**: 94.3004

### Factores de carga
- **cadena_semis**: 1.0
- **ai_datacenter_capex**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Proveedor de subsistemas de entrega de gases y fluidos (RF power, vacío, flujo, válvulas, módulos) para el equipamiento de fabricación de semiconductores (WFE). El cuello: es el contenido crítico outsourceado por los OEMs (Lam, AMAT) que prefieren comprar el subsistema integrado. Captura de valor FRÁGIL: 76% de las ventas en 2 clientes que podrían insourcear o presionar precio.


### Valuacion que exige el precio
EV ~$0.85B / revenue 0.9x: el precio no paga el valor mid-cycle; exige solo normalización del ciclo (GM hacia 20% a $2B revenue), no crecimiento heroico.


### Conviccion: 0.45


### Caja neta terminal: 150000000.0 · Dilucion esperada %: 0.12


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue Q3 FY2026 de $328.7M, +37% interanual y +12% secuencial (récord).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000076/ex-991_26q3xearnings.htm
  - **cited_text**: revenue of $328.7 million
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue_q
  - **valor_num**: 328.699
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Gross profit Q3 $52.0M → gross margin 16% (+190 bps secuencial, sobre el techo de guía).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000076/ex-991_26q3xearnings.htm
  - **cited_text**: gross margin was 16%
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit_q
  - **valor_num**: 52.048
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Operating income Q3 de $22.8M (palanca operativa del ciclo en marcha).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000076/ex-991_26q3xearnings.htm
  - **cited_text**: operating income
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss_q
  - **valor_num**: 22.81
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Caja y equivalentes $213.5M; liquidez total ~$312M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000076/ex-991_26q3xearnings.htm
  - **cited_text**: cash and cash equivalents
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 213.503
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: c5
  - **contenido**: Deuda de largo plazo (term loan) $112.8M; posición de caja NETA positiva ~$100M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000069/ichr-20260626.htm
  - **cited_text**: long-term debt
  - **source_date**: 2026-08-01
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: long_term_debt
  - **valor_num**: 112.823
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: Concentración de clientes: Applied Materials 39.2% + Lam Research 37.1% = 76% de las ventas 2025, SIN contratos de volumen mínimo de largo plazo.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1652535/000162828025003666/ex-991_24q4xearnings.htm
  - **cited_text**: Applied Materials 39.2% ... Lam Research 37.1%
  - **source_date**: 2026-02-20
  - **known_at**: None
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [6]:
  - **claim_id**: c7
  - **contenido**: Guía Q4 FY2026 revenue $345-365M (midpoint +8% secuencial; FY2026 ~+30%).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000076/ex-991_26q3xearnings.htm
  - **cited_text**: fourth quarter revenue of $345 million to $365 million
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [7]:
  - **claim_id**: c8
  - **contenido**: Modelo de margen: GM objetivo 20% a revenue de $2-3B, con flow-through incremental 25-30%.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/02/ichor-ichr-q3-2026-earnings-call-transcript/
  - **cited_text**: long-term gross-margin target of 20%
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None
- [8]:
  - **claim_id**: c9
  - **contenido**: WFE proyectado a ~$135B en 2027 (recuperación del ciclo), favorable a OEMs y subsistemas.
  - **tipo**: estimacion
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/02/ichor-ichr-q3-2026-earnings-call-transcript/
  - **cited_text**: WFE will expand to $135 billion in 2027
  - **source_date**: 2026-11-02
  - **known_at**: None
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: None
  - **valor_num**: None
  - **escala**: 
  - **periodo**: None

### tesis_claims_soporte
- c1
- c2
- c3
- c6
- c8

### bull
- **tesis**: Upcycle WFE impulsado por IA/HBM y recuperación de NAND; ICHR escala revenue hacia $2B+ y la palanca operativa lleva el GM al modelo del 20%, multiplicando el owner-FCF normalizado desde una base deprimida.
- **supuestos**:
  - WFE → $135B en 2027 y sigue
  - GM converge a 19-20% a ~$2B revenue (flow-through 25-30%)
  - los 2 clientes grandes NO extraen la palanca incremental vía precio
- **contraste_con_calculadoras**: A $28 y EV ~$0.85B, EV/revenue 0.9x: el precio NO paga el mid-cycle; el bull exige normalizar el GM, no un múltiplo heroico.
- **evidencia**: []

### bear
- **tesis**: El ciclo WFE rueda o AMAT/Lam insourcean/consolidan proveedores; con 76% en 2 clientes y sin contratos, el revenue cae más rápido que la base de costos y el GM queda estancado ~16% — el valor normalizado no existe.
- **supuestos**:
  - corrección de capex de memoria/foundry en 2027-28
  - presión de precio de los 2 clientes dominantes
  - el capital de trabajo del ramp consume caja (ganó $21M, la caja cayó $40M en el trimestre)
- **contraste_con_calculadoras**: En el bear el negocio vale ~lo de hoy sin el upcycle: revenue ~$1.1B y GM 15% → EV ~1.0x revenue, cerca del precio actual (downside acotado por la caja neta positiva, no por la tesis).
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Earnings Q4 FY2026 (valida la guía $345-365M y la progresión de GM)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Expansión de GM hacia 18%+ al escalar revenue 2027
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: concentracion_clientes
  - **severidad**: alta
  - **cita**:
    - **claim**: 76% de ventas en AMAT+Lam sin contratos de volumen mínimo
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1652535/000162828025003666/ex-991_24q4xearnings.htm
    - **source_date**: 2026-02-20
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: capital_de_trabajo_consume_caja
  - **severidad**: media
  - **cita**:
    - **claim**: ganó $21M pero la caja cayó ~$40M en el trimestre (build de WC en el ramp)
    - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/02/ichor-ichr-q3-2026-earnings-call-transcript/
    - **source_date**: 2026-11-02
    - **verification**: company_statement
- [2]:
  - **tipo**: dilucion_sbc_elevada
  - **severidad**: baja
  - **cita**:
    - **claim**: acciones +~9% interanual por SBC
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001652535/000165253526000069/ichr-20260626.htm
    - **source_date**: 2026-08-01
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: La palanca operativa normalizada del ciclo es real: si en 2 trimestres consecutivos de 2027 el operating income trimestral queda por debajo de $15M con revenue trimestral ≥$340M, el modelo de margen (base del valor mid-cycle) no se sostiene.
- **fecha_limite**: 2027-11-30
- **que_lo_mataria**: GM estancado ~16% por presión de precio de AMAT/Lam (76% de ventas) o mix adverso → el owner-FCF normalizado colapsa y la tesis de valor mid-cycle se rompe.
- **id**: F-ICHR-OPLEVER-2027
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: gross margin a mitad de ciclo / flow-through incremental
  - **umbral**: ≥19% GM a ~$2B revenue (vs el 25-30% incremental que la empresa afirma)
  - **comparador**: vs Ultra Clean Holdings (UCTT), el comparable directo de subsistemas WFE, y vs el propio modelo
  - **fuente_medicion**: gross margin reportado en 10-Q/10-K de ICHR y UCTT
  - **accion_si_dispara**: RECORTE_50 y re-underwriting del valor normalizado
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss_q
- **operador**: <
- **umbral**: 15000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: GM anual cruzando ~18-20% a medida que el revenue 2027 supera $1.5-2B, probando el modelo de flow-through incremental
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: 20% GM a $2B+ revenue ~duplica el operating income normalizado vs 2025 y re-ratea el owner-FCF/acción
- **independent_evidence**: WFE proyectado a $135B en 2027 (industria); planes de capex de AMAT/Lam; GM Q3 +190 bps sobre guía
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: $213M caja, ~$100M caja neta, generador a mitad de ciclo; no necesita capital
- **stress_funding_gap**: El capital de trabajo del ramp consume caja (ganó $21M, caja cayó $40M en el trimestre) pero liquidez ~$312M lo cubre
- **subsequent_capital_need**: Ninguno estructural; capex ~$30-40M/año autofinanciado
- **dilution_exposure**: Dilución por SBC ~9% LTM (elevada); sin convertibles ni warrants; term loan $112.8M
- **price_implied_requirements**: A $28 (~$1.0B market cap) vs owner-FCF mid-cycle ~$3.5/acción, el precio implica ~8x FCF normalizado (debajo de pares); exige normalización del ciclo, no crecimiento heroico
- **dependencia_politica_publica**: Indirecta: el capex de semis depende de CHIPS/controles de exportación, pero no es dependencia de subsidio directo
- **critical_unverified_assumption**: Que el modelo de 20% GM se sostiene al escalar — i.e., que los 2 clientes grandes (76%) no capturan la palanca incremental vía precio
- **test_de_atraso**: Si el upcycle es real pero llega 2 años tarde, ICHR igual atraviesa primero un trough; con caja neta positiva sobrevive, pero 2 años perdidos de una cíclica hacen que el múltiplo de ENTRADA sea todo: comprar cerca del valor mid-cycle protege, comprar en earnings pico no
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: base
  - **metrica_terminal**: 1900000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.4
  - **margen_terminal_pct**: 0.19
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [1]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.8
  - **margen_terminal_pct**: 0.21
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: sin_muestra
  - **fcf_cumulative**: 300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1100000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 0.9
  - **margen_terminal_pct**: 0.15
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 50000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12

### factores_carga
- [0]:
  - **factor**: cadena_semis
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: normalized_owner_fcf_per_share
- **metrica_obligatoria_bajo**: 2.8
- **metrica_obligatoria_alto**: 4.2
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 38.0
  - **valor_mitad_ciclo_alto**: 58.0
- **precio_referencia**: 28.02
- **financing_gap**: None
- **permanent_loss_mechanism**: Insourcing de clientes o downshift estructural del WFE erosiona el contenido por subsistema; con 76% de revenue concentrado, cae más rápido de lo que la base de costos fijos puede ajustar.
- **status**: COMPLETE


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
  - **motivo**: XBRL: coincide (3.287e+08 ≈ 3.287e+08)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.205e+07 ≈ 5.205e+07)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.281e+07 ≈ 2.281e+07)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.135e+08 ≈ 2.135e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.128e+08 ≈ 1.128e+08)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central c6: fuente NO primaria (company_statement) — no es un hecho verificado
- central c8: fuente NO primaria (media_o_busqueda) — no es un hecho verificado
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): bull sin ancla empírica (sin_muestra): juicio del analista, no calibrable