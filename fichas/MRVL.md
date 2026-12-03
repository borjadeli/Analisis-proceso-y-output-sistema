# MRVL — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-26 · **Conocido hasta:** 2026-12-01 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Marvell (MRVL) diseña semiconductores para infraestructura de datos: conectividad óptica/eléctrica (DSP PAM4, interconexión de alta velocidad) y silicio custom (XPU/ASIC) para hyperscalers. El cuello que ataca es la interconexión y el compute custom de los clusters de IA. Captura de valor: en conectividad tiene posición de duopolio (con Broadcom) en DSPs ópticos y el valor lo captura el diseñador del chip, no el fabricante del módulo. En custom ASIC la captura es más débil: el hyperscaler es dueño de la arquitectura, Broadcom es el líder en escala, y el cliente puede llevar el diseño a su equi

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.1
- **deuda_neta**: 4013900000.0
- **acciones**: 878200000.0
- **caja**: 950800000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 297.6233, 'base': 157.433, 'bear': 34.7009}, 'e_v': 148.6514, 'precio': 162.89, 'retorno_esperado': -0.0226, 'perdida_bear': -0.787, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $84.99; hoy $162.89 (retorno esperado -2%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 13500000000.0
  - **multiplo_salida**: 20.0
  - **anios**: 4
  - **prob**: 0.2
  - **fcf_cumulative**: 22000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 8000000000.0
  - **buyback_shares**: 32000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8400000000.0
  - **multiplo_salida**: 17.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 15000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1000000000.0
  - **distributions**: 6000000000.0
  - **buyback_shares**: 40000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3000000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.3
  - **fcf_cumulative**: 6000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 33000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12

### Falsadores (ficha)
- [0]:
  - **id**: Si los ingresos trimestrales del Q4 FY27
  - **afirmacion**: Si los ingresos trimestrales del Q4 FY27 (trimestre cerrado ~ene-2027, reportado ~mar-2027) quedan por debajo de $3.0B, la aceleración que promete management (Custom en el 2S FY27) no ocurrió y la tesis de crecimiento capturable cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 3000000000.0
  - **fecha_limite**: 2027-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 84.9919
- **recorte**: 109.2632
- **salida**: 218.762

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-26


### Negocio y posicion en el cuello
Marvell (MRVL) diseña semiconductores para infraestructura de datos: conectividad óptica/eléctrica (DSP PAM4, interconexión de alta velocidad) y silicio custom (XPU/ASIC) para hyperscalers. El cuello que ataca es la interconexión y el compute custom de los clusters de IA. Captura de valor: en conectividad tiene posición de duopolio (con Broadcom) en DSPs ópticos y el valor lo captura el diseñador del chip, no el fabricante del módulo. En custom ASIC la captura es más débil: el hyperscaler es dueño de la arquitectura, Broadcom es el líder en escala, y el cliente puede llevar el diseño a su equipo interno o a otro proveedor (por ejemplo MediaTek o Alchip) generación tras generación. Ese es un falsador estructural. Ojo: el crecimiento del capex de IA no se traduce uno a uno en ingresos capturables por MRVL. En el Q2 FY27 los ingresos fueron récord: $2.739B (+37% interanual), con Data Center +46%. Para el Q3 la guía es $3.15B ±5% y NVIDIA entró con $2B en preferidas convertibles en marzo de 2026. Hay una alerta grave: la acción subió ~233% en lo que va de 2026 hasta ~$283 a principios de octubre y hoy cotiza a $130.93 (−54%). Con mis búsquedas no pude confirmar la causa. La prensa menciona un posible 'acuerdo Lumentum de $115B', que no está verificado, y tampoco descarto un split. La convicción baja por esto.


### Valuacion que exige el precio
Con el data pack: EV de $121.8B, 14.9x los ingresos FY26 y ~9.7x el run-rate de la guía Q3 ($3.15B × 4 = $12.6B), FCF yield de 1.2%. Si ~$11.5B de FY27 se toman como base, el precio exige llegar a ~$20–22B de ingresos en FY30–31 (~16–18% CAGR por 4 años) con margen EBITDA de ~40% y salida a ~18x EBITDA para empatar. Es exigente pero no heroico: está cerca del escenario base. La alerta: si el conteo de acciones del pack es incorrecto (split o emisión por M&A), toda esta aritmética cambia.


### Conviccion: 0.35


### Caja neta terminal: 5000000000.0 · Dilucion esperada %: 0.1


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Ingresos Q2 FY27 de $2.739B, récord, +37% interanual; Data Center +46% interanual.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
  - **cited_text**: Q2 Net Revenue: $2.739 billion, a new record, grew by 37% year-on-year
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 2739.3
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Ingreso neto GAAP Q2 FY27 de $308.0M ($0.33/acción); non-GAAP $865.9M; flujo operativo de $605.5M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
  - **cited_text**: GAAP net income for the second quarter of fiscal 2027 was $308.0 million, or $0.33 per diluted share.
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: Guía Q3 FY27: ingresos de $3.150B ±5%, margen bruto non-GAAP de 57.5–58.5%, 921M acciones diluidas promedio. La empresa dice que eleva el outlook de FY27 y FY28 y que el negocio Custom acelera fuerte en el 2S FY27.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
  - **cited_text**: we are again raising our revenue outlook for both fiscal 2027 and fiscal 2028
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: c4
  - **contenido**: Ingresos FY26 de $8.19B vs $5.77B en FY25 (+42%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
  - **cited_text**: XBRL companyfacts: Revenues FY2026 8,194.6M
  - **source_date**: 2026-03-11
  - **known_at**: 2026-03-11
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 8194.6
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: c5
  - **contenido**: El 31/03/2026 Marvell emitió 2.0M de acciones Series A Convertible Preferred a NVIDIA por $2.0B.
  - **tipo**: hecho
  - **source_url**: https://investor.marvell.com/sec-filings/all-sec-filings/content/0001835632-26-000019/mrvl-20260502.htm
  - **cited_text**: On March 31, 2026, we completed the issuance of Series A Convertible Preferred Stock to NVIDIA
  - **source_date**: 2026-05-28
  - **known_at**: 2026-05-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: c6
  - **contenido**: En el Q1 FY27 entró además $1.0B de préstamos nuevos y se recompraron $200M de acciones.
  - **tipo**: hecho
  - **source_url**: https://investor.marvell.com/sec-filings/all-sec-filings/content/0001835632-26-000019/mrvl-20260502.htm
  - **cited_text**: $2.0 billion proceeds from issuance of preferred stock, and $1.0 billion proceeds from borrowings
  - **source_date**: 2026-05-28
  - **known_at**: 2026-05-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Según la prensa, la acción subió ~233% en 2026, de $84.98 a ~$283 a principios de octubre; BofA puso un target de $400.
  - **tipo**: hecho
  - **source_url**: https://www.benzinga.com/markets/tech/26/10/62228208/marvell-stock-investor-day-up-230-percent-2026-bofa-40-percent-upside
  - **cited_text**: They went from $84.98 at the end of last year to around $283 on Wednesday.
  - **source_date**: 2026-10-07
  - **known_at**: 2026-10-07
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: El 23/11/2026 la acción saltó 19% hasta $145.68 desde ~$122, junto con un rally tecnológico. Implica una caída >50% desde octubre que no pude explicar.
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9215445/marvell-technology-mrvl-surges-19-amid-tech-rally-valuation-remains-modestly-overvalued
  - **cited_text**: shares jumped sharply by 19.14%, rising $23.40 to $145.68 by late morning trading
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Una fuente secundaria menciona un 'acuerdo Lumentum de $115B' pendiente y resultados del Q3 FY27 el 1/12/2026. Lo del acuerdo NO está verificado.
  - **tipo**: estimacion
  - **source_url**: https://cryptobriefing.com/marvell-earnings-preview-revenue-growth-lumentum/
  - **cited_text**: as its $115 billion Lumentum deal looms
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: central
  - **verification**: search_summary
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Management apunta a hasta $90B de ingresos para FY2031 (Investor Day). Es declaración de la empresa vía prensa.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.tipranks.com/news/marvell-mrvl-stocks-wild-200-rally-may-have-more-upside-ahead
  - **cited_text**: management targeting up to $90 billion in revenue by FY2031
  - **source_date**: 2026-10-11
  - **known_at**: 2026-10-11
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: Caja de $3.93B y deuda de largo plazo de $4.96B al cierre del Q2 FY27 (XBRL).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
  - **cited_text**: XBRL companyfacts cash 3,932.8M; long-term debt 4,962.9M
  - **source_date**: 2026-08-28
  - **known_at**: 2026-08-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 3932.8
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- c1
- c3
- c4

### bull
- **tesis**: MRVL es el segundo proveedor de silicio custom y conectividad para hyperscalers, con NVIDIA como socio de capital. La aceleración de Custom en el 2S FY27, más los DSP ópticos de 1.6T y la óptica co-empaquetada, la llevan a ~$30B de ingresos en FY31 con margen EBITDA del 45%. La caída del 54% desde octubre da un punto de entrada con el negocio subyacente intacto.
- **supuestos**:
  - Ingresos de ~$30B en el año 4 (~27% CAGR desde ~$11.5B en FY27)
  - Margen EBITDA terminal del 45% gracias al apalancamiento operativo
  - Múltiplo de salida de 20x EBITDA (comparable con Broadcom con crecimiento >20%)
  - Conserva al menos 2 programas XPU grandes en las próximas generaciones
  - La causa de la caída de nov-26 no altera la economía por acción
- **contraste_con_calculadoras**: EV terminal de ~$270B vs $121.8B de hoy. Exige un CAGR de ventas del 27% por 4 años: la tasa base gr_sales_20_5y es ~12%, así que P(bull) se fija en 0.20 (<2x la tasa base), sostenida por el backlog de bookings de IA reportado.
- **evidencia**: []

### bear
- **tesis**: El custom ASIC es un negocio de diseño ganado por generación y sin lock-in. Los hyperscalers verticalizan o reparten los sockets con Broadcom, MediaTek y equipos propios. La conectividad se comoditiza con la óptica co-empaquetada integrada en los switches de NVIDIA y Broadcom. Si el capex de IA hace pico en 2027, los ingresos vuelven a ~$10B, el margen GAAP sigue deprimido por amortizaciones y SBC (GAAP de $0.33 vs non-GAAP de $0.94 por acción) y el múltiplo se comprime al de un semiconductor cíclico. Además, la caída >50% sin explicar puede reflejar una adquisición transformacional grande pagada con acciones (Lumentum, sin verificar) que diluya y traslade riesgo de integración.
- **supuestos**:
  - Ingresos de ~$10B en el año 4 (pierde sockets custom; el capex de IA se normaliza)
  - Margen EBITDA del 30%
  - Múltiplo de 12x EBITDA (semiconductor cíclico maduro)
  - FCF acumulado de ~$6B, parte usado en recompras
  - Sin dilución por M&A en el caso base del bear (si existe, empeora)
- **contraste_con_calculadoras**: EV terminal de ~$36B vs $121.8B de hoy: −65% o más antes de caja. Es plausible si se repite un ciclo de inventario o capex como 2022–23 en semis (la acción ya corrigió ~50% dos veces en 2026).
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q3 FY27: contraste con la guía de $3.15B, guía Q4 y outlook FY28; explicación de la caída de oct–nov
  - **fecha_esperada**: 2026-12-01
  - **tipo**: earnings
- [1]:
  - **descripcion**: Confirmación o desmentida y términos de la supuesta transacción con Lumentum (estructura en acciones o caja, dilución)
  - **fecha_esperada**: 2026-12-31
  - **tipo**: otro
- [2]:
  - **descripcion**: 10-K FY27 con revenue de Custom y Data Center y backlog
  - **fecha_esperada**: 2027-03-15
  - **tipo**: earnings
- [3]:
  - **descripcion**: Rampa de los nuevos programas XPU custom en el 2S FY27/FY28
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: La acción pasó de ~$283 (oct-26) a ~$122 (20-nov-26), −57%. Sin explicación verificada: puede ser un acuerdo de M&A grande (Lumentum, $115B según una fuente no primaria), un split o una corrección sectorial.
    - **source_url**: https://www.gurufocus.com/news/9215445/marvell-technology-mrvl-surges-19-amid-tech-rally-valuation-remains-modestly-overvalued
    - **source_date**: 2026-11-23
    - **verification**: media_report
- [1]:
  - **tipo**: posible_dilucion_M&A
  - **severidad**: alta
  - **cita**:
    - **claim**: Hay mención de un 'acuerdo Lumentum de $115B' pendiente; si se paga en acciones, el conteo podría casi duplicarse.
    - **source_url**: https://cryptobriefing.com/marvell-earnings-preview-revenue-growth-lumentum/
    - **source_date**: 2026-11-23
    - **verification**: search_summary
- [2]:
  - **tipo**: calidad_ganancias
  - **severidad**: media
  - **cita**:
    - **claim**: GAAP de $0.33 vs non-GAAP de $0.94 por acción en el Q2 FY27: brecha grande por amortizaciones y SBC.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
    - **source_date**: 2026-08-27
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: consistencia_datos
  - **severidad**: baja
  - **cita**:
    - **claim**: flag_balance_revisar=1: la 'liquidez' del pack ($950.8M) viene de 2024 y no cuadra con la caja de $3.93B de ago-26.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001835632/000183563226000022/q227_8kx812026ex-991.htm
    - **source_date**: 2026-08-28
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si los ingresos trimestrales del Q4 FY27 (trimestre cerrado ~ene-2027, reportado ~mar-2027) quedan por debajo de $3.0B, la aceleración que promete management (Custom en el 2S FY27) no ocurrió y la tesis de crecimiento capturable cae.
- **fecha_limite**: 2027-03-31
- **que_lo_mataria**: revenue_q < $3.0B en el 10-Q/10-K del Q4 FY27, debajo incluso de la guía del Q3 ($3.15B).
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual del revenue Data Center de MRVL vs crecimiento interanual del revenue de semiconductores de IA de Broadcom
  - **umbral**: MRVL por debajo del 50% de la tasa de Broadcom en 2 trimestres consecutivos
  - **comparador**: Broadcom (AVGO), líder del custom ASIC
  - **fuente_medicion**: Earnings releases y 10-Q de MRVL y AVGO en sec.gov
  - **accion_si_dispara**: Recortar 50% y revisar la tesis de captura en custom
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 3000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Rampa de Custom XPU en el 2S FY27, visible en los ingresos del Q3/Q4 FY27 (≥$3.15B por trimestre) y en el outlook FY28
- **months_to_inflection**: 4
- **fundamental_impact_if_successful**: Run-rate >$13B con margen operativo non-GAAP de ~35%; sostiene ~25% de crecimiento en FY28
- **independent_evidence**: NVIDIA invirtió $2B en preferidas (contraparte de primer nivel). El revenue de Data Center crece 46% interanual con clientes hyperscaler y está auditado en los filings.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: flujo operativo de ~$0.6B por trimestre, caja de $3.93B y el hito no requiere capital externo
- **stress_funding_gap**: Bajo estrés (caída del capex de IA) el FCF sigue positivo. La deuda de ~$5B es manejable; no hay brecha.
- **subsequent_capital_need**: Ninguna orgánica. El riesgo de capital viene de M&A (posible acuerdo grande pagado en acciones).
- **dilution_exposure**: SBC de ~3.4% en 12 meses, preferida convertible de NVIDIA de $2B y riesgo no cuantificado de emisión por M&A
- **price_implied_requirements**: ~16–18% CAGR de ventas por 4 años con margen EBITDA del 40% y 18x. Según gr_sales_20_3y/5y, solo el 12–22% de las empresas sostiene ≥20%, así que el precio exige algo cercano a la tasa base.
- **dependencia_politica_publica**: Baja. Hay exposición a controles de exportación a China y aranceles a semis, no a subsidios.
- **critical_unverified_assumption**: Que Marvell retenga los sockets XPU de sus hyperscalers en la próxima generación y que la caída de nov-26 no refleje una dilución estructural por M&A
- **test_de_atraso**: Si todo sale bien pero dos años tarde, el negocio de conectividad y el FCF sostienen un valor cercano al bear/base: ~$10–14B de ingresos, retorno plano o negativo por compresión del múltiplo, pero sin riesgo de solvencia. Duele en costo de oportunidad, no mata.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 13500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 20.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 4
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_5y
  - **fcf_cumulative**: 22000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 8000000000.0
  - **buyback_shares**: 32000000.0
  - **dilucion_sbc**: 0.1
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 17.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 15000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1000000000.0
  - **distributions**: 6000000000.0
  - **buyback_shares**: 40000000.0
  - **dilucion_sbc**: 0.1
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 4
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 6000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 33000000.0
  - **dilucion_sbc**: 0.12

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
  - **motivo**: XBRL: coincide (2.739e+09 ≈ 2.739e+09)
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
  - **motivo**: XBRL: coincide (8.195e+09 ≈ 8.195e+09)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.933e+09 ≈ 3.933e+09)

### Flags de supervivencia


### Motivos / notas
- central c3: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'gr_sales_20_5y' no verificada contra la fuente — informa, no gatea