# WOLF — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** especulativa · **Cuello:** Sustratos de SiC · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Wolfspeed hace sustratos de carburo de silicio (SiC) y chips de potencia (Power $117M y Materials $38M en el 1T FY27, revenue total $155M). Salió del Chapter 11 el 29-sep-2025. En el 1T FY27 el gross profit fue de −$34M (margen GAAP de −22%), el resultado operativo de −$112,8M y el cash usado en operaciones de −$84,2M. Novedades del delta:
(1) Nada nuevo cambia la tesis. El 8-K del 4-nov-2026 repite el préstamo condicional del DoW por $1,5B a 30 años (todavía no cerrado), la extensión del acuerdo con Infineon a obleas de 200mm y el acuerdo plurianual con BorgWarner para inversores de 800V. Sum

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.35
- **deuda_neta**: 641378000.0
- **acciones**: 53581878.0
- **caja**: 1039222000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 69.6256, 'base': 6.126, 'bear': 0.0}, 'e_v': 13.2005, 'precio': 22.46, 'retorno_esperado': -0.1244, 'perdida_bear': -1.0, 'horizonte': 4, 'exige_el_precio': 'rendir 20% a 4a pide ≤ $6.37; hoy $22.46 (retorno esperado -12%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 480000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.15
  - **fcf_cumulative**: -500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 800000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.45
  - **fcf_cumulative**: -900000000.0
  - **new_equity_proceeds**: 200000000.0
  - **new_equity_shares**: 15000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 650000000.0
  - **multiplo_salida**: 1.0
  - **anios**: 4
  - **prob**: 0.4
  - **fcf_cumulative**: -1200000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 40000000.0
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
  - **id**: La tesis exige que el gross profit GAAP 
  - **afirmacion**: La tesis exige que el gross profit GAAP trimestral sea positivo hacia el 4T FY27. Si en el 4T FY27 (reportado en el 10-K de ago-2027) gross_profit_q sigue menor que 0, la economía de la unidad no cierra y salgo.
  - **metrica**: gross_profit
  - **operador**: <
  - **umbral**: 0.0
  - **fecha_limite**: 2027-09-15
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 6.366
- **recorte**: 9.7028
- **salida**: 51.1769

### Factores de carga
- **cadena_semis**: 1.0
- **politica_industrial_us**: 0.5
- **ai_datacenter_capex**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
Wolfspeed hace sustratos de carburo de silicio (SiC) y chips de potencia (Power $117M y Materials $38M en el 1T FY27, revenue total $155M). Salió del Chapter 11 el 29-sep-2025. En el 1T FY27 el gross profit fue de −$34M (margen GAAP de −22%), el resultado operativo de −$112,8M y el cash usado en operaciones de −$84,2M. Novedades del delta:
(1) Nada nuevo cambia la tesis. El 8-K del 4-nov-2026 repite el préstamo condicional del DoW por $1,5B a 30 años (todavía no cerrado), la extensión del acuerdo con Infineon a obleas de 200mm y el acuerdo plurianual con BorgWarner para inversores de 800V. Suman tracción comercial, pero ninguno arregla el margen.
(2) El pack ya corrige la deuda: long_term_debt de $1,68B. EV de $1,62B, o ~2,6x el revenue anualizado (~$620M).
(3) Precio: cerró en $22,79 el 4-nov-2026, día del reporte, y hoy está en $18,2 (−20%). El rango de 52 semanas es $13,49–$80,82.
Captura de valor del cuello: todavía NO. Wolfspeed es casi el único productor occidental de 200mm a escala, pero la oferta china deprime los precios y Coherent compite en el mismo cuello. Con márgenes negativos, el valor del cuello hoy lo capturan los clientes (Infineon, BorgWarner, Renesas). Son ellos quienes aseguran el suministro barato.


### Valuacion que exige el precio
Market cap de $975M (53,6M de acciones a $18,2). EV del pack: $1,62B (deuda de $1,68B menos ~$1,04B de liquidez), ~2,6x el revenue anualizado (~$620M), con gross profit negativo. Para justificar ~$1,6-1,8B de EV a 12x EBITDA hacen falta ~$140-150M de EBITDA sostenible. Eso equivale a ~$0,95-1B de revenue con margen EBITDA del ~15%, o sea ~12% de CAGR durante 4 años, partiendo de un margen bruto de −22%. El precio bajó ~20% desde el reporte, así que hoy exige algo menos que el escenario base completo. Aun así sigue exigiendo el turnaround de margen: el margen de seguridad sigue siendo escaso. Cuidado: si convierten las notas 1,5L y las de Renesas (~30M de acciones potenciales), el equity por acción se diluye ~35%.


### Conviccion: 0.22


### Caja neta terminal: -1600000000.0 · Dilucion esperada %: 0.35


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue 1T FY27 de $155M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: Wolfspeed, Inc. (NYSE: WOLF) today announced its results for the first quarter of fiscal 2027.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 155.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Gross profit trimestral negativo: −$34M en el 1T FY27
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: results for the first quarter of fiscal 2027
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: -34.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Caja + inversiones de corto plazo de ~$995M al cierre del 1T FY27 (caja $411,3M)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: results for the first quarter of fiscal 2027
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 411.3
  - **escala**: M
  - **periodo**: instant
- [3]:
  - **claim_id**: c4
  - **contenido**: Cash usado en operaciones de −$84,2M en el trimestre
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: results for the first quarter of fiscal 2027
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: -84.2
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: Préstamo del Department of War por $1,5B a 30 años: es CONDICIONAL, no está cerrado
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: Announced conditional 30-year, $1.5 billion loan commitment from U.S. Department of War
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: c6
  - **contenido**: Infineon extendió el acuerdo de suministro de obleas de 150mm e incluyó las de 200mm
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: Expanded and extended existing 150mm long-term supply silicon carbide wafer supply agreement with Infineon Technologies AG to include 200mm.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Acuerdo plurianual con BorgWarner para inversores de SiC de 800V
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: Announced a multiyear supply agreement for our silicon carbide devices to support BorgWarner's next-generation 800V
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Colocación privada de mar-2026: 3.250.030 acciones + 2M pre-funded warrants con strike de $0,01. Evidencia de dilución post-Chapter 11
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/895419/000119312526116036/d75349d8k.htm
  - **cited_text**: 3,250,030 shares (the “Shares”) of the Company’s common stock
  - **source_date**: 2026-03-19
  - **known_at**: 2026-03-19
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Cierre de $22,79 el 4-nov-2026 (día del reporte); rango de 52 semanas $13,49–$80,82; precio objetivo de consenso $25 (Hold)
  - **tipo**: hecho
  - **source_url**: https://stockanalysis.com/stocks/wolf/
  - **cited_text**: 52-Week Range · 13.49 - 80.82
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Deuda de largo plazo de $1,68B en el balance del 1T FY27 (XBRL)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
  - **cited_text**: results for the first quarter of fiscal 2027
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3
- c4
- c5

### bull
- **tesis**: Wolfspeed es el único productor occidental de SiC de 200mm a escala. Infineon (200mm), BorgWarner (800V) y la demanda de potencia de alta tensión para data centers de IA y defensa llenan Mohawk Valley y JP. El préstamo del DoW por $1,5B se cierra durante 2027 y refinancia deuda cara. Con más utilización, el margen bruto pasa a positivo durante FY27-28 y al FY2030 se llega a ~$1,6B de revenue con margen EBITDA del ~30%.
- **supuestos**:
  - El préstamo del DoW se cierra sin warrants que diluyan de forma material
  - Gross profit trimestral mayor que 0 hacia el 4T FY27
  - Revenue con ~27% de CAGR hasta FY2030
  - El precio chino del sustrato se estabiliza
- **contraste_con_calculadoras**: El bull ($480M de EBITDA a 14x, ~$6,7B de EV) exige un CAGR de ventas >20% durante 4 años más una fuerte expansión de margen. La tasa base gr_sales_20_3y es ~22% y margin_expand_5y ~20%. Asigno P(bull)=0,15, por debajo de la tasa base.
- **evidencia**: []

### bear
- **tesis**: El SiC es un commodity. SICC, TankeBlue y otros bajan el precio del sustrato más rápido de lo que Wolfspeed baja su costo, y el margen bruto sigue negativo. La empresa quema ~$85-100M por trimestre más intereses (deuda de $1,68B que crece por el PIK). El préstamo del DoW no se cierra o llega con dilución. Hacia 2028-29, con la caja ($995M) agotada, hace falta otra ampliación de capital barata o una reestructuración. La colocación de mar-2026 ya muestra que el equity post-Chapter 11 sirve de fuente de financiamiento.
- **supuestos**:
  - Margen bruto ≤0 durante FY27
  - El préstamo del DoW no se cierra en 2027
  - Precio del sustrato chino a la baja
  - Burn de ≥$350M por año
- **contraste_con_calculadoras**: Liquidez de $1,04B contra un burn operativo de ~$340M por año más capex e intereses: ~2,5-3 años de runway sin financiamiento nuevo (el runway de 6,3 meses del pack solo cuenta la caja). El bear vale ~1x revenue de EV ($650M), contra $1,68B de deuda, así que el equity queda cerca de cero salvo por la caja remanente.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Cierre definitivo (o caída) del préstamo del DoW por $1,5B
  - **fecha_esperada**: 2027-H1
  - **tipo**: financiamiento
- [1]:
  - **descripcion**: Earnings del 2T FY27: trayectoria del margen bruto y del burn
  - **fecha_esperada**: 2027-02
  - **tipo**: earnings
- [2]:
  - **descripcion**: 10-K FY27: gross profit del 4T FY27
  - **fecha_esperada**: 2027-08
  - **tipo**: earnings
