# COHR — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Transceptores ópticos 400G/800G/1.6T · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-26 · **Conocido hasta:** 2026-11-04 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Coherent Corp. es un fabricante de fotónica integrado verticalmente: láseres EML/VCSEL/CW de fosfuro de indio y GaAs, transceptores datacom de 800G y 1.6T, componentes para telecom e industrial, y materiales como el SiC. Hoy el motor es el datacom para clusters de IA. En el Q1 FY27 facturó $2,37B (+50% interanual, +56% pro forma) y la empresa guía un crecimiento pro forma de más de 60% para el FY27. Captura de valor: produce internamente el láser, que es el componente escaso de los módulos de 800G/1.6T. Eso le da margen y asignación de oferta que un ensamblador puro como AAOI o parte de la com

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.06
- **deuda_neta**: 2227782000.0
- **acciones**: 196958669.0
- **caja**: 1752929000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 338.9861, 'base': 197.6864, 'bear': 39.6224}, 'e_v': 185.5921, 'precio': 275.715, 'retorno_esperado': -0.1236, 'perdida_bear': -0.8563, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $122.03; hoy $275.71 (retorno esperado -12%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 20000000000.0
  - **multiplo_salida**: 3.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1000000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 15000000000.0
  - **multiplo_salida**: 2.8
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 8000000000.0
  - **multiplo_salida**: 1.5
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06

### Falsadores (ficha)
- [0]:
  - **id**: El revenue trimestral sigue en ≥$2,37B (
  - **afirmacion**: El revenue trimestral sigue en ≥$2,37B (nivel del Q1 FY27), lo que es coherente con la guía de más de 60% para el FY27
  - **metrica**: revenue_q
  - **operador**: <
  - **umbral**: 2200000000.0
  - **fecha_limite**: 2027-05-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 122.0298
- **recorte**: 147.329
- **salida**: 269.0981

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-26


### Negocio y posicion en el cuello
Coherent Corp. es un fabricante de fotónica integrado verticalmente: láseres EML/VCSEL/CW de fosfuro de indio y GaAs, transceptores datacom de 800G y 1.6T, componentes para telecom e industrial, y materiales como el SiC. Hoy el motor es el datacom para clusters de IA. En el Q1 FY27 facturó $2,37B (+50% interanual, +56% pro forma) y la empresa guía un crecimiento pro forma de más de 60% para el FY27. Captura de valor: produce internamente el láser, que es el componente escaso de los módulos de 800G/1.6T. Eso le da margen y asignación de oferta que un ensamblador puro como AAOI o parte de la competencia china no tiene. Igual el valor no está garantizado. (a) Innolight y Eoptolink compiten en módulos con escala y costo, y los hyperscalers son pocos y con mucho poder de negociación. (b) El cuello del láser se puede liberar si suma capacidad de InP (la propia COHR invierte fuerte: $775M de capex en el trimestre). (c) Co-packaged optics/LPO puede mover el valor al switch (Broadcom/NVIDIA) y comprimir el módulo enchufable. El margen bruto GAAP de 39,1% confirma que hay poder de precio, pero también que el negocio no es de monopolio. Ojo: no confundir el crecimiento del capex de IA con crecimiento capturable por COHR.


### Valuacion que exige el precio
Market cap $38,6B y EV ≈ $40,9B: 5,7x el revenue del FY26 ($7,12B) y ~3,7x el revenue implícito del FY27 si se cumple la guía de más de 60% (~$11B). Con un EPS GAAP trimestral de $1,90 (~$7,6 anualizado), el P/E GAAP es ~26x. El precio exige, más o menos, que el revenue llegue a ~$14-15B hacia el FY29 con margen operativo de ~17% y que se sostenga un múltiplo de ~2,8x revenue. En otras palabras: ~28% CAGR desde el FY26 por 3 años, sin que el ciclo de capex de IA se dé vuelta. Hoy el FCF es negativo (capex de $775M en el trimestre y OCF negativo), así que el precio no está anclado en caja actual sino en el retorno del capex de InP.


### Conviccion: 0.4


### Caja neta terminal: -700000000.0 · Dilucion esperada %: 0.06


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue del Q1 FY27 (cerrado el 30-sep-2026): $2,37B, +50% interanual y +56% pro forma
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
  - **cited_text**: Q1 REVENUE OF $2.37B, INCREASED 50% Y/Y AND 56% Y/Y ON A PRO FORMA BASIS
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 2370324000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Margen bruto GAAP del Q1 FY27: 39,1% (+254 pb interanual); EPS GAAP diluido de $1,90
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
  - **cited_text**: GAAP gross margin of 39.1% and GAAP net income of $1.90 per diluted share
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: La empresa guía un crecimiento de revenue pro forma de más de 60% para el FY27
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
  - **cited_text**: We expect fiscal 2027 pro forma revenue growth to exceed 60%.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: c4
  - **contenido**: La CFO apunta a un primer trimestre con margen bruto non-GAAP mayor a 45% antes de fin del calendario 2028, vía optimización de precios y mejoras de costo
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
  - **cited_text**: We expect to achieve our first quarter with non-GAAPgross margin above 45% before the end of calendar 2028.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: c5
  - **contenido**: Revenue del FY26: $7,118B, contra $5,810B del FY25 (+22,5%)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
  - **cited_text**: Revenues FY2026 7118181000
  - **source_date**: 2026-08-14
  - **known_at**: 2026-08-14
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 7118181000.0
  - **escala**: 
  - **periodo**: FY
- [5]:
  - **claim_id**: c6
  - **contenido**: Acciones en circulación: 196,96M al último 10-Q, contra 157,15M un año antes (+25,3%)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
  - **cited_text**: dei:EntityCommonStockSharesOutstanding 196958669
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 196958669.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: c7
  - **contenido**: Caja de $1,553B más $200M de inversiones de corto plazo, contra deuda de largo plazo de $3,981B al 30-sep-2026
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
  - **cited_text**: CashAndCashEquivalents 1552929000; LongTermDebt 3980711000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 1552929000.0
  - **escala**: 
  - **periodo**: instant
- [7]:
  - **claim_id**: c8
  - **contenido**: Capex del trimestre: $775,5M (contra $1,10B en todo el FY26); flujo operativo del trimestre de −$92,7M según el pack
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
  - **cited_text**: PaymentsToAcquirePropertyPlantAndEquipment Q 775547000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: -92681000.0
  - **escala**: 
  - **periodo**: Q
- [8]:
  - **claim_id**: c9
  - **contenido**: Inventarios de $3,34B, equivalentes a ~35% del revenue trimestral anualizado: riesgo de capital de trabajo si el ciclo gira
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
  - **cited_text**: InventoryNet 3341373000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: La integración vertical en láseres de InP permite capturar margen del componente escaso de los transceptores de 800G/1.6T; esa ventaja se erosiona si se suma capacidad de láser en la industria o si CPO desplaza al módulo enchufable
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
  - **cited_text**: durable gross margin expansion, driven by pricing optimization and cost improvements
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c5
- c6
- c8

### bull
- **tesis**: Coherent es uno de los dos o tres proveedores occidentales integrados verticalmente (láser InP + módulo) en 800G/1.6T. La demanda de interconexión óptica de los clusters de IA crece más rápido que la oferta de láseres. El capex actual asegura capacidad de 6" InP justo cuando 1.6T escala, y la mezcla junto con los precios llevan el margen bruto non-GAAP por encima de 45%. Revenue de ~$20B al FY29 con margen operativo de ~22%.
- **supuestos**:
  - El capex de IA de los hyperscalers sigue creciendo hasta 2028
  - 1.6T escala en 2027-28 y COHR retiene participación en láseres EML/CW
  - El margen bruto non-GAAP supera 45% antes de fin del CY2028 (guía de la empresa)
  - CPO no canibaliza materialmente el módulo enchufable antes de 2029
  - No hay dilución adicional relevante
- **contraste_con_calculadoras**: El bull exige ~41% CAGR desde el FY26 por 3 años (de $7,1B a ~$20B). Ancla: gr_sales_20_3y (~22%); el exceso sobre 20% CAGR lo hace más exigente, por eso P(bull)=0,25 y no más. A 3,5x revenue con 22% de margen, el EV sería ~$70B contra $40,9B hoy.
- **evidencia**: []

### bear
- **tesis**: Los transceptores ópticos son un negocio cíclico y comoditizable. Innolight y Eoptolink ganan participación con costo menor, los hyperscalers presionan precios, y CPO/LPO o la sobrecapacidad de láseres (incluida la que construye la propia COHR) liberan el cuello. Si el capex de IA se normaliza en 2027-28, quedan $3,3B de inventario, una base de activos inflada por capex de ~$3B/año y $4B de deuda. El revenue vuelve a ~$8B con márgenes de un dígito alto y la acción cotiza como industrial fotónico (~1,5x revenue).
- **supuestos**:
  - El capex de IA se aplana o cae en 2027-2028
  - Hay compresión de precios en 800G/1.6T por competencia china
  - Write-downs de inventario y capacidad ociosa en las fábs de InP
  - El múltiplo comprime a ~1,5x revenue, como en el ciclo telecom de 2001 o el datacom de 2019
- **contraste_con_calculadoras**: El bear vale ~$12B de EV con caja neta de −$3,7B: equity de ~$8,3B contra $38,6B hoy (−75-80%). En el bear el FCF negativo acumulado no requiere equity nuevo, gracias a la caja y las líneas, pero la deuda neta crece.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q2 FY27 (trimestre cerrado en dic-2026): revenue secuencial contra la guía de más de 60% anual, y margen bruto
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: Guías de capex 2027 de los hyperscalers (MSFT/GOOGL/AMZN/META) en sus resultados del Q4 2026
  - **fecha_esperada**: 2027-02-05
  - **tipo**: otro
- [2]:
  - **descripcion**: OFC 2027: demos de 1.6T/3.2T y anuncios de CPO (riesgo de desplazamiento del módulo enchufable)
  - **fecha_esperada**: 2027-03-20
  - **tipo**: producto
- [3]:
  - **descripcion**: Arranque de capacidad de 6" InP financiada con el capex actual
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar con fuentes la trayectoria del precio de los últimos 6 meses (precio actual $196,19) ni explicar movimientos mayores a 30%. Se agotó el límite de búsquedas.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000820318/000119312526447200/d176836dex991.htm
    - **source_date**: 2026-11-04
    - **verification**: hypothesis
- [1]:
  - **tipo**: dilucion_no_explicada
  - **severidad**: alta
  - **cita**:
    - **claim**: Las acciones pasaron de 157,15M a 196,96M en 12 meses (+25,3%). Lo más probable es la conversión de la preferida Series B de Bain ($2,15B nominal, conversión ~$85 más PIK), pero no la verifiqué en un filing. Si la preferida siguiera viva, faltarían ~25-30M acciones potenciales en el inventario.
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
    - **source_date**: 2026-11-04
    - **verification**: hypothesis
- [2]:
  - **tipo**: fcf_negativo_capex
  - **severidad**: media
  - **cita**:
    - **claim**: Capex de $775,5M en un solo trimestre y flujo operativo de −$92,7M pese a un revenue récord: la expansión se financia con balance.
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: capital_de_trabajo
  - **severidad**: media
  - **cita**:
    - **claim**: Inventarios de $3,34B: riesgo de write-down ante un cambio de ciclo o de generación (800G→1.6T)
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000820318.json
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: El revenue trimestral sigue en ≥$2,37B (nivel del Q1 FY27), lo que es coherente con la guía de más de 60% para el FY27
- **fecha_limite**: 2027-05-15
- **que_lo_mataria**: Que el revenue trimestral reportado del Q3 FY27 (10-Q de ~mayo-2027) quede por debajo de $2,2B, es decir, una caída secuencial con la guía de más de 60% intacta en el papel: señal de que el ciclo giró o de pérdida de participación
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Capex agregado guiado para 2027 por MSFT+GOOGL+AMZN+META, variación interanual
  - **umbral**: < +10% interanual
  - **comparador**: Capex agregado de 2026 de los mismos cuatro hyperscalers
  - **fuente_medicion**: 10-K/10-Q y earnings calls de los hyperscalers (enero-febrero 2027)
  - **accion_si_dispara**: Despertar al PM: revisar el tamaño y bajar P(bull); si coincide con revenue_q < $2,2B, recortar 50%
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_q
- **operador**: <
- **umbral**: 2200000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el capex de InP de 6" y la rampa de 1.6T se vean en margen bruto non-GAAP sostenido de 43-45% con revenue trimestral de más de $3B
- **months_to_inflection**: 18
- **fundamental_impact_if_successful**: Revenue anualizado de más de $12B con margen operativo de más de 18%: EPS de ~$10-12 y FCF positivo una vez que el capex se normalice
- **independent_evidence**: El revenue trimestral ya está en $2,37B (+50% interanual, filing SEC) y el margen GAAP subió 254 pb, lo que muestra demanda y precio. El capex de IA de los hyperscalers es la vara externa (no la verifiqué en esta corrida).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Liquidez de $1,75B más EBITDA operativo positivo (EPS GAAP de $1,90 en el trimestre). No depende de ATM. El capex de ~$3B/año se cubre con flujo operativo más deuda.
- **stress_funding_gap**: El runway de estrés del pack es de 15,8 meses. Si la demanda cae, la empresa puede recortar capex discrecional; el riesgo es el apalancamiento (deuda de $3,98B), no la solvencia inmediata.
- **subsequent_capital_need**: Bajo. Después de la rampa, el capex se puede normalizar; no requiere equity para monetizar.
- **dilution_exposure**: +25% en 12 meses, probablemente por conversión de la preferida (no verificado). La dilución futura esperada es solo SBC, ~2%/año.
- **price_implied_requirements**: ~28% CAGR de revenue por 3 años desde el FY26, hasta ~$15B, con ~17% de margen operativo. Tasa base: ~22% de las empresas sostienen ≥20% CAGR por 3 años, y menos aún al 28%.
- **dependencia_politica_publica**: Baja. Hay exposición a controles de exportación US-China (fábricas en China y clientes chinos), pero el camino no depende de subsidios.
- **critical_unverified_assumption**: Que el capex de IA en óptica siga creciendo hasta 2028 y que COHR retenga margen frente a Innolight/Eoptolink y frente a CPO
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, COHR carga dos años más de capex alto con FCF negativo y deuda de ~$4B. La acción probablemente comprime a 2-2,5x revenue y el retorno queda plano o negativo a 3 años, aunque no es letal: el negocio base es rentable y no necesita equity.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 20000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 3.5
  - **margen_terminal_pct**: 22.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 3000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1000000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 15000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.8
  - **margen_terminal_pct**: 17.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 8000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.5
  - **margen_terminal_pct**: 8.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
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
  - **motivo**: XBRL: coincide (2.37e+09 ≈ 2.37e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: XBRL: coincide (7.118e+09 ≈ 7.118e+09)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.97e+08 ≈ 1.97e+08)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.553e+09 ≈ 1.553e+09)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-9.268e+07 ≈ -9.268e+07)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central c2: fuente NO primaria (company_statement) — no es un hecho verificado
- no-central c9 sin procedencia
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea