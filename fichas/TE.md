# TE — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** especulativa · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-12 · **Visto hasta:** None


## Tesis (resumen de la ficha)

T1 Energy (ex-FREYR) fabrica módulos solares en G1_Dallas (~1 GW/trimestre producido en Q3-26) con celdas importadas y construye G2_Austin, una fábrica de celdas (Phase 1, capex estimado $510M, $250M ya invertidos) para ser el 'primer fabricante solar integrado de silicio de EE.UU.'. El cuello que dice resolver es contenido doméstico/FEOC de celdas para cumplir con el 45X, los aranceles y las reglas de contenido doméstico. Captura de valor: hoy NO la captura. El margen bruto es de 8,5% y el valor económico viene casi entero de créditos 45X ($155M generados, aún sin monetizar) y de la protecció

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.5
- **deuda_neta**: 592264000.0
- **acciones**: 300601542.0
- **caja**: 59523000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 4.583, 'base': 0.3706, 'bear': 0.0}, 'e_v': 0.7093, 'precio': 1.539, 'retorno_esperado': -0.1761, 'perdida_bear': -1.0, 'horizonte': 4, 'exige_el_precio': 'rendir 20% a 4a pide ≤ $0.34; hoy $1.54 (retorno esperado -18%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 350000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 4
  - **prob**: 0.12
  - **fcf_cumulative**: 100000000.0
  - **new_equity_proceeds**: 100000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 300000000.0
  - **debt_repaid**: 100000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.04
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 4
  - **prob**: 0.43
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 150000000.0
  - **new_equity_shares**: 110000000.0
  - **new_debt**: 300000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 40000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 4
  - **prob**: 0.45
  - **fcf_cumulative**: -250000000.0
  - **new_equity_proceeds**: 150000000.0
  - **new_equity_shares**: 200000000.0
  - **new_debt**: 100000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05

### Falsadores (ficha)
- [0]:
  - **id**: Si la liquidez sin restricciones reporta
  - **afirmacion**: Si la liquidez sin restricciones reportada en el 10-Q de Q1 2027 es menor a $40M (sin financiamiento de G2 cerrado), el puente se agotó y la empresa entra en espiral de dilución o en reestructuración.
  - **metrica**: liquidez
  - **operador**: <
  - **umbral**: 40000000.0
  - **fecha_limite**: 2027-05-31
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 0.3421
- **recorte**: 0.5214
- **salida**: 3.3686

### Factores de carga
- **politica_industrial_us**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
T1 Energy (ex-FREYR) fabrica módulos solares en G1_Dallas (~1 GW/trimestre producido en Q3-26) con celdas importadas y construye G2_Austin, una fábrica de celdas (Phase 1, capex estimado $510M, $250M ya invertidos) para ser el 'primer fabricante solar integrado de silicio de EE.UU.'. El cuello que dice resolver es contenido doméstico/FEOC de celdas para cumplir con el 45X, los aranceles y las reglas de contenido doméstico. Captura de valor: hoy NO la captura. El margen bruto es de 8,5% y el valor económico viene casi entero de créditos 45X ($155M generados, aún sin monetizar) y de la protección arancelaria, o sea de la política pública y no de una ventaja tecnológica. Las celdas TOPCon son commodity, y competidores mejor capitalizados (First Solar con CdTe, Qcells, ES Foundry, Suniva y otros fabricantes de celdas en EE.UU.) atacan el mismo cuello por otro camino. Si se suma capacidad doméstica de celdas, el cuello se libera y el premio se lo quedan los desarrolladores (Clearway, Avantus), no T1.


### Valuacion que exige el precio
Market cap de $486M y EV de ~$1,08B (deuda LP de $652M, que incluye $170M de convertibles). El EV/revenue de 1,43x parece barato, pero el EV/margen bruto es de 19x y el Adj. EBITDA es negativo. Para justificar el EV a 6x EBITDA hace falta un EBITDA sostenido de ~$180M, es decir un margen de ~15% sobre ~$1,2B de ventas, contra -8% actual. Eso exige G2 operando, 45X monetizado y precios de módulo domésticos estables. Además, el precio hoy no descuenta la dilución pendiente: ATM de $100M a ~$1,5 son ~65M acciones (+21%), y hay que financiar el gap de ~$260M de G2.


### Conviccion: 0.2


### Caja neta terminal: -500000000.0 · Dilucion esperada %: 0.5


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ventas netas de Q3 2026 de ~$196,6M; T1 armó deliberadamente 326 MW de inventario de módulos para entregas de 2027.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: T1 Energy reported third-quarter net sales of $197 million, down from $211 million in the year-ago period
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 196.59
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Caja sin restricciones de $59,5M al cierre de Q3 2026 (caja total incluida la restringida: $137M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: $137 million in total cash, cash equivalents and restricted cash, including $59.5 million of unrestricted cash
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 59.523
  - **escala**: M
  - **periodo**: instant
- [2]:
  - **claim_id**: C3
  - **contenido**: G2_Austin Phase 1: capex estimado de $510M, con $250M ya gastados; el capex se acompasa al cierre esperado de un financiamiento integral de G2.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: $510M capex with $250MM already spent; matching capex to anticipated closing of comprehensive G2_Austin financing solution
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: En Q3 recaudó $170M de financiamiento puente con notas convertibles privadas ($120M en julio y $50M en septiembre de 2026). El financiamiento de deuda de G2 sigue en negociación con exclusividad y NO está cerrado.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: Raised $170MM of bridge financing during Q3 through private placement convertible notes transactions
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 170.0
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: Contratos de módulos recién firmados y del Q3 por más de 2,2 GW, incluidos Avantus y Clearway. No están verificados como take-or-pay; el RPO XBRL es de apenas $21,7M.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: New module contracts signed recently and during Q3 exceed 2.2GW of T1 branded modules, including with Avantus and Clearway
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Pérdida operativa de Q3 2026 de ~$54,5M; margen bruto de 8,5%; Adjusted EBITDA de -$16,4M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: Third quarter 2026 gross margins of 8.5% and Adjusted EBITDA of ($16.4) million
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -54.478
  - **escala**: M
  - **periodo**: Q
- [6]:
  - **claim_id**: C7
  - **contenido**: T1 generó $155,3M de créditos 45X hasta Q3 2026 y todavía no los monetizó (negocia su venta).
  - **tipo**: declaracion_empresa
  - **source_url**: https://baytobaynews.com/stories/t1-energy-reports-third-quarter-2026-results,362807
  - **cited_text**: T1 has advanced several conversations to monetize the $155.3 million of Section 45X Production Tax Credits
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 155.3
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: El 12-nov-2026 T1 reveló una investigación de la SEC y la acción cayó hasta 18,8% el 13-nov. El 28-jul-2026 subió el costo de G2 a $510M y movió el objetivo de producción a Q1 2027 (la acción cayó ~24%).
  - **tipo**: hecho
  - **source_url**: https://www.blockleviton.com/cases/te
  - **cited_text**: Following T1's after-hours disclosure of the SEC investigation on November 12, its shares fell as much as 18.8% on November 13
  - **source_date**: 2026-11-20
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Programa ATM de hasta $100M de acciones nuevas presentado por 8-K en noviembre de 2026. La acción tocó $1,31, ~90% debajo del máximo de 52 semanas de $12,49.
  - **tipo**: hecho
  - **source_url**: https://www.benzinga.com/trading-ideas/movers/26/11/63356912/t1-energy-stock-plunges-whats-going-on
  - **cited_text**: The company disclosed plans Monday to sell up to $100 million of new stock.
  - **source_date**: 2026-11-18
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 100.0
  - **escala**: M
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Prelim Q2 2026: ventas de $245-255M sobre ~835 MW; Adj. EBITDA de -$14,5M a -$11,5M sin contar ~$24,4M de reembolsos de aranceles IEEPA.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001992243/000121390026081974/ea029945001ex99-1.htm
  - **cited_text**: T1 expects to generate total sales of approximately $245 million to $255 million on module sales volumes of approximately 835 MW
  - **source_date**: 2026-07-28
  - **known_at**: 2026-07-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Acciones en circulación: 300,6M (XBRL de nov-2026) contra 212,4M un año antes, una dilución de ~41,5% en 12 meses. Hay 154,8M de acciones antidilutivas potenciales.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
  - **cited_text**: shares_outstanding 300601542 (XBRL companyfacts, 2026-11-12)
  - **source_date**: 2026-11-12
  - **known_at**: 2026-11-12
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 300.601542
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- C1
- C2
- C3
- C4
- C6
- C11

### bull
- **tesis**: T1 cierra en 1S-2027 el financiamiento de deuda de G2 y pone en marcha las celdas en 2027. La integración celda+módulo le da contenido doméstico y elegibilidad 45X plena (celdas+módulos, ~$0,11/W). Monetiza los $155M+ de 45X, convierte los >2,2 GW de contratos en entregas con mejor precio y, hacia 2030, llega a un EBITDA de ~$350M sobre ~$1,6B de ventas. Con la protección FEOC/aranceles, es de los pocos proveedores integrados de EE.UU.
- **supuestos**:
  - Financiamiento de G2 cerrado sin una emisión masiva de equity (deuda de ~$300M).
  - Celdas de G2 a escala en 2028 con rendimientos razonables.
  - 45X y aranceles/FEOC se mantienen hasta 2030.
  - Precio de módulo doméstico ≥$0,25/W.
  - Investigación SEC sin restatement.
- **contraste_con_calculadoras**: El bull a 6x sobre $350M de EBITDA da un EV de $2,1B. Con caja neta terminal de ~-$300M y ~370M de acciones, son ~$4,9 por acción (~3x). Exige pasar el margen EBITDA de -8% a ~22%: es la fila margin_expand_5y combinada con un megaproyecto en tiempo. Ancla mega_ontime_onbudget (~8%); asigno P=0,12.
- **evidencia**: []

### bear
- **tesis**: T1 es una ensambladora de módulos de bajo margen que sobrevive gracias a la política pública y está apalancada (~$650M de deuda) con $59,5M de caja libre. G2 no consigue financiamiento de deuda en términos aceptables: los prestamistas ven una investigación SEC abierta, sobrecostos ya ocurridos ($510M) y un margen bruto de 8,5%. La empresa financia el puente con ATM y convertibles a ~$1, con dilución de 50-100%. Si además se recortan el 45X o las reglas FEOC/aranceles, o cae el precio doméstico del módulo, el valor del equity tiende a cero detrás de la deuda.
- **supuestos**:
  - El financiamiento de G2 se demora más allá de mediados de 2027 o sale muy dilutivo.
  - El margen bruto sigue en un dígito y la quema operativa+capex continúa.
  - El ATM de $100M se usa entero a <$1,5.
  - La investigación SEC deriva en un hallazgo o en litigio de clase.
- **contraste_con_calculadoras**: Bear: EBITDA de $40M a 5x da un EV de $200M, contra una deuda neta terminal de ~$600M: el equity vale ≈0 (bear con valor cero). El precio actual (EV de $1,08B) supone que la deuda queda cubierta con holgura, cosa que exige al menos el escenario base.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Cierre (o no) del financiamiento integral, mayormente de deuda, de G2_Austin Phase 1
  - **fecha_esperada**: 2027-03-31
  - **tipo**: financiamiento
- [1]:
  - **descripcion**: Inicio de producción de celdas en G2_Austin (objetivo: Q1 2027)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Monetización (venta) de los $155M de créditos 45X
  - **fecha_esperada**: 2027-03-31
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: Resultado de la investigación de la SEC y posible demanda de clase
  - **fecha_esperada**: 2027-12-31
  - **tipo**: regulatorio
- [4]:
  - **descripcion**: 10-K FY2026: going concern, uso del ATM y conteo de acciones
  - **fecha_esperada**: 2027-03-31
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: investigacion_regulatoria
  - **severidad**: alta
  - **cita**:
    - **claim**: T1 reveló una investigación de la SEC el 12-nov-2026; la acción cayó hasta 18,8%
    - **source_url**: https://www.blockleviton.com/cases/te
    - **source_date**: 2026-11-20
    - **verification**: media_report
- [1]:
  - **tipo**: liquidez_financiamiento
  - **severidad**: alta
  - **cita**:
    - **claim**: Caja libre de $59,5M; financiamiento de G2 sin cerrar; puente de $170M en convertibles
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
    - **source_date**: 2026-11-12
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: ATM de hasta $100M en nov-2026; dilución de 41,5% en 12 meses
    - **source_url**: https://www.benzinga.com/trading-ideas/movers/26/11/63356912/t1-energy-stock-plunges-whats-going-on
    - **source_date**: 2026-11-18
    - **verification**: media_report
- [3]:
  - **tipo**: sobrecosto_atraso
  - **severidad**: media
  - **cita**:
    - **claim**: El 28-jul-2026 subió el costo de G2 a $510M y movió la producción a Q1 2027
    - **source_url**: https://www.blockleviton.com/cases/te
    - **source_date**: 2026-11-20
    - **verification**: media_report
- [4]:
  - **tipo**: terminos_instrumentos_no_verificados
  - **severidad**: media
  - **cita**:
    - **claim**: No verifiqué el precio de conversión ni si hay capped call de las notas por $170M (límite de búsquedas); hay 154,8M de acciones antidilutivas en XBRL
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1992243/000121390026118327/ea031199401ex99-2.htm
    - **source_date**: 2026-11-12
    - **verification**: hypothesis

### falsador
- **afirmacion**: Si la liquidez sin restricciones reportada en el 10-Q de Q1 2027 es menor a $40M (sin financiamiento de G2 cerrado), el puente se agotó y la empresa entra en espiral de dilución o en reestructuración.
- **fecha_limite**: 2027-05-31
- **que_lo_mataria**: Que no cierre el financiamiento de deuda de G2 con institucionales y la caja libre caiga por debajo de $40M; o un going concern en el 10-K FY2026.
- **id**: F-TE-LIQ-2027Q1
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: Cierre de financiamiento de deuda de G2_Austin por prestamistas institucionales (≥$200M comprometidos) y liquidez XBRL
  - **umbral**: Financiamiento comprometido ≥$200M antes del 2027-05-31; si no, liquidez ≥$40M
  - **comparador**: Capex restante de G2 Phase 1 (~$260M = $510M - $250M), sacado del filing
  - **fuente_medicion**: 8-K de cierre de financiamiento y 10-Q de Q1 2027 en sec.gov (XBRL CashAndCashEquivalents)
  - **accion_si_dispara**: Despertar al PM; propuesta: SALIDA de la posición especulativa
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: liquidez
- **operador**: <
- **umbral**: 40000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Cierre del financiamiento integral de deuda de G2_Austin y primera producción de celdas en Q1-Q2 2027
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Integración vertical: 45X de celdas, contenido doméstico, margen bruto potencial >20% y fin de la dependencia de celdas importadas.
- **independent_evidence**: Contratos con terceros (Clearway, Avantus: >2,2 GW, declarados por la empresa), equipos de Phase 1 en puerto y estructura terminada. No hay compromiso de prestamistas verificado.
- **traccion_0_4**: 2
- **milestone_funding_coverage**: NO cubierto. Faltan ~$260M de capex y la caja libre es de $59,5M. El puente de $170M ya está mayormente gastado y el ATM no es financiación comprometida.
- **stress_funding_gap**: Bajo estrés (financiamiento a mediados de 2027 o nunca, y Adj. EBITDA de -$15M por trimestre), el gap es de $300-350M y se cubriría con equity a ~$1, una dilución de >100%.
- **subsequent_capital_need**: Capital de trabajo para el ramp de G2, más Phase 2 (sin financiar).
- **dilution_exposure**: Alta: +41,5% en 12 meses, ATM de $100M, $170M en convertibles con términos no verificados y 154,8M de acciones potenciales antidilutivas.
- **price_implied_requirements**: Un EV de $1,08B requiere un EBITDA sostenido de ~$180M (margen ~15%) desde un Adj. EBITDA negativo: expansión de margen sostenida (tasa base ~20%) más un megaproyecto en tiempo (~8%).
- **dependencia_politica_publica**: Muy alta y ya bajo ley: 45X (con restricciones FEOC de la OBBBA), aranceles de Sección 201/AD-CVD/IEEPA y reglas de contenido doméstico. Un cambio regulatorio o del Tesoro puede revertirlas.
- **critical_unverified_assumption**: Que prestamistas institucionales financien G2 con deuda en términos que no aniquilen al equity común, pese a la investigación de la SEC.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (celdas a escala en 2029-2030), la caja no alcanza: hay que emitir equity a precios deprimidos, la dilución absorbe la mayor parte del upside y el 45X empieza su phase-down (desde 2030). La inversión probablemente pierde dinero aunque el proyecto funcione.
- **analyst_classification**: especulativa

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 350000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 22.0
  - **anios**: 4
  - **prob**: 0.12
  - **ancla_tasa_base**: mega_ontime_onbudget
  - **fcf_cumulative**: 100000000.0
  - **new_equity_proceeds**: 100000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 300000000.0
  - **debt_repaid**: 100000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.04
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 12.0
  - **anios**: 4
  - **prob**: 0.43
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 150000000.0
  - **new_equity_shares**: 110000000.0
  - **new_debt**: 300000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 40000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 5.0
  - **anios**: 4
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -250000000.0
  - **new_equity_proceeds**: 150000000.0
  - **new_equity_shares**: 200000000.0
  - **new_debt**: 100000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05

### factores_carga
- [0]:
  - **factor**: politica_industrial_us
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: valor_por_accion_mitad_ciclo (EBITDA normalizado × 5-6x menos deuda neta, por acción fully diluted)
- **metrica_obligatoria_bajo**: 0.4
- **metrica_obligatoria_alto**: 2.5
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 0.4
  - **valor_mitad_ciclo_alto**: 2.5
- **precio_referencia**: 1.579
- **financing_gap**: 260000000.0
- **permanent_loss_mechanism**: Sin financiamiento de G2 y con 45X/aranceles debilitados, la deuda de ~$650M queda senior frente a un negocio de módulos de margen de un dígito y el equity se diluye hacia cero o se reestructura.
- **status**: INCOMPLETE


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
  - **motivo**: XBRL: coincide (1.966e+08 ≈ 1.966e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.952e+07 ≈ 5.952e+07)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-5.448e+07 ≈ -5.448e+07)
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
  - **motivo**: procedencia trazable (company_statement)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.006e+08 ≈ 3.006e+08)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- central C4: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'mega_ontime_onbudget' no verificada contra la fuente — informa, no gatea