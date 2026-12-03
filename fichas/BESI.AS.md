# BESI.AS — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** PARCIAL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** None · **Visto hasta:** None


## Tesis (resumen de la ficha)

DELTA 2026-12-02 (SIN VERIFICACIÓN FRESCA: el web_search no estaba disponible en esta corrida, así que no pude chequear filings ni noticias posteriores al dossier previo, basado en el 3T26). Besi (Euronext: BESI) fabrica equipos de back-end (die attach, packaging, plating) y es el líder de facto en hybrid bonding (HB) die-to-wafer, que es el cuello del empaquetado avanzado para IA: chiplets de lógica, HBM4E/5 y CPO con pitch menor a 10µm. Por qué captura valor Besi: tiene 23 clientes de HB y más de 215 sistemas acumulados (declaración de la empresa, 3T26), y Applied Materials eligió asociarse 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.02
- **deuda_neta**: -255929927.51000005
- **acciones**: 79050402.0
- **caja**: 640361371.85
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 359.1419, 'base': 187.0789, 'bear': 52.6789}, 'e_v': 175.0422, 'precio': 146.6, 'retorno_esperado': 0.0453, 'perdida_bear': -0.6407, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $111.24; hoy $146.60 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2700000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 4
  - **prob**: 0.18
  - **fcf_cumulative**: 2600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1900000000.0
  - **buyback_shares**: 2000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2000000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1400000000.0
  - **buyback_shares**: 1500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 950000000.0
  - **multiplo_salida**: 4.0
  - **anios**: 4
  - **prob**: 0.32
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 550000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FY2027 reportado es men
  - **afirmacion**: Si el revenue de FY2027 reportado es menor a $1.050M (crecimiento <~10% vs TTM) mientras el mercado de equipos de ensamblaje crece, Besi no está capturando la ola de empaquetado avanzado vía HB.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1050000000.0
  - **fecha_limite**: 2028-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 111.2425
- **recorte**: 128.6613
- **salida**: 263.98

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
DELTA 2026-12-02 (SIN VERIFICACIÓN FRESCA: el web_search no estaba disponible en esta corrida, así que no pude chequear filings ni noticias posteriores al dossier previo, basado en el 3T26). Besi (Euronext: BESI) fabrica equipos de back-end (die attach, packaging, plating) y es el líder de facto en hybrid bonding (HB) die-to-wafer, que es el cuello del empaquetado avanzado para IA: chiplets de lógica, HBM4E/5 y CPO con pitch menor a 10µm. Por qué captura valor Besi: tiene 23 clientes de HB y más de 215 sistemas acumulados (declaración de la empresa, 3T26), y Applied Materials eligió asociarse (co-desarrollo y participación en camino a ~20%) en lugar de competir. Esa sociedad funciona también como piso estratégico por la opción de M&A. Data pack actual: revenue TTM $959M (+45,6% YoY), EBIT $389M (~40,5% de margen), liquidez $642M contra deuda LP $385M. Riesgos estructurales sin cambios: (a) el HBM puede quedarse más tiempo en TCB/fluxless (Hanmi, ASMPT, Hanwha, K&S); (b) HB propio de los clientes o equipos chinos locales, con China ~40% de las órdenes de 3T26; (c) Applied podría capturar el front-end del flujo integrado. El crecimiento del mercado de ensamblaje es del sector, no necesariamente capturable por Besi.


### Valuacion que exige el precio
Precio €144,8; market cap $12,4B; EV $12,15B, que es 12,7x revenue TTM y ~31x EBIT TTM. El precio bajó ~8% respecto del dossier previo (~$13,5B de market cap). Con 4 años y un múltiplo terminal de 17–20x EBIT (≈7–9x ventas con margen de 42–45%), el precio exige ~$1,9–2,1B de ingresos en 2030, es decir ~19–22% de CAGR por 4 años y un margen sostenido en zona pico. Por tasa base, ≥20% de CAGR por 5 años lo logra ~12% de las empresas y por 3 años ~22%, con reversión de margen dominante (expansión sostenida ~20%). El precio sigue descontando el escenario base de management sin margen de seguridad para el ciclo (caídas de −30% a −40% en 2019 y 2023).


### Conviccion: 0.4


### Caja neta terminal: 500000000.0 · Dilucion esperada %: 0.02


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue TTM ≈ $959M, +45,6% YoY frente a FY previo ($659M).
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/BESI.AS/financials
  - **cited_text**: revenue = 958806512.74 USD; revenue_fy_prev = 658507317.07 USD
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 958.8
  - **escala**: M
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Resultado operativo TTM ≈ $389M (margen operativo ~40%), consistente con poder de precio en HB y die attach avanzado.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/BESI.AS/financials
  - **cited_text**: operating_income_loss = 388728924.46 USD
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 388.7
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Liquidez $642M vs deuda LP $385M: caja neta positiva ~$256M, sin necesidad de financiamiento.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/BESI.AS/balance-sheet
  - **cited_text**: liquidez = 641610857.45 USD; long_term_debt = 385181554.47 USD
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: liquidez
  - **valor_num**: 641.6
  - **escala**: M
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Margen bruto TTM ≈ $621M (~65% sobre revenue).
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/quote/BESI.AS/financials
  - **cited_text**: gross_profit = 620549163.11 USD
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 620.5
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Besi reporta 23 clientes de hybrid bonding y >215 sistemas HB acumulados al 3T26 (dato del dossier previo, no re-verificado).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.besi.com/investor-relations/press-releases/
  - **cited_text**: 23 hybrid bonding customers; >215 systems cumulative (Q3-26 release, per prior dossier)
  - **source_date**: 2026-10-23
  - **known_at**: 2026-10-23
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Applied Materials co-desarrolla la solución integrada de HB y está subiendo su participación en Besi de 9% a ~20% (dossier previo, no re-verificado).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.besi.com/investor-relations/press-releases/
  - **cited_text**: Applied Materials stake increase to ~20% (per prior dossier)
  - **source_date**: 2026-10-23
  - **known_at**: 2026-10-23
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: ~40% de las órdenes del 3T26 vinieron de China; la guía del 4T26 fue plana por entregas diferidas (dossier previo).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.besi.com/investor-relations/press-releases/
  - **cited_text**: China ~40% of Q3-26 orders; Q4-26 guidance flat (per prior dossier)
  - **source_date**: 2026-10-23
  - **known_at**: 2026-10-23
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: El EV de ~$12,15B equivale a 12,7x revenue TTM y 19,6x gross profit.
  - **tipo**: inferencia
  - **source_url**: https://finance.yahoo.com/quote/BESI.AS/key-statistics
  - **cited_text**: enterprise_value = 12151698940.0 USD; ev_revenue = 12.67 x
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: search_summary
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3

### bull
- **tesis**: HB pasa de nicho a estándar en 2027-2029 (SoIC/chiplets lógicos, HBM4E/HBM5 de 16+ capas, CPO). Besi + Applied se quedan con la mayoría del HB die-to-wafer, los ingresos llegan a ~$2,7B en 2030 con margen operativo cercano al 50%, y el mercado sostiene un múltiplo premium con piso de takeover de Applied.
- **supuestos**:
  - Adopción de HB en HBM desde HBM4E/HBM5 (2027-28) en al menos 2 de los 3 fabricantes de memoria
  - Cuota de Besi en HB D2W >60% hasta 2030
  - Margen operativo ~48-50% en 2030
  - Múltiplo de salida 10x ventas (~20x EBIT)
  - Las restricciones a China no recortan más de 15% de las órdenes
- **contraste_con_calculadoras**: El bull requiere ~29% de CAGR por 4 años desde $0,96B (gr_sales_30_5y ~6%, gr_sales_20_5y ~12%). P(bull)=0,18, por debajo de 2x la tasa base ancla. MOIC bull aprox. 2,2x sobre EV actual más distribuciones.
- **evidencia**: []

### bear
- **tesis**: Esto es un pico de ciclo de capex de IA. El HBM se queda en TCB/fluxless (JEDEC relajó la altura de stack), el HB queda limitado a lógica premium con pocos clientes, la guía plana del 4T26 anticipa estiramiento de órdenes y el ~40% de China es frágil frente a controles de exportación. En 2027-28 el ciclo se da vuelta: ingresos de ~$0,95B, margen de 25-30% y múltiplo de back-end (K&S/ASMPT, 2-4x ventas).
- **supuestos**:
  - Revenue 2030 ≈ $0,95B (sin crecimiento neto vs TTM)
  - Margen operativo 28%
  - Múltiplo 4x ventas
  - Pérdida parcial de órdenes de China por controles
- **contraste_con_calculadoras**: El EV terminal ronda $3,8B contra $12,15B de hoy: ~-65% más dividendos acumulados. No hay riesgo de solvencia (caja neta positiva). La pérdida viene de la compresión de múltiplo, no de dilución.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 4T26/FY26 y guía 1T27 (órdenes, mix de HB, China)
  - **fecha_esperada**: 2027-02-20
  - **tipo**: earnings
- [1]:
  - **descripcion**: Decisión de proceso de HBM4E/HBM5 (HB vs TCB/fluxless) en SK hynix/Samsung/Micron
  - **fecha_esperada**: 2027-06-30
  - **tipo**: producto
- [2]:
  - **descripcion**: Cierre/avance de la participación de Applied Materials a ~20% o propuesta de M&A
  - **fecha_esperada**: 2027-12-31
  - **tipo**: otro
- [3]:
  - **descripcion**: Nuevas restricciones de exportación EE.UU./Países Bajos a equipos de back-end avanzado hacia China
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: En esta actualización no se pudo hacer búsqueda web: no se verificó si hubo filings, órdenes, guía ni noticias entre el 3T26 y el 2026-12-02. El movimiento de precio a 6 meses no se pudo contrastar y la evidencia cualitativa tiene ~40 días o más.
    - **source_url**: https://finance.yahoo.com/quote/BESI.AS
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: concentracion_geografica
  - **severidad**: media
  - **cita**:
    - **claim**: ~40% de las órdenes del 3T26 desde China, expuestas a controles de exportación
    - **source_url**: https://www.besi.com/investor-relations/press-releases/
    - **source_date**: 2026-10-23
    - **verification**: company_statement
- [2]:
  - **tipo**: valuacion_pico_ciclo
  - **severidad**: media
  - **cita**:
    - **claim**: EV/revenue 12,7x con márgenes operativos en máximos de ciclo
    - **source_url**: https://finance.yahoo.com/quote/BESI.AS/key-statistics
    - **source_date**: 2026-12-02
    - **verification**: search_summary

### falsador
- **afirmacion**: Si el revenue de FY2027 reportado es menor a $1.050M (crecimiento <~10% vs TTM) mientras el mercado de equipos de ensamblaje crece, Besi no está capturando la ola de empaquetado avanzado vía HB.
- **fecha_limite**: 2028-03-31
- **que_lo_mataria**: Revenue FY2027 < $1.050M, o crecimiento de Besi inferior al del mercado de equipos de ensamblaje/packaging de TechInsights/SEMI para 2027.
- **id**: F-BESI-REV-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento de revenue FY2027 de Besi vs crecimiento del mercado de equipos de ensamblaje y packaging
  - **umbral**: Besi crece menos que el mercado en 2027
  - **comparador**: Mercado de equipos de assembly & packaging (TechInsights/SEMI) y pares ASMPT, K&S, Hanmi
  - **fuente_medicion**: Reporte anual FY2027 de Besi (AFM/Euronext) vs informe de mercado SEMI/TechInsights publicado en el 1T28
  - **accion_si_dispara**: Despertar al PM: recorte 50% y revisión de la tesis de captura del cuello
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1050000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que al menos un fabricante de HBM (SK hynix/Samsung/Micron) confirme órdenes de volumen de HB para HBM4E/HBM5, visible en las órdenes de Besi de 2027
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Extiende el ciclo de HB más allá de la lógica premium: los ingresos 2028-30 pasan a ~$2B+ con margen de 45%+
- **independent_evidence**: Applied Materials invirtió y co-desarrolla con Besi (aumenta su participación); 23 clientes de HB. Pendiente de re-verificar en esta corrida.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Completa: caja neta positiva (~$256M) y generación de FCF; no requiere capital externo
- **stress_funding_gap**: Ninguno: incluso con ingresos -40% sigue rentable y con caja neta
- **subsequent_capital_need**: Ninguna material; CAPEX bajo (modelo asset-light)
- **dilution_exposure**: Baja; posibles convertibles históricos residuales, no inventariados en esta corrida
- **price_implied_requirements**: ~19-22% de CAGR por 4 años con margen pico sostenido (tasa base: ~12% de las empresas sostiene ≥20% por 5 años)
- **dependencia_politica_publica**: Baja en subsidios. Exposición negativa a controles de exportación (China ~40% de las órdenes)
- **critical_unverified_assumption**: Que el HBM adopte HB en volumen desde HBM4E/HBM5 en vez de seguir con TCB/fluxless
- **test_de_atraso**: Si todo sale bien pero dos años tarde (HB en HBM recién en 2029-30), el ciclo 2027-28 baja ingresos y márgenes y el múltiplo se comprime antes de que llegue el volumen. Con 12,7x ventas, el retorno a 4 años sería ~0 o negativo aunque la tesis termine siendo correcta. No hay riesgo de quiebra, sí de costo de oportunidad y drawdown de 40-50%.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2700000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 49.0
  - **anios**: 4
  - **prob**: 0.18
  - **ancla_tasa_base**: gr_sales_20_5y
  - **fcf_cumulative**: 2600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1900000000.0
  - **buyback_shares**: 2000000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: 42.0
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1400000000.0
  - **buyback_shares**: 1500000.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 950000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 4.0
  - **margen_terminal_pct**: 28.0
  - **anios**: 4
  - **prob**: 0.32
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 550000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: valor_por_accion_mitad_ciclo_EUR
- **metrica_obligatoria_bajo**: 85.0
- **metrica_obligatoria_alto**: 130.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 85.0
  - **valor_mitad_ciclo_alto**: 130.0
- **precio_referencia**: 144.8
- **financing_gap**: None
- **permanent_loss_mechanism**: Que el HB no se vuelva estándar en HBM o que lo capturen Applied, los propios clientes o proveedores chinos: Besi quedaría como un back-end cíclico con múltiplo de 2-4x ventas, y la compresión desde 12,7x sería permanente.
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
  - **motivo**: XBRL: coincide (9.588e+08 ≈ 9.588e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.887e+08 ≈ 3.887e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.416e+08 ≈ 6.416e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.205e+08 ≈ 6.205e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tasa alta de gaps no-centrales (4/5) — el dossier cita de memoria
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C5 sin procedencia
- no-central C6 sin procedencia
- no-central C7 sin procedencia
- no-central C8 sin procedencia
- calibración bull (D3): ancla 'gr_sales_20_5y' no verificada contra la fuente — informa, no gatea