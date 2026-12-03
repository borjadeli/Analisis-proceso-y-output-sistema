# AAOI — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Transceptores ópticos 400G/800G/1.6T · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-24 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Applied Optoelectronics (AOI) fabrica transceptores ópticos para datacenters (400G/800G, con 1.6T en desarrollo) y productos de red HFC/CATV. Integra verticalmente sus propios láseres, lo que es poco común entre competidores de su tamaño. Hoy no funciona como cuello de botella. En el mercado de módulos compiten jugadores más grandes y rentables (Innolight, Eoptolink, COHR), y el poder de negociación lo tienen los hyperscalers, que reparten los pedidos entre varios proveedores y presionan los precios. Así que el valor del cuello no lo captura AOI: lo capturan el cliente y el líder en escala. Lo

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: 28397000.0
- **acciones**: 90770732.0
- **caja**: 8189000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 60.4595, 'base': 25.0472, 'bear': 2.9337}, 'e_v': 20.8935, 'precio': 45.26, 'retorno_esperado': -0.2271, 'perdida_bear': -0.9352, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $13.74; hoy $45.26 (retorno esperado -23%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **multiplo_salida**: 2.5
  - **anios**: 3
  - **prob**: 0.12
  - **fcf_cumulative**: 200000000.0
  - **new_equity_proceeds**: 250000000.0
  - **new_equity_shares**: 6000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1700000000.0
  - **multiplo_salida**: 1.6
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 9000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 700000000.0
  - **multiplo_salida**: 0.9
  - **anios**: 3
  - **prob**: 0.38
  - **fcf_cumulative**: -400000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 20000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1

### Falsadores (ficha)
- [0]:
  - **id**: Si los ingresos de FY2026 que reporte el
  - **afirmacion**: Si los ingresos de FY2026 que reporte el 10-K son menores a $800M, la aceleración del Q3 no se sostiene y la tesis de escala cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 800000000.0
  - **fecha_limite**: 2027-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 13.7378
- **recorte**: 16.586
- **salida**: 47.9947

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-24


### Negocio y posicion en el cuello
Applied Optoelectronics (AOI) fabrica transceptores ópticos para datacenters (400G/800G, con 1.6T en desarrollo) y productos de red HFC/CATV. Integra verticalmente sus propios láseres, lo que es poco común entre competidores de su tamaño. Hoy no funciona como cuello de botella. En el mercado de módulos compiten jugadores más grandes y rentables (Innolight, Eoptolink, COHR), y el poder de negociación lo tienen los hyperscalers, que reparten los pedidos entre varios proveedores y presionan los precios. Así que el valor del cuello no lo captura AOI: lo capturan el cliente y el líder en escala. Lo que AOI tiene a favor es fabricar en EE.UU. y Taiwán (no en China) y producir sus propios láseres, una ventaja política y de costo que es real pero que se puede replicar. Los números confirman que el crecimiento es de volumen y no de captura de valor. Las ventas del Q3-26 fueron $269,9M (+128% YoY), pero el margen bruto quedó en 28,2% y el operativo fue apenas −$1,4M en el trimestre. El crecimiento se financió con dilución: las acciones subieron 33% en 12 meses y el patrimonio llegó a $2,24B. Ojo con el dato del pack: el runway de 0,3 meses es un artefacto, porque usa una liquidez de 2015. La caja real según XBRL es $605M al 30/09/2026.


### Valuacion que exige el precio
Con un market cap de $3,49B y un EV de ~$2,92B (neto de $605M de caja y $37M de deuda), la empresa vale ~2,7x el run-rate anualizado del Q3 ($1,08B). Al 28% de margen bruto y con resultado operativo en cero, el precio exige que en 2029 tenga ~$2B de ventas con margen operativo de 12–15%, para justificar 1,5–2x ventas. Eso implica un CAGR de ~23% sobre el run-rate durante 3 años y además expandir margen, todo en un mercado que se commoditiza. Por eso el pack muestra EV/ventas de 7,7x (sobre el FY25 histórico) y EV/beneficio bruto de 25,7x.


### Conviccion: 0.35


### Caja neta terminal: 500000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Ingresos GAAP del Q3 2026: $269,9M, contra $118,6M en Q3 2025 y $191,9M en Q2 2026.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001158114/000168316826008351/aaoi_ex9901.htm
  - **cited_text**: GAAP revenue was $269.9 million, compared with $118.6 million in the third quarter of 2025 and $191.9 million in the second quarter of 2026.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 269875000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Margen bruto GAAP del Q3 2026: 28,2%. El non-GAAP fue 28,7%, contra 31,0% en Q3 2025 y 29,8% en Q2 2026: el margen ajustado se comprime a pesar de la escala.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001158114/000168316826008351/aaoi_ex9901.htm
  - **cited_text**: GAAP gross margin was 28.2%, compared with 28.0% in the third quarter of 2025 and 27.7% in the second quarter of 2026. Non-GAAP gross margin was 28.7%, compared with 31.0%
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 76155000.0
  - **escala**: 
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Resultado operativo del Q3 2026: −$1,44M, prácticamente en equilibrio.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: OperatingIncomeLoss Q3 2026 = -1,442,000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -1442000.0
  - **escala**: 
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Caja de $605,4M al 30/09/2026.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: Cash = 605,413,000 (10-Q 2026-11-05)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 605413000.0
  - **escala**: 
  - **periodo**: instant
- [4]:
  - **claim_id**: c5
  - **contenido**: Acciones en circulación: 90,77M, contra 68,28M un año antes (+33%).
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: dei:EntityCommonStockSharesOutstanding 90,770,732 (2026-11-05) vs 68,278,417 (2025-11-06)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 90770732.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: En FY2025: ingresos de $455,7M, resultado operativo de −$54,6M, flujo de caja operativo de −$174,4M y capex de $179,1M, lo que da un FCF de aproximadamente −$354M.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: Revenues FY2025 = 455,715,000; OperatingIncomeLoss = -54,602,000; NetCashProvidedByOperatingActivities = -174,428,000
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: -174428000.0
  - **escala**: 
  - **periodo**: FY
- [6]:
  - **claim_id**: c7
  - **contenido**: La gerencia dice haber vuelto a la rentabilidad GAAP en el Q3 2026 y que los ingresos se aceleran.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001158114/000168316826008351/aaoi_ex9901.htm
  - **cited_text**: consecutive quarter and to have returned to GAAP profitability in Q3
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Inventarios de $378M al 30/09/2026, equivalentes a cerca de 1,9 trimestres de costo de ventas: riesgo de capital de trabajo.
  - **tipo**: inferencia
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: InventoryNet = 377,991,000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Warrant de Amazon por hasta ~7,9M acciones a ~$23,70, que se ejerce a medida que Amazon compra (marzo 2025). Dato de memoria, no verificado en esta sesión.
  - **tipo**: estimacion
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
  - **cited_text**: antidilutive shares 12,874,000 (consistente con warrant + convertibles + RSU)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c4
- c5
- c6

### bull
- **tesis**: AOI se consolida como el proveedor de 800G/1.6T fabricado fuera de China para 2–3 hyperscalers. Sus láseres propios y la capacidad en EE.UU. le dan ventaja de costo y de cumplimiento. Así llega a ~$2,5B de ventas en 2029 con margen operativo de ~15%, y el capex de la expansión ya está financiado con la caja de $605M.
- **supuestos**:
  - Llega a ventas de ~$2,5B en 2029 (CAGR ~32% sobre el run-rate de $1,08B).
  - El margen bruto sube de 28% a más de 33% con la absorción de costos fijos y los láseres propios.
  - La dilución adicional se limita a ~6M acciones.
  - Ningún hyperscaler sale como cliente.
- **contraste_con_calculadoras**: El bull exige un CAGR >30% por 3 años más expansión de margen. La tasa base para sostener ≥30% durante 5 años es ~6%, y por eso le asigno P(bull) de 0,12. A 2,5x ventas el EV sería ~$6,25B, contra ~$2,9B hoy.
- **evidencia**: []

### bear
- **tesis**: Los transceptores son un commodity con 2–3 compradores dominantes. AOI no captura el valor: crece en volumen, pero el margen bruto non-GAAP cae (31% → 28,7%), quemó ~$354M de FCF en FY25 y se financió con una dilución del 33% anual. Cuando el ciclo de capex de IA se normalice, o los hyperscalers pasen a CPO/LPO o a proveedores chinos de menor costo, el volumen cae y queda con capacidad ociosa e inventario de $378M.
- **supuestos**:
  - Las ventas de 2029 caen a ~$700M por pérdida de participación o ciclo.
  - Margen operativo de ~0% y múltiplo de ~0,9x ventas.
  - Sigue quemando caja (~−$400M acumulado) y emite ~$300M de equity a precios bajos.
  - Hay castigos de inventario.
- **contraste_con_calculadoras**: Con ese escenario el EV sería ~$0,63B más la caja neta, muy por debajo del market cap actual de $3,49B. El precio de hoy le asigna una probabilidad baja a la reversión del ciclo.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q4 2026 y 10-K: ingresos de FY2026, margen y guía para 2027
  - **fecha_esperada**: 2027-02-26
  - **tipo**: earnings
- [1]:
  - **descripcion**: Ramp de 1.6T y calificación con un segundo hyperscaler
  - **fecha_esperada**: 2027-H1
  - **tipo**: producto
- [2]:
  - **descripcion**: Ventas adicionales por ATM o emisiones de equity
  - **fecha_esperada**: 2027
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: Puesta en marcha de capacidad en Texas y Taiwán
  - **fecha_esperada**: 2027
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: Las acciones pasaron de 68,3M a 90,8M en 12 meses (+33%).
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: margen_comprimiendo
  - **severidad**: media
  - **cita**:
    - **claim**: El margen bruto non-GAAP bajó a 28,7% desde 31,0% YoY, a pesar de vender 2,3x más.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001158114/000168316826008351/aaoi_ex9901.htm
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar en esta sesión el movimiento de precio de los últimos 6 meses, la guía del Q4, ni los términos vigentes de los convertibles, el warrant de Amazon y el ATM: llegué al límite de búsquedas.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001158114/000168316826008351/aaoi_ex9901.htm
    - **source_date**: 2026-11-05
    - **verification**: hypothesis
- [3]:
  - **tipo**: concentracion_clientes
  - **severidad**: media
  - **cita**:
    - **claim**: Los ingresos de datacenter dependen de pocos hyperscalers. Es conocimiento previo, no verificado en esta sesión.
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001158114.json
    - **source_date**: 2026-11-05
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si los ingresos de FY2026 que reporte el 10-K son menores a $800M, la aceleración del Q3 no se sostiene y la tesis de escala cae.
- **fecha_limite**: 2027-03-15
- **que_lo_mataria**: Que las ventas de FY2026 sean < $800M (implicaría un Q4 claramente por debajo del Q3), o que el Q4 caiga respecto al Q3.
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento YoY de ingresos de datacom de AOI contra el segmento datacom de COHR
  - **umbral**: Crecer menos que COHR datacom durante 2 trimestres seguidos
  - **comparador**: Segmento Datacenter/Datacom de Coherent (COHR)
  - **fuente_medicion**: 10-Q y 10-K de AAOI y COHR en sec.gov
  - **accion_si_dispara**: Recortar 50% y revisar la tesis de captura de participación
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 800000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que FY2026 cierre por encima de ~$900M con margen operativo positivo y que el FCF trimestral pase a positivo en 2027.
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Mostraría que la escala genera caja sin necesidad de seguir diluyendo, lo que haría defendible ~2x ventas.
- **independent_evidence**: Los ingresos se multiplicaron por 2,3 YoY según el 8-K (dato verificado en el filing). La demanda de 800G/1.6T de los hyperscalers sigue siendo fuerte en todo el sector (COHR).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Hay $605M de caja comprometida en balance. Con resultado operativo cercano a cero, alcanza para el capex de 2027 si el FCF operativo deja de ser negativo.
- **stress_funding_gap**: Si se repite la quema de FY25 (~−$350M/año), la caja dura ~20 meses y habría que volver al ATM.
- **subsequent_capital_need**: La capacidad de 1.6T y la expansión en EE.UU. requieren capex alto y continuo; es probable que haga falta más equity.
- **dilution_exposure**: Alta: +33% en 12 meses, más el warrant de Amazon (~7,9M acciones) y convertibles. Hay 12,9M de acciones antidilutivas.
- **price_implied_requirements**: Exige ~23% de CAGR por 3 años más expansión de margen a 12–15%. La tasa base es ~22% para ≥20% de CAGR en 3 años y ~20% para expansión de margen sostenida.
- **dependencia_politica_publica**: Indirecta: la ventaja de fabricar fuera de China depende de aranceles y restricciones de EE.UU. No hay subsidios críticos identificados.
- **critical_unverified_assumption**: Que los hyperscalers sigan dándole volumen a AOI sin aplastarle el margen, y que no pasen a Innolight/Eoptolink o a CPO.
- **test_de_atraso**: Si el ramp de 1.6T y el FCF positivo llegan 2 años tarde, AOI tendría que seguir financiando capex con ATM a 30%+ de dilución anual. El valor por acción se erosionaría aunque el negocio termine funcionando.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.5
  - **margen_terminal_pct**: 15.0
  - **anios**: 3
  - **prob**: 0.12
  - **ancla_tasa_base**: gr_sales_30_5y
  - **fcf_cumulative**: 200000000.0
  - **new_equity_proceeds**: 250000000.0
  - **new_equity_shares**: 6000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1700000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.6
  - **margen_terminal_pct**: 10.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 9000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 700000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 0.9
  - **margen_terminal_pct**: 0.0
  - **anios**: 3
  - **prob**: 0.38
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -400000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 20000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.1

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.699e+08 ≈ 2.699e+08)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.616e+07 ≈ 7.616e+07)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-1.442e+06 ≈ -1.442e+06)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.054e+08 ≈ 6.054e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.077e+07 ≈ 9.077e+07)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-1.744e+08 ≈ -1.744e+08)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas

- no-central c8 sin procedencia
- no-central c9 sin procedencia
- calibración bull (D3): ancla 'gr_sales_30_5y' no verificada contra la fuente — informa, no gatea