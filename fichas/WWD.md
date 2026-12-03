# WWD — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-19 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Woodward (WWD) diseña y fabrica sistemas de combustible, control, actuación y propulsión-adjacentes para aeroespacial (comercial OEM + aftermarket, defensa) e Industrial (control/combustible de turbinas de gas para generación, motores de transporte/marinos, oil&gas). FY2026 (cerrado 30-sep-2026, 8-K del 18-nov-2026): ventas $4.36B (+22%), EPS $9.49 (+32%), OCF $646M, FCF $327M (-4% por capex elevado de $319M). CORRECCIÓN DEL CUELLO: el pack la ubica en 'fundiciones/forjados de precisión (álabes, discos)'. Woodward NO es fundidor/forjador (ese cuello lo capturan Howmet, PCC/Berkshire, Doncaster

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 544718000.0
- **acciones**: 58337934.0
- **caja**: 521610000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 791.8072, 'base': 490.8974, 'bear': 197.4695}, 'e_v': 463.051, 'precio': 371.13, 'retorno_esperado': 0.0453, 'perdida_bear': -0.4679, 'horizonte': 5, 'exige_el_precio': 'rendir 12% a 5a pide ≤ $262.75; hoy $371.13 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1920000000.0
  - **multiplo_salida**: 22.0
  - **anios**: 5
  - **prob**: 0.2
  - **fcf_cumulative**: 3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2500000000.0
  - **buyback_shares**: 5000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1470000000.0
  - **multiplo_salida**: 18.0
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: 2800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2000000000.0
  - **buyback_shares**: 4500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 830000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 5
  - **prob**: 0.3
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None

### Falsadores (ficha)
- [0]:
  - **id**: Si las ventas FY2027 (10-K, ejercicio ce
  - **afirmacion**: Si las ventas FY2027 (10-K, ejercicio cerrado al 30-sep-2027) son menores a $4.70B (<~8% de crecimiento, el piso del g sostenible), la tesis de compounder que justifica ~38x cae y Woodward se revela cíclica en el pico.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 4700000000.0
  - **fecha_limite**: 2027-11-30
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 262.7476
- **recorte**: 315.1447
- **salida**: 538.8907

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **ciclo_defensa**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Woodward (WWD) diseña y fabrica sistemas de combustible, control, actuación y propulsión-adjacentes para aeroespacial (comercial OEM + aftermarket, defensa) e Industrial (control/combustible de turbinas de gas para generación, motores de transporte/marinos, oil&gas). FY2026 (cerrado 30-sep-2026, 8-K del 18-nov-2026): ventas $4.36B (+22%), EPS $9.49 (+32%), OCF $646M, FCF $327M (-4% por capex elevado de $319M). CORRECCIÓN DEL CUELLO: el pack la ubica en 'fundiciones/forjados de precisión (álabes, discos)'. Woodward NO es fundidor/forjador (ese cuello lo capturan Howmet, PCC/Berkshire, Doncasters); es proveedor de sistemas de combustible/control que se especifican en el diseño del motor o turbina (sole-source por plataforma, certificación FAA/OEM). Su exposición a thermal_gen es real pero indirecta: vende sistemas de combustible y control a fabricantes de turbinas de gas (GE Vernova, Siemens Energy, etc.), que capturan la mayor parte del precio de la ola de generación para data centers. Captura de valor: la tiene por (i) posición sole-source y certificada por plataforma con un aftermarket de 20-30 años (repuestos/reparación a margen alto) y (ii) poder de precio demostrado en 2026 ('higher sales volumes and price realization'). El margen bruto subió de 27,2% a 31,5% en el Q3. No la tiene en el cuello de capacidad de turbinas en sí: ahí los cuellos son álabes/fundiciones y slots de ensamblaje de los OEM. Un competidor no puede saltear fácilmente a Woodward en una plataforma ya certificada. El riesgo es que el OEM internalice componentes en plataformas nuevas o presione precio.


### Valuacion que exige el precio
Market cap $21,6B / EV $22,2B. Con EPS ajustado FY26 de $9.78 → ~38x P/E; EV/ventas 5,1x; FCF yield 1,5% (FCF $327M, deprimido por capex de $319M). DCF inverso aproximado (costo de capital ~9%, salida a 20x en año 10): el precio exige ~14-15% de CAGR de EPS durante 10 años. Con recompras de ~2%/año, eso implica ~10-12% de ventas más 2-4 pp de expansión de margen sostenidos. Es el bull de aeroespacial (rampa LEAP/737/A320/A350, aftermarket, defensa) más gas turbines para data centers, todo junto y sin ciclo bajista. La tasa base de expansión de margen sostenida 5 años es ~20% (margin_expand_5y). El precio paga hoy un escenario cercano al bull, no al base.


### Conviccion: 0.4


### Caja neta terminal: 200000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ventas FY2026 de $4.4B, +22% interanual; EPS $9.49 (+32%), EPS ajustado $9.78 (+42%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326007561/exh_991.htm
  - **cited_text**: Net sales | $1.2B, +17% | | $4.4B, +22% | Earnings per share (EPS) | $2.74, +23% | | $9.49, +32%
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 4356925000.0
  - **escala**: 
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Caja operativa FY2026 de $646M (+37%); FCF de $327M (-4%), con el FCF del Q4 en $131M (-28%) por mayor capex.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326007561/exh_991.htm
  - **cited_text**: Net cash provided by operating activities | $294M, +26% | | $646M, +37% | Free cash flow1 | $131M, -28% | | $327M, -4%
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 645591000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Margen bruto del Q3 FY26 de 31,5% contra 27,2% un año antes, por volumen y realización de precio.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000119312526325790/wwd-20260630.htm
  - **cited_text**: Gross margin ... was 31.5% for the third quarter of fiscal year 2026, compared to 27.2% for the third quarter of fiscal year 2025
  - **source_date**: 2026-07-30
  - **known_at**: 2026-07-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: El crecimiento de ventas en ambos segmentos (Aerospace e Industrial) vino de mayores volúmenes y realización de precio.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000119312526325790/wwd-20260630.htm
  - **cited_text**: increases in Industrial segment net sales ... were primarily attributable to higher sales volumes and price realization
  - **source_date**: 2026-07-30
  - **known_at**: 2026-07-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: En Aerospace, el margen se expandió por mayor mix de servicios comerciales (aftermarket) y demanda robusta de defensa OEM.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/108312/000117184326000562/exh_991.htm
  - **cited_text**: In Aerospace, margin expansion was driven by higher mix of commercial services activity and robust defense OEM demand.
  - **source_date**: 2026-02-02
  - **known_at**: 2026-02-04
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Obligaciones de desempeño remanentes (RPO) de $4.52B al cierre FY26, ≈1,04x las ventas anuales.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000108312.json
  - **cited_text**: RemainingPerformanceObligation 4516609000 (FY2026)
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 4516609000.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: Acciones en circulación: 58,34M, desde 59,87M un año antes (-2,56%), lo que indica recompras netas.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000108312.json
  - **cited_text**: dei:EntityCommonStockSharesOutstanding 58337934
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 58337934.0
  - **escala**: 
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Durante FY2026 la empresa subió su guía de ventas y/o ganancias en cada trimestre (Q1, Q2, Q3).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326005009/exh_991.htm
  - **cited_text**: Raising Earnings Guidance Based on Strong Third Quarter and Confidence in the Fourth Quarter
  - **source_date**: 2026-07-29
  - **known_at**: 2026-07-30
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Al precio de $370,87 y EPS ajustado de $9.78, WWD cotiza a ~38x P/E, ~5,1x EV/ventas y con FCF yield de ~1,5%.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326007561/exh_991.htm
  - **cited_text**: Adjusted EPS1 | $2.83, +35% | | $9.78, +42%
  - **source_date**: 2026-11-18
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Woodward no fabrica fundiciones ni forjados de álabes/discos. Fabrica sistemas de combustible, control y actuación, así que el mapeo al cuello 'fundiciones de precisión' es incorrecto.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000119312526325790/wwd-20260630.htm
  - **cited_text**: Aerospace segment net sales ... Industrial segment net sales
  - **source_date**: 2026-07-30
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C6
- C7

### bull
- **tesis**: Woodward es un compounder sole-source en un superciclo doble: (1) aeroespacial comercial con rampas de producción de narrowbody/widebody durante años y una base instalada que envejece y empuja aftermarket a margen alto, más defensa en alza; (2) turbinas de gas para generación (data centers/IA), con OEMs agotados hasta fines de la década. El poder de precio (margen bruto de 27% a 31,5%) y la reducción de acciones componen EPS al 15%+ durante 5 años. FY31: ventas ~$8B, margen EBITDA ~24%, ~22x.
- **supuestos**:
  - Ventas a ~13% CAGR FY26-FY31 (de $4.36B a ~$8.0B)
  - Margen EBITDA de ~20% hoy a ~24% (mix aftermarket + precio)
  - Sin ciclo bajista de aerolíneas ni normalización de pedidos de turbinas antes de FY31
  - Múltiplo de salida ~22x EBITDA, sostenido por crecimiento de dos dígitos aún visible en FY31
  - Recompras de ~1%/año
- **contraste_con_calculadoras**: El bull exige más de lo que el precio ya descuenta (14-15% de EPS). Anclado a margin_expand_5y (~20%) porque el diferencial de valor depende de la expansión de margen sostenida. Mi P(bull)=0,20 coincide con la tasa base, no la excede. Con EV ~$42B en FY31 el MOIC ronda ~2,1x en 5 años (~16% anual): atractivo pero no asimétrico, dado que es el escenario que el precio casi paga.
- **evidencia**: []

### bear
- **tesis**: Woodward es un proveedor industrial/aeroespacial de calidad pero CÍCLICO, valuado como compounder de software en el pico del ciclo. FY26 combina tres picos: reposición de inventarios de los OEM aeroespaciales, aftermarket con flota vieja por atraso de entregas y un boom de pedidos de turbinas de gas. Cuando Boeing/Airbus normalicen entregas, el aftermarket se modera (más aviones nuevos que no necesitan reparación) y el ciclo de turbinas se aplana. El crecimiento vuelve a mid-single digit y el múltiplo regresa a su media histórica (~13-15x EBITDA). El FCF yield de 1,5% no da piso. El valor de las turbinas de gas lo capturan GE Vernova/Siemens, no un proveedor de sistemas de combustible.
- **supuestos**:
  - Ventas FY31 de ~$4.6B (≈1% CAGR): pico del ciclo en FY26-27 y luego normalización
  - Margen EBITDA revierte a ~18% (fin de la realización de precio extraordinaria, inflación de costos)
  - Múltiplo de 13x EBITDA, media histórica de proveedores aeroespaciales/industriales maduros
  - Capex alto sostenido que comprime la conversión a FCF
  - Recompras modestas
- **contraste_con_calculadoras**: El bear no es 'el bull más lento': es la reversión cíclica del múltiplo y del margen. EV ~$10,8B en FY31 → ~$195-200/acción, -45% contra $370. El mecanismo es compresión de múltiplo, no insolvencia: el balance es sólido (deuda LP $1,07B contra OCF de $646M). P(bear)=0,30.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q1 FY2027: chequeo de crecimiento de ventas, margen por segmento y reafirmación o suba de la guía FY27
  - **fecha_esperada**: 2027-02-01
  - **tipo**: earnings
- [1]:
  - **descripcion**: Tasas de producción de Boeing 737/787 y Airbus A320/A350 (aprobaciones FAA para subir rate del 737)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio
- [2]:
  - **descripcion**: Pedidos y backlog de turbinas de gas de GE Vernova/Siemens Energy (proxy de demanda del segmento Industrial)
  - **fecha_esperada**: 2027-01-31
  - **tipo**: contrato
- [3]:
  - **descripcion**: 10-K FY2027: crecimiento de ventas y conversión de FCF tras el pico de capex
  - **fecha_esperada**: 2027-11-20
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar en esta corrida la guía FY2027 publicada con los resultados del 18-nov-2026 ni la trayectoria del precio de los últimos 6 meses. Un movimiento >30% no está explicado y la valuación se apoya en FY26 reportado.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326007561/exh_991.htm
    - **source_date**: 2026-11-18
    - **verification**: hypothesis
- [1]:
  - **tipo**: valuacion_pico_ciclo
  - **severidad**: alta
  - **cita**:
    - **claim**: ~38x EPS ajustado y FCF yield de 1,5% sobre márgenes que se expandieron 4 pp en un año: el precio capitaliza márgenes de pico como permanentes.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000119312526325790/wwd-20260630.htm
    - **source_date**: 2026-07-30
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: conversion_fcf
  - **severidad**: media
  - **cita**:
    - **claim**: El FCF FY26 cayó 4% con OCF +37%: el capex de $319M absorbe la mejora. El FCF del Q4 cayó 28%.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000117184326007561/exh_991.htm
    - **source_date**: 2026-11-18
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: mapeo_cuello_erroneo
  - **severidad**: baja
  - **cita**:
    - **claim**: El pack clasifica a WWD en fundiciones/forjados de precisión. No es su negocio: la exposición a thermal_gen es vía sistemas de combustible/control de turbinas.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000108312/000119312526325790/wwd-20260630.htm
    - **source_date**: 2026-07-30
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si las ventas FY2027 (10-K, ejercicio cerrado al 30-sep-2027) son menores a $4.70B (<~8% de crecimiento, el piso del g sostenible), la tesis de compounder que justifica ~38x cae y Woodward se revela cíclica en el pico.
- **fecha_limite**: 2027-11-30
- **que_lo_mataria**: Ventas FY27 < $4.70B, o crecimiento de WWD 5 pp o más por debajo de la mediana de pares aeroespaciales/industriales (Howmet, TransDigm, Moog, Curtiss-Wright) en el mismo período.
- **id**: F-WWD-REV-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: crecimiento de ventas interanual FY27 de WWD vs mediana de pares (HWM, TDG, MOG.A, CW)
  - **umbral**: WWD < mediana de pares - 5 pp, o ventas absolutas < $4.70B
  - **comparador**: Mediana del crecimiento de ventas reportado por Howmet, TransDigm, Moog y Curtiss-Wright en su último año fiscal comparable
  - **fuente_medicion**: 10-K/10-Q de cada empresa en sec.gov (tag XBRL Revenues)
  - **accion_si_dispara**: Despertar al PM: recorte del 50% y re-underwriting como cíclica (banda de mitad de ciclo)
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 4700000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: 10-K FY2027: confirmar crecimiento ≥10% con margen bruto ≥30% y recuperación de la conversión de FCF a medida que baja el pico de capex
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Valida el g sostenible en la parte alta (~12-13%) y que el margen de 2026 es estructural (precio + aftermarket), no de pico. Aun así, el precio ya exige ~15%, así que el éxito justifica el precio más que generar upside.
- **independent_evidence**: Tasas de producción de OEMs (Boeing/Airbus) y backlog de turbinas de gas de los OEMs (GE Vernova, Siemens Energy) reportadas por terceros. Woodward reportó ventas +22%, márgenes en alza y RPO de $4.52B en filings SEC.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciada: OCF FY26 de $646M y caja de $522M. No necesita capital externo para el hito.
- **stress_funding_gap**: Ninguno relevante. Aun con un downcycle (-20% de ventas), el OCF sigue positivo y la deuda LP ($1,07B) es manejable.
- **subsequent_capital_need**: Ninguna externa. El capex elevado (~$300M/año) se financia con OCF.
- **dilution_exposure**: Negativa: las acciones bajaron 2,56% interanual por recompras. Sin convertibles ni warrants materiales identificados.
- **price_implied_requirements**: ~14-15% de CAGR de EPS durante 10 años (≈10-12% de ventas + margen + recompras). La tasa base de expansión de margen sostenida 5 años es ~20% y la de ≥20% CAGR de ventas por 3 años, ~22%: el precio exige un resultado de cuantil alto.
- **dependencia_politica_publica**: Baja y directa. Indirecta vía presupuesto de defensa de EE.UU. y política de generación/data centers. No depende de subsidios ni préstamos de agencia.
- **critical_unverified_assumption**: Que la expansión de margen de FY26 (bruto ~31,5%) y el ritmo del aftermarket sean estructurales y no un pico cíclico por atraso de entregas de aviones nuevos y boom de pedidos de turbinas.
- **test_de_atraso**: Si todo sale bien pero dos años tarde (rampas OEM demoradas), el EPS crece ~8-10% en vez de 15%. A 38x de entrada, el retorno de 5 años cae a un dígito bajo o negativo por compresión de múltiplo. El negocio no se rompe (autofinanciado), pero la inversión rinde poco: el atraso cuesta múltiplo, no solvencia.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1920000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 22.0
  - **margen_terminal_pct**: 24.0
  - **anios**: 5
  - **prob**: 0.2
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2500000000.0
  - **buyback_shares**: 5000000.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1470000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 18.0
  - **margen_terminal_pct**: 22.0
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 2800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2000000000.0
  - **buyback_shares**: 4500000.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 830000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 18.0
  - **anios**: 5
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: None

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: ciclo_defensa
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: g sostenible de EPS/ventas (crecimiento compuesto que el negocio puede sostener 5-10 años)
- **metrica_obligatoria_bajo**: 0.08
- **metrica_obligatoria_alto**: 0.13
- **banda_inputs**:
  - **g_exigido**: 0.15
  - **g_sost_bajo**: 0.08
  - **g_sost_alto**: 0.13
- **precio_referencia**: 370.865
- **financing_gap**: None
- **permanent_loss_mechanism**: Comprar a ~38x en el pico de margen y de ciclo aeroespacial/turbinas: si el crecimiento revierte a mid-single digit, la compresión del múltiplo hacia 13-15x EBITDA es una pérdida que el crecimiento de ganancias no recupera en un horizonte razonable.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.357e+09 ≈ 4.357e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.456e+08 ≈ 6.456e+08)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.517e+09 ≈ 4.517e+09)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.834e+07 ≈ 5.834e+07)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea