# ALAB — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-04 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Astera Labs (ALAB) vende silicio de conectividad para servidores y racks de IA: retimers PCIe/CXL (Aries), controladores de memoria CXL (Leo), retimers Ethernet/cables activos (Taurus) y switches de fabric (Scorpio P/X). En el Q3 2026 Scorpio pasó a ser la familia de productos más grande gracias al switch X-Series de 320 lanes en volumen. Por qué captura valor (y no el cliente): vende chips con firmware y software de telemetría propios (COSMOS) que se integran al diseño de la plataforma del cliente; una vez que gana un socket en una generación, cambiar de proveedor implica recalificar. El marg

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.12
- **deuda_neta**: -1378243000.0
- **acciones**: 174782075.0
- **caja**: 1378243000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 558.7481, 'base': 279.8293, 'bear': 61.7821}, 'e_v': 295.0472, 'precio': 218.63, 'retorno_esperado': 0.0778, 'perdida_bear': -0.7174, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $168.69; hoy $218.63 (retorno esperado 8%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 4000000000.0
  - **multiplo_salida**: 25.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 8000000000.0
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
  - **nombre**: base
  - **metrica_terminal**: 2200000000.0
  - **multiplo_salida**: 22.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 5000000000.0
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
  - **metrica_terminal**: 600000000.0
  - **multiplo_salida**: 15.0
  - **anios**: 4
  - **prob**: 0.25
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
  - **dilucion_sbc**: 0.1

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue trimestral reportado en el
  - **afirmacion**: Si el revenue trimestral reportado en el 10-Q del Q2 2027 es menor a $550M (por debajo del Q3 2026), la rampa de Scorpio era un pico y no una franquicia: la tesis de captura del fabric scale-up se recorta.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 550000000.0
  - **fecha_limite**: 2027-08-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 168.6942
- **recorte**: 216.8685
- **salida**: 410.6965

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Astera Labs (ALAB) vende silicio de conectividad para servidores y racks de IA: retimers PCIe/CXL (Aries), controladores de memoria CXL (Leo), retimers Ethernet/cables activos (Taurus) y switches de fabric (Scorpio P/X). En el Q3 2026 Scorpio pasó a ser la familia de productos más grande gracias al switch X-Series de 320 lanes en volumen. Por qué captura valor (y no el cliente): vende chips con firmware y software de telemetría propios (COSMOS) que se integran al diseño de la plataforma del cliente; una vez que gana un socket en una generación, cambiar de proveedor implica recalificar. El margen bruto del Q3 (~72%: 422,8M sobre 584,9M) muestra poder de precio. Riesgos estructurales de captura: (a) Broadcom compite en switches PCIe y retimers, y además arma paquetes con Ethernet; (b) NVIDIA resuelve el scale-up con NVLink propio, y los ASIC de los hyperscalers pueden integrar las funciones de retimer/switch; (c) Credo (CRDO) compite en AEC/Ethernet. El cuello lo puede capturar otro si el scale-up se estandariza sobre la propia NVLink de NVIDIA o sobre Ethernet de Broadcom. No confundir crecimiento del capex de IA con crecimiento capturable: la tesis depende de que ALAB gane share en fabric de scale-up, no solo de que crezca el sector.


### Valuacion que exige el precio
EV ~$36,7B. Es 43x el revenue de FY2025 (dato viejo); medido contra el run-rate del Q3 2026 ($2,34B) son ~15,7x revenue y ~51x el operating income GAAP anualizado. Para justificar el precio con un retorno del ~10% anual en 4 años, el EV terminal (2030) tiene que ser ~$53B: con 22x EBITDA eso son ~$2,4B de EBITDA, o sea ~$6B de revenue con margen del 40%. Partiendo de un FY2026 estimado en ~$1,9B, implica ~33% de CAGR por 4 años sobre una base que ya se duplicó dos veces. La tasa base para sostener ≥30% de CAGR por 5 años es ~6%, aunque el crecimiento cercano está contratado por las rampas de diseño ya ganadas.


### Conviccion: 0.4


### Caja neta terminal: 6400000000.0 · Dilucion esperada %: 0.12


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue Q3 2026 de $584,9M, +49% QoQ y +154% YoY
  - **tipo**: hecho
  - **source_url**: https://ir.asteralabs.com/news-releases/news-release-details/astera-labs-reports-third-quarter-2026-financial-results
  - **cited_text**: Record quarterly revenue of $584.9 million, up 49% QoQ and up 154% year-over-year
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 584.9
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Scorpio pasó a ser la familia de productos más grande, con el X-Series de 320 lanes en producción de volumen
  - **tipo**: declaracion_empresa
  - **source_url**: https://ir.asteralabs.com/news-releases/news-release-details/astera-labs-reports-third-quarter-2026-financial-results
  - **cited_text**: Scorpio fabric switches became the company's largest product family, led by volume production of the Scorpio X-Series 320-lane fabric switch
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Gross profit Q3 2026 de $422,8M (margen bruto ~72%)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: GrossProfit Q3 2026 = 422,752,000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 422.752
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Operating income GAAP Q3 2026 de $179,1M
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: OperatingIncomeLoss Q3 2026 = 179,056,000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 179.056
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja $209,4M más inversiones de corto plazo $1.168,8M (liquidez ~$1,38B), sin deuda financiera material reportada
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: Cash 209,396,000; ShortTermInvestments 1,168,847,000
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 209.396
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Revenue FY2025 de $852,5M (+115% vs. $396,3M en FY2024)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: Revenues FY2025 = 852,525,000
  - **source_date**: 2026-02-20
  - **known_at**: 2026-02-20
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 852.525
  - **escala**: M
  - **periodo**: FY
- [6]:
  - **claim_id**: C7
  - **contenido**: Acciones en circulación 174,78M vs. 168,90M un año antes (~3,5% de dilución anual, principalmente por SBC)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: shares outstanding 174,782,075
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 174.782075
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Al precio de $218 el EV (~$36,7B) equivale a ~15,7x el revenue anualizado del Q3 (~$2,34B) y ~51x el operating income GAAP anualizado
  - **tipo**: inferencia
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
  - **cited_text**: derivado de revenue_q y operating_income_loss_q del pack
  - **source_date**: 2026-12-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C3
- C4

### bull
- **tesis**: ALAB pasa a ser el proveedor estándar de fabric scale-up no-NVIDIA (Scorpio X / UALink / PCIe 6-7) en los racks de ASIC propios de los hyperscalers y en los racks de AMD, y además retiene su liderazgo en retimers. El revenue llega a ~$9B en 2030 con un margen EBITDA del 45%, porque el contenido por acelerador sube con cada generación (switch más retimer más memoria CXL más óptica).
- **supuestos**:
  - Revenue 2030 de $9B (CAGR ~47% desde ~$1,9B en FY2026)
  - Margen EBITDA del 45% sostenido con margen bruto ≥70%
  - Múltiplo de salida de 25x EBITDA (líder de conectividad de IA todavía creciendo >25%)
  - Broadcom y NVLink no desplazan a Scorpio en las plataformas ASIC
- **contraste_con_calculadoras**: El bull da EBITDA de $4B x 25 = $100B de EV más ~$9B de caja, contra $36,7B de EV hoy (~2,7x). Exige un crecimiento que logra ~3% de las empresas (gr_sales_40_5y); lo anclo a tech_leader_captura (~25%) y le asigno P=0,25.
- **evidencia**: []

### bear
- **tesis**: El salto del Q3 (+49% QoQ) es un pico de rampa concentrado en pocos programas y clientes. En 2027-28 el scale-up se consolida sobre NVLink (NVIDIA, incluido NVLink Fusion) y sobre Ethernet scale-up de Broadcom (Tomahawk), y los ASIC propios integran las funciones de retimer. ALAB queda como proveedor de nicho de retimers con precios en baja: revenue de ~$2B y margen EBITDA del 30%, valuado como semiconductor cíclico.
- **supuestos**:
  - Revenue 2030 de ~$2,0B (por debajo del run-rate actual: se pierde share en el fabric)
  - Margen EBITDA del 30% por presión de precio y mayor gasto en I+D
  - Múltiplo de 15x EBITDA, semiconductor maduro
  - FCF acumulado de solo $1,5B
- **contraste_con_calculadoras**: El bear da EBITDA de $0,6B x 15 = $9B de EV más ~$2,9B de caja, alrededor de $11,9B de equity contra $38,1B de market cap: −69%. No hay riesgo de financiamiento (es caja positiva), así que la pérdida viene íntegramente de la compresión de múltiplo y de share.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q4 2026 y guía del Q1 2027: se ve si el +49% QoQ se sostiene o es un pull-in
  - **fecha_esperada**: 2027-02
  - **tipo**: earnings
- [1]:
  - **descripcion**: Rampa de las plataformas UALink/scale-up de AMD y de los ASIC de hyperscalers que usan Scorpio X
  - **fecha_esperada**: 2027-H2
  - **tipo**: producto
- [2]:
  - **descripcion**: 10-K FY2026: concentración de clientes y vigencia de los warrants de Amazon
  - **fecha_esperada**: 2027-02
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar con búsquedas el movimiento de precio de los últimos 6 meses (se agotó el cupo de búsqueda); con $218 y 154% de crecimiento YoY es probable un movimiento >30% que queda sin explicar en este dossier
    - **source_url**: https://ir.asteralabs.com/news-releases/news-release-details/astera-labs-reports-third-quarter-2026-financial-results
    - **source_date**: 2026-11-04
    - **verification**: hypothesis
- [1]:
  - **tipo**: concentracion_clientes
  - **severidad**: media
  - **cita**:
    - **claim**: El crecimiento está liderado por la rampa de un solo producto (Scorpio X), probablemente concentrado en pocos hyperscalers/plataformas; no se verificó el % por cliente en el 10-Q
    - **source_url**: https://ir.asteralabs.com/news-releases/news-release-details/astera-labs-reports-third-quarter-2026-financial-results
    - **source_date**: 2026-11-04
    - **verification**: company_statement
- [2]:
  - **tipo**: inventario_y_capital_trabajo
  - **severidad**: baja
  - **cita**:
    - **claim**: Inventario de $200,9M al Q3 2026 con caja operativa trimestral de solo ~$75M en el Q1; vigilar la conversión de caja
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001736297.json
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el revenue trimestral reportado en el 10-Q del Q2 2027 es menor a $550M (por debajo del Q3 2026), la rampa de Scorpio era un pico y no una franquicia: la tesis de captura del fabric scale-up se recorta.
- **fecha_limite**: 2027-08-31
- **que_lo_mataria**: Revenue del Q2 2027 < $550M, o un crecimiento YoY de ALAB por debajo del crecimiento del capex de los hyperscalers durante dos trimestres seguidos (pérdida de share frente a Broadcom/NVLink)
- **id**: F-ALAB-REVQ-2027Q2
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Crecimiento YoY del revenue de ALAB vs. crecimiento YoY del capex agregado de MSFT+GOOGL+AMZN+META
  - **umbral**: Crecimiento de ALAB < crecimiento del capex hyperscaler durante 2 trimestres consecutivos
  - **comparador**: Capex trimestral combinado de los 4 hyperscalers (10-Q)
  - **fuente_medicion**: 10-Q de ALAB (revenue) y 10-Q de los hyperscalers (purchases of property and equipment), en SEC EDGAR
  - **accion_si_dispara**: Recortar la posición 50% y abrir revisión de la tesis de share en el fabric
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 550000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el revenue del 1S 2027 sostenga ≥$600M por trimestre con margen bruto ≥70%, mostrando que Scorpio X es una franquicia multi-cliente y no un pico de rampa
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: Run-rate >$2,4B con operating margin GAAP ~30%: valida la base de ~$6B en 2030
- **independent_evidence**: Las guías de capex de los hyperscalers y la adopción de UALink/PCIe 6 por AMD y los ASIC; falta verificar en esta corrida (no se pudo buscar)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Total: liquidez de $1,38B, operating income positivo, sin necesidad de capital externo
- **stress_funding_gap**: Ninguno: aun con la caída de revenue del bear sigue generando caja
- **subsequent_capital_need**: Ninguno material; la dilución viene por SBC (~3,5%/año)
- **dilution_exposure**: SBC de ~3-3,5% anual; los warrants de Amazon son un remanente menor (no verificado en esta corrida)
- **price_implied_requirements**: Requiere ~33% de CAGR de revenue por 4 años, hasta ~$6B en 2030 con 40% de margen EBITDA; sostener ≥30% por 5 años lo logra ~6% de las empresas (gr_sales_30_5y)
- **dependencia_politica_publica**: Baja; la exposición indirecta viene de los controles de exportación de chips de IA a China
- **critical_unverified_assumption**: Que el scale-up no-NVIDIA (ASIC propios, AMD) adopte el fabric de ALAB en lugar de Ethernet scale-up de Broadcom o de NVLink Fusion
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el negocio no muere (es caja positiva), pero a ~16x revenue un crecimiento plano por 2 años comprime el múltiplo a la mitad: retorno ~0 o negativo en 4 años. El precio no tolera atraso.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 4000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 25.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: tech_leader_captura
  - **fcf_cumulative**: 8000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2200000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 22.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 5000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 15.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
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

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: revenue_cagr_4y
- **metrica_obligatoria_bajo**: 0.2
- **metrica_obligatoria_alto**: 0.4
- **banda_inputs**:
  - **g_exigido**: 0.33
  - **g_sost_bajo**: 0.2
  - **g_sost_alto**: 0.4
- **precio_referencia**: 218.055
- **financing_gap**: None
- **permanent_loss_mechanism**: El scale-up de IA se estandariza sobre NVLink o sobre Ethernet de Broadcom y ALAB queda como proveedor de retimers de nicho: el múltiplo se comprime de ~50x a ~15x EBITDA sobre un revenue estancado.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.849e+08 ≈ 5.849e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.228e+08 ≈ 4.228e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.791e+08 ≈ 1.791e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.094e+08 ≈ 2.094e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.525e+08 ≈ 8.525e+08)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.748e+08 ≈ 1.748e+08)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas

- no-central C8 sin procedencia
- calibración bull (D3): ancla 'tech_leader_captura' no verificada contra la fuente — informa, no gatea