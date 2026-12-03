# NVMI — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-02-17 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Nova (Israel, 20-F/6-K) vende sistemas de metrología de proceso (óptica integrada/standalone, X-ray, química/materiales) para fabs de lógica avanzada, memoria (DRAM/HBM) y advanced packaging. Captura de valor: la metrología es un nicho de pocos jugadores (KLA dominante, Onto, Camtek en packaging, Nova en dimensional/materiales) con alto costo de cambio una vez calificada la herramienta en el flujo de un nodo; eso sostiene ~57% de margen bruto (Q3-26 57,7%). Pero NO controla el cuello: el driver es el capex WFE de TSMC/Samsung/SK Hynix/Micron/Intel/China, y KLA puede resolver el mismo paso con 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.08
- **deuda_neta**: -370991000.0
- **acciones**: 29278401.0
- **caja**: 1120991000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 712.0538, 'base': 433.9247, 'bear': 161.002}, 'e_v': 418.6947, 'precio': 344.302, 'retorno_esperado': 0.0501, 'perdida_bear': -0.5324, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $266.09; hoy $344.30 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 836000000.0
  - **multiplo_salida**: 25.0
  - **anios**: 4
  - **prob**: 0.22
  - **fcf_cumulative**: 1900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 560000000.0
  - **multiplo_salida**: 20.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 1400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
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
  - **metrica_terminal**: 280000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.28
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08

### Falsadores (ficha)
- [0]:
  - **id**: Si los ingresos FY2026 reportados (6-K Q
  - **afirmacion**: Si los ingresos FY2026 reportados (6-K Q4 / 20-F) quedan por debajo de $1.050M —es decir, Q4 falla la guía y el crecimiento anual queda bajo ~19%, por debajo del crecimiento de los pares de control de proceso— la tesis de ganancia de intensidad/share se debilita.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1050000000.0
  - **fecha_limite**: 2027-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 266.0881
- **recorte**: 307.7531
- **salida**: 523.3808

### Factores de carga
- **cadena_semis**: 1.0
- **ai_datacenter_capex**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Nova (Israel, 20-F/6-K) vende sistemas de metrología de proceso (óptica integrada/standalone, X-ray, química/materiales) para fabs de lógica avanzada, memoria (DRAM/HBM) y advanced packaging. Captura de valor: la metrología es un nicho de pocos jugadores (KLA dominante, Onto, Camtek en packaging, Nova en dimensional/materiales) con alto costo de cambio una vez calificada la herramienta en el flujo de un nodo; eso sostiene ~57% de margen bruto (Q3-26 57,7%). Pero NO controla el cuello: el driver es el capex WFE de TSMC/Samsung/SK Hynix/Micron/Intel/China, y KLA puede resolver el mismo paso con su suite. El crecimiento del sector (GAA, backside power, HBM, packaging) no es automáticamente capturable: Nova lo captura solo si gana posiciones en nodo por nodo frente a KLA/Onto. Último dato: Q3-26 récord $287,8M (+28% a/a), guía Q4 $305-315M → FY26 ≈$1,09B (primera vez >$1B).


### Valuacion que exige el precio
A $345,63 (mcap $11,0B; EV pack $9,9B, que usa liquidez sin restar los $750M de convertibles → EV real ≈$10,6B). Sobre FY26e ≈$1,09B de ingresos: ~9,7x EV/ventas; EBITDA FY26e ≈$360M → ~29x; non-GAAP EPS FY26e ≈$11 → ~31x. Owner-FCF FY25 ≈$218M (FCF yield pack 1,98%). Para un retorno ~10% anual a 4 años con salida a 20-22x EBITDA (múltiplo de semicap de calidad en mitad de ciclo), el precio exige ~$700-750M de EBITDA en 2030 ≈ ingresos ~$2,0B con 36% de margen EBITDA: ~16-18% CAGR por 4-5 años sin un año de bajón WFE. Eso está entre gr_sales_20_3y (~22%) y gr_sales_20_5y (~12%); en un negocio cíclico que tuvo -10% a/a en 2023, es exigente.


### Conviccion: 0.4


### Caja neta terminal: 1900000000.0 · Dilucion esperada %: 0.08


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos Q3 2026 de $287,8M, +13% t/t y +28% a/a
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326005034/zk2636340.htm
  - **cited_text**: Total revenues for the third quarter of 2026 were $287.8 million, an increase of 13% compared with the second quarter of 2026 and an increase of 28% compared with the third quarter of 2025.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 287.8
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Margen bruto Q3 2026 57,7% vs 56,5% Q2-26 y 56,7% Q3-25; opex $73,3M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326005034/zk2636340.htm
  - **cited_text**: Gross margin in the third quarter of 2026 was 57.7%, compared with 56.5% in the second quarter of 2026 and 56.7% in the third quarter of 2025.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Ingresos Q1 2026 $235,3M, +10% a/a (arranque de año lento; aceleración en 2S26)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326002666/zk2635325.htm
  - **cited_text**: Total revenues for the first quarter of 2026 were $235.3 million, an increase of 6% compared with the fourth of 2025 and an increase of 10% compared with the first quarter of 2025.
  - **source_date**: 2026-05-14
  - **known_at**: 2026-05-14
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 235.3
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Ingresos FY2025 $880,6M (+31% vs $672,4M FY2024); operating income $253,5M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326000504/zk2634307.htm
  - **cited_text**: revenue = 880577000 USD (SEC XBRL companyfacts, FY2025 20-F)
  - **source_date**: 2026-02-17
  - **known_at**: 2026-02-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 880.577
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Operating income FY2025 $253,5M (margen ~29%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326000504/zk2634307.htm
  - **cited_text**: operating_income_loss = 253468000 USD (SEC XBRL companyfacts)
  - **source_date**: 2026-02-17
  - **known_at**: 2026-02-17
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 253.468
  - **escala**: M
  - **periodo**: FY
- [5]:
  - **claim_id**: C6
  - **contenido**: En sept-2025 emitió $750M de notas convertibles 0% con vencimiento 2030-09-15, con capped calls
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1109345/000117891326000504/zk2634307.htm
  - **cited_text**: In September 2025, the Company issued $750,000 aggregate principal amount, 0% coupon rate of Convertible Senior Notes due 2030
  - **source_date**: 2026-02-17
  - **known_at**: 2026-02-17
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Guía Q4 2026: ingresos $305-315M; non-GAAP EPS $3,03-3,18
  - **tipo**: declaracion_empresa
  - **source_url**: https://stockanalysis.com/stocks/nvmi/transcripts/726235-q3-2026/
  - **cited_text**: We currently expect revenues for the quarter to be between $305 million and $315 million.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Modelo objetivo: ingresos >$1B con margen operativo 28-33% (alcanzado antes de lo planeado)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.webull.com/news/15872752446053376
  - **cited_text**: The financial target model calls for revenue above $1 billion, with an operating margin of 28%-33%.
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Crecimiento Q3 impulsado por memoria y advanced packaging (récord en packaging)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9176076/nova-ltd-nvmi-reports-record-q3-revenue-surpassing-guidance-with-strong-margins
  - **cited_text**: The strong performance was driven by growth in the memory and advanced packaging segments
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Liquidez (caja+inversiones CP y LP) $1.121M al cierre FY2025, contra $750M de convertibles → caja neta ≈$370M
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001109345/000117891326000504/zk2634307.htm
  - **cited_text**: cash 214462000 + short_term_investments 321798000 + long_term_investments 584731000 (XBRL)
  - **source_date**: 2026-02-17
  - **known_at**: 2026-02-17
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 214.462
  - **escala**: M
  - **periodo**: instant
- [10]:
  - **claim_id**: C11
  - **contenido**: Precio de conversión de las notas 2030 ≈$380 y cap del capped call ≈$535 (de memoria, NO verificado en esta sesión)
  - **tipo**: estimacion
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1109345/000117891325003200/exhibit_99-1.htm
  - **cited_text**: Prior to June 15, 2030, the Notes will be convertible at the option of the holders of Notes only upon the satisfaction of certain conditions
  - **source_date**: 2025-09-02
  - **known_at**: 2025-09-02
  - **materiality**: secundaria
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C4
- C6

### bull
- **tesis**: La transición a GAA/backside power, HBM y advanced packaging multiplica los pasos de metrología por oblea (intensidad de control de proceso creciendo más rápido que el WFE), y Nova gana share en materiales/química y X-ray, con aceleración visible: 2S26 >33% a/a, Q3 récord con margen bruto 57,7% y Q4 guiado a $310M. Ingresos ~$2,2B en 2030 con margen EBITDA ~38%, salida 25x.
- **supuestos**:
  - WFE 2027-2030 sin caída anual >10% (ciclo de IA/memoria sostenido)
  - Intensidad de metrología sube 1-2 pp del WFE en nodos ≤2nm y HBM
  - Nova mantiene/gana posiciones de proceso frente a KLA y Onto
  - Margen bruto ≥57% y apalancamiento operativo a 33%+ operativo
  - Restricciones a China no recortan >10% de ingresos
- **contraste_con_calculadoras**: Bull 2030: EBITDA $836M x25 = EV $20,9B + caja neta ~$2,4B ⇒ ~2,1x el mcap actual en 4 años (~20% anual). Exige ~19% CAGR de ventas por 4 años (ancla gr_sales_20_5y ~12%); le asigno 0,22, <2x la tasa base, justificado por momentum de 2S26 y el modelo >$1B ya cumplido.
- **evidencia**: []

### bear
- **tesis**: Nova es un proveedor cíclico de WFE cotizando como compounder secular a ~30x ganancias en pico de ciclo de memoria/IA. Un digest de capex (memoria post-HBM, pausa en China por controles de exportación, Intel/Samsung recortando foundry) hace caer ingresos 15-25% como en 2019/2023, el margen operativo vuelve a ~25% y el múltiplo se comprime a 13-15x EBITDA. KLA, con escala y suite integrada, captura la mayor parte de la intensidad incremental; Nova queda como segunda fuente con poder de precio limitado. La tesis falla: el valor es el negocio actual a múltiplo de mitad de ciclo.
- **supuestos**:
  - Pico de WFE en 2026-27 seguido de caída
  - Ingresos 2030 ≈ $1,0B (sin crecimiento neto vs FY26)
  - Margen EBITDA 28%
  - Múltiplo de salida 14x EBITDA (semicap en valle)
  - Riesgo geopolítico Israel/China eleva prima de riesgo
- **contraste_con_calculadoras**: Bear 2030: EBITDA $280M x14 = EV $3,9B + caja neta ~$1,2B ⇒ ~$5,1B, ~-53% vs mcap actual. El precio hoy no tiene margen para un ciclo normal: el valor de mitad de ciclo (owner-FCF ~$300M x 22-25x) cae en $205-255/acción, bajo el precio.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4/FY2026 y guía Q1 2027 (confirmar FY26 >$1,05B y tono 2027)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Pronósticos WFE 2027 de SEMI/Gartner y guías de capex de TSMC, SK Hynix, Samsung, Micron
  - **fecha_esperada**: 2027-01-31
  - **tipo**: otro
- [2]:
  - **descripcion**: 20-F FY2026 (exposición China, concentración clientes, términos convertibles)
  - **fecha_esperada**: 2027-03-31
  - **tipo**: regulatorio
- [3]:
  - **descripcion**: Posibles nuevas reglas de control de exportación de EE.UU. a China en semicap
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar la trayectoria de precio de los últimos 6 meses (límite de búsquedas); no puedo explicar ni descartar un movimiento >30%. Con Q3 récord y guía fuerte, probablemente hubo un re-rating alcista, pero no está verificado.
    - **source_url**: https://www.gurufocus.com/news/9177711/nova-ltd-nvmi-q3-2026-earnings-call-highlights-record-revenue-1-billion-milestone-reached-ahead-of-plan
    - **source_date**: 2026-11-05
    - **verification**: hypothesis
- [1]:
  - **tipo**: valuacion_pico_ciclo
  - **severidad**: alta
  - **cita**:
    - **claim**: ~29x EBITDA y ~31x EPS non-GAAP FY26e en un negocio que cayó 10% a/a en Q3-2023
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1109345/000117891323003599/zk2330511.htm
    - **source_date**: 2023-11-09
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: dilucion_convertible
  - **severidad**: baja
  - **cita**:
    - **claim**: $750M de convertibles 0% 2030 con capped calls; términos exactos de conversión/cap no verificados en esta sesión
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1109345/000117891326000504/zk2634307.htm
    - **source_date**: 2026-02-17
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: geopolitica_china_israel
  - **severidad**: media
  - **cita**:
    - **claim**: Exposición material a clientes chinos (controles de exportación EE.UU.) y operaciones centrales en Israel
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1109345/000117891326000504/zk2634307.htm
    - **source_date**: 2026-02-17
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si los ingresos FY2026 reportados (6-K Q4 / 20-F) quedan por debajo de $1.050M —es decir, Q4 falla la guía y el crecimiento anual queda bajo ~19%, por debajo del crecimiento de los pares de control de proceso— la tesis de ganancia de intensidad/share se debilita.
- **fecha_limite**: 2027-03-31
- **que_lo_mataria**: Q4-26 < ~$285M (bajo la guía $305-315M) o crecimiento FY26 de Nova inferior al de Onto/KLA en control de proceso
- **id**: F-NVMI-REV-FY26
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento de ingresos FY2026 de Nova vs crecimiento del segmento de control de proceso de KLA y de Onto Innovation
  - **umbral**: Crecimiento de Nova < crecimiento de pares en control de proceso, o ingresos FY26 < $1.050M
  - **comparador**: Onto Innovation (ONTO) ingresos FY2026; KLA segmento Semiconductor Process Control
  - **fuente_medicion**: 6-K/20-F de Nova; 10-K de ONTO y 10-Q/10-K de KLA en sec.gov
  - **accion_si_dispara**: Despertar al PM: recortar 50% y reevaluar como cíclica pura
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1050000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Ingresos FY2026 >$1B confirmados y guía 1S27 que muestre crecimiento a/a sostenido (no un pico de memoria)
- **months_to_inflection**: 3
- **fundamental_impact_if_successful**: Valida un nivel base de ~$1,1-1,2B de ingresos con margen operativo ~30%, y owner-FCF ~$300M+
- **independent_evidence**: Aceleración de 2S26 (+28% a/a en Q3 según 6-K) en paralelo a capex récord de memoria/HBM y packaging de los fabricantes; los pares (Onto, Camtek) reportan la misma demanda de packaging (no verificado en esta sesión)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente cubierto: negocio generador de caja (CFO FY25 $245,6M) con liquidez ~$1,12B; no necesita capital
- **stress_funding_gap**: Ninguno: incluso con caída de 30% en ingresos sigue rentable; la convertible de $750M vence en 2030 y la liquidez la cubre
- **subsequent_capital_need**: Ninguna; solo capex ~$30M/año y eventual M&A
- **dilution_exposure**: Baja: SBC ~2-3%/año; convertibles 2030 (~2M acciones potenciales, ~6%) mitigadas con capped call hasta el cap
- **price_implied_requirements**: ~16-18% CAGR de ventas por 4-5 años sin año de caída, con margen EBITDA ~36% y salida ≥20x; la tasa base de sostener ≥20% por 5 años es ~12%, y en semicap cíclico es menor
- **dependencia_politica_publica**: Indirecta: los controles de exportación de EE.UU. a China pueden recortar demanda; el CHIPS Act empuja capex de fabs en EE.UU. pero no es un subsidio a Nova
- **critical_unverified_assumption**: Que la intensidad de metrología por oblea en GAA/HBM/packaging crezca de forma estructural y que Nova (no KLA) capture ese incremento, por encima del ciclo WFE
- **test_de_atraso**: Si todo sale bien pero 2 años más tarde (un digest de WFE en 2027-28 antes del próximo ciclo), las ganancias caen 20-30% transitoriamente y el múltiplo se comprime: a este precio el retorno a 4 años queda cerca de 0-5% anual. El negocio sobrevive sin problema (caja neta, rentable), pero el retorno del inversor se pierde por pagar precio de pico.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 836000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 25.0
  - **margen_terminal_pct**: 38.0
  - **anios**: 4
  - **prob**: 0.22
  - **ancla_tasa_base**: gr_sales_20_5y
  - **fcf_cumulative**: 1900000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 560000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 20.0
  - **margen_terminal_pct**: 35.0
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 280000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 28.0
  - **anios**: 4
  - **prob**: 0.28
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08

### factores_carga
- [0]:
  - **factor**: cadena_semis
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: Aunque el pack muestre crecimiento 31% y margen alto (señales de compounder), los ingresos de Nova dependen del capex WFE y cayeron ~10% a/a en 2023 (6-K Q3-2023 en sec.gov); se underwritea como cíclica con FCF de mitad de ciclo.
- **metrica_obligatoria_nombre**: owner_fcf_mitad_ciclo_usd
- **metrica_obligatoria_bajo**: 270000000.0
- **metrica_obligatoria_alto**: 340000000.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 205.0
  - **valor_mitad_ciclo_alto**: 260.0
- **precio_referencia**: 345.63
- **financing_gap**: None
- **permanent_loss_mechanism**: Comprar a múltiplo de pico un negocio cíclico cuyo FCF de mitad de ciclo justifica ~$205-260/acción: si KLA/Onto capturan la intensidad incremental, el re-rating a la baja es permanente.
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
  - **motivo**: XBRL: período distinto: claim=Q vs ref=FY
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: período distinto: claim=Q vs ref=FY
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.806e+08 ≈ 8.806e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.535e+08 ≈ 2.535e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.145e+08 ≈ 2.145e+08)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_20_5y' no verificada contra la fuente — informa, no gatea