- [3]:
  - **descripcion**: Rampa de 200mm para Infineon y BorgWarner (volúmenes)
  - **fecha_esperada**: 2027
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: margen_bruto_negativo
  - **severidad**: alta
  - **cita**:
    - **claim**: Gross profit trimestral de −$34M sobre $155M de revenue
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: financiamiento_condicional
  - **severidad**: alta
  - **cita**:
    - **claim**: El préstamo del DoW por $1,5B es condicional, no está cerrado
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000895419/000089541926000075/ex991q1-27.htm
    - **source_date**: 2026-11-04
    - **verification**: company_statement
- [2]:
  - **tipo**: dilucion
  - **severidad**: media
  - **cita**:
    - **claim**: Colocación privada de mar-2026 por 3,25M de acciones + 2M pre-funded warrants; dilución del pack del 107% en 12 meses (efecto de la emisión post-Chapter 11)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/895419/000119312526116036/d75349d8k.htm
    - **source_date**: 2026-03-19
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El precio cayó de $22,79 (4-nov) a $18,2 (−20%) sin un catalizador específico identificado (búsquedas limitadas). La señal del delta (+28%) no se pudo reconciliar con los precios observados. Rango de 52 semanas de $13,49–$80,82: alta volatilidad no del todo explicada
    - **source_url**: https://stockanalysis.com/stocks/wolf/
    - **source_date**: 2026-11-05
    - **verification**: media_report

### falsador
- **afirmacion**: La tesis exige que el gross profit GAAP trimestral sea positivo hacia el 4T FY27. Si en el 4T FY27 (reportado en el 10-K de ago-2027) gross_profit_q sigue menor que 0, la economía de la unidad no cierra y salgo.
- **fecha_limite**: 2027-09-15
- **que_lo_mataria**: Un gross profit trimestral negativo en el 4T FY27, o el margen bruto de Wolfspeed por debajo del de la división SiC de Coherent con los precios del sustrato chino todavía en baja
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Margen bruto del negocio de SiC frente al mejor comparable occidental
  - **umbral**: Margen bruto de WOLF <0% mientras Coherent reporta margen positivo en SiC
  - **comparador**: Coherent (COHR), segmento de materiales/SiC
  - **fuente_medicion**: 10-K de WOLF FY27 (sec.gov) y 10-K/10-Q de COHR
  - **accion_si_dispara**: Despertar al PM: salida de la posición
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: gross_profit
- **operador**: <
- **umbral**: 0.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Cierre definitivo del préstamo del DoW por $1,5B más margen bruto trimestral positivo
- **months_to_inflection**: 10
- **fundamental_impact_if_successful**: Refinancia deuda cara, extiende el runway más allá de 2029 y valida la economía de la unidad en 200mm
- **independent_evidence**: Contratos con terceros grandes (Infineon 200mm, BorgWarner 800V, Renesas como acreedor/cliente). Compromiso condicional del DoW
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Liquidez de ~$1,04B más STI: cubre ~2,5 años de burn operativo más intereses. Alcanza para llegar al hito del 4T FY27 sin el préstamo del DoW
- **stress_funding_gap**: Si el margen sigue negativo y el préstamo del DoW cae, la caja se agota hacia mediados de 2028-29 y el gap llega a ~$300-500M
- **subsequent_capital_need**: Capex para llenar y expandir 200mm (Siler City/JP); depende del préstamo del DoW
- **dilution_exposure**: Convertibles 1,5L y de Renesas (~30M de acciones potenciales, ~55% del conteo actual), colocaciones privadas y posibles warrants ligados al préstamo del DoW
- **price_implied_requirements**: EV de $1,62B: exige ~$140M de EBITDA a 12x, o sea ~12% de CAGR de ventas durante 4 años más un salto de margen bruto de −22% a ~+30%. La expansión de margen sostenida tiene una tasa base de ~20%
- **dependencia_politica_publica**: Alta. El préstamo del DoW es anunciado/condicional, no obligado. Los créditos fiscales CHIPS/48D también pesan
- **critical_unverified_assumption**: Que el costo de 200mm baje más rápido que el precio del SiC chino, lo que daría margen bruto positivo
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (margen positivo recién en FY29), la caja se agota antes. Hace falta capital nuevo a precio deprimido o una segunda reestructuración: el equity pierde la mayor parte del valor aunque el negocio sobreviva
- **analyst_classification**: especulativa

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 480000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 4
  - **prob**: 0.15
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: -500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 800000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 15.0
  - **anios**: 4
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -900000000.0
  - **new_equity_proceeds**: 200000000.0
  - **new_equity_shares**: 15000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 300000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 650000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.0
  - **margen_terminal_pct**: 0.0
  - **anios**: 4
  - **prob**: 0.4
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1200000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 40000000.0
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
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5
- [2]:
  - **factor**: ai_datacenter_capex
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
  - **motivo**: XBRL: coincide (1.55e+08 ≈ 1.55e+08)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-3.4e+07 ≈ -3.4e+07)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.113e+08 ≈ 4.113e+08)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-8.42e+07 ≈ -8.42e+07)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central c5: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 3/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea