# CIEN — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Sistemas ópticos DCI / coherentes / long-haul · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-26 · **Conocido hasta:** 2026-09-03 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Ciena vende sistemas de transporte óptico coherente (WaveLogic, plataformas WaveServer/6500), pluggables coherentes y software/servicios. Sus clientes son hyperscalers (DCI y, cada vez más, redes dentro y entre campus de IA), operadores de telecomunicaciones y redes submarinas. Por qué captura valor: es el líder de escala en módems coherentes de alta velocidad. Invierte en I+D unos US$237M por trimestre, una cifra que ningún rival óptico salvo Nokia (que incorporó Infinera) puede igualar, y está en el camino crítico del tráfico entre data centers de IA. Límites de esa captura: (1) los hypersca

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 386289000.0
- **acciones**: 141808525.0
- **caja**: 2843554000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 416.1098, 'base': 254.401, 'bear': 45.3719}, 'e_v': 232.1195, 'precio': 301.564, 'retorno_esperado': -0.0835, 'perdida_bear': -0.8495, 'horizonte': 3, 'exige_el_precio': 'rendir 12% a 3a pide ≤ $165.22; hoy $301.56 (retorno esperado -8%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3500000000.0
  - **multiplo_salida**: 16.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 5000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1500000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2600000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 3800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 4500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 660000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 2500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FQ1 2027 (trimestre cer
  - **afirmacion**: Si el revenue de FQ1 2027 (trimestre cerrado ~ene-2027) es menor a US$1,80B, el piso FY27 de US$8,3B (~US$2,08B por trimestre) es inalcanzable y la tesis de crecimiento estructural por IA se vuelve cíclica.
  - **metrica**: revenue_q
  - **operador**: <
  - **umbral**: 1800000000.0
  - **fecha_limite**: 2027-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 165.2181
- **recorte**: 184.2639
- **salida**: 330.3214

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-26


### Negocio y posicion en el cuello
Ciena vende sistemas de transporte óptico coherente (WaveLogic, plataformas WaveServer/6500), pluggables coherentes y software/servicios. Sus clientes son hyperscalers (DCI y, cada vez más, redes dentro y entre campus de IA), operadores de telecomunicaciones y redes submarinas. Por qué captura valor: es el líder de escala en módems coherentes de alta velocidad. Invierte en I+D unos US$237M por trimestre, una cifra que ningún rival óptico salvo Nokia (que incorporó Infinera) puede igualar, y está en el camino crítico del tráfico entre data centers de IA. Límites de esa captura: (1) los hyperscalers diseñan la red y tienen poder de compra; pueden sustituir sistemas por pluggables ZR/ZR+ de terceros (Marvell, Coherent, Cisco/Acacia). (2) Nokia+Infinera compite en el mismo cuello. (3) Hoy el cuello es de oferta: la propia empresa dice que crecería más si se aliviara la cadena de componentes. O sea que parte del valor del cuello lo capturan los proveedores de láseres y DSP. El crecimiento del capex de IA no se traduce 1:1 en crecimiento capturable por Ciena. Hoy lo es (+37% interanual en FQ3), pero el mix sistemas→pluggables y la competencia definen el margen terminal.


### Valuacion que exige el precio
EV de ~US$34,8B (pack). Contra la guía FY26 (US$6,42B) es ~5,4x revenue; contra el piso FY27 (US$8,35B), ~4,2x. Con un margen operativo ajustado de ~20%, el EBIT FY27 sería ~US$1,7B y el precio pagaría ~20x EV/EBIT forward. Para justificarlo con un múltiplo de salida normal de hardware de redes (12–15x EBITDA) hace falta que el revenue siga creciendo ~20% anual en FY27–FY29 hasta ~US$10–11B, con margen EBITDA ≥24%. Es decir: que el ciclo de capex de IA no haga pico en 2027. Los múltiplos del pack (EV/revenue 7,3x, crecimiento 18,8%, FCF yield 1,9%) usan el FY25, que ya no sirve: el revenue corre ~35% por encima.


### Conviccion: 0.35


### Caja neta terminal: 2100000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue FQ3 2026 (trimestre cerrado el 1-ago-2026) de US$1,67B, +37% interanual (vs US$1,22B).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060245/ex9912026q3earningspressre.htm
  - **cited_text**: Fiscal third quarter 2026 revenue was $1.67 billion, up 37% year-over-year
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1671.129
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Guía FY2026 elevada a US$6,42B ±50M (+35% interanual en el punto medio); FQ4 guiado en US$1,75B ±50M.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060245/ex9912026q3earningspressre.htm
  - **cited_text**: Raising revenue guidance for fiscal year 2026 to $6.42 billion plus or minus $50 million, a 35% increase year-over-year at the midpoint
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: Margen bruto GAAP FQ3 de 45,4% (41,3% un año antes), impulsado en parte por reembolsos de aranceles (no recurrentes).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
  - **cited_text**: Our gross margin increased to 45.4% in the third quarter of fiscal 2026, compared to 41.3% in the third quarter of fiscal 2025
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 759.265
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Ganancia operativa GAAP FQ3 2026 de US$301M (dato XBRL del pack).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
  - **cited_text**: Operating income (loss) quarter ended August 1, 2026 (XBRL companyfacts)
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 301.179
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: El 11-jun-2026 Ciena colocó US$2,88B de notas convertibles 0,00% con vencimiento 2031, con las que repagó el term loan 2030.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
  - **cited_text**: Ciena closed a private offering of $ 2.88billion aggregate principal amount of 0.00% Convertible Senior Notes due 2031
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: c6
  - **contenido**: Precio de conversión inicial ≈US$746,66 (1,3393 acciones cada US$1.000), con 60% de prima sobre US$466,67, el cierre del 8-jun-2026. Precio de hoy: US$242,79 (−48% desde entonces).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000119312526267607/d118604dex991.htm
  - **cited_text**: conversion premium of approximately 60.0% percent over the last reported sale price of $466.67 per share
  - **source_date**: 2026-06-11
  - **known_at**: 2026-06-11
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: La empresa proyecta cerrar FY2026 con más de US$10B de backlog y da un piso preliminar de revenue FY2027 de US$8,3–8,4B (≥30% de crecimiento), limitado por oferta.
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/ciena-corporation-q3-2026-earnings-172313935.html
  - **cited_text**: Preliminary fiscal 2027 guidance sets a revenue floor of $8.3 billion to $8.4 billion
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Caja y equivalentes de US$2,446B al 1-ago-2026; con inversiones de corto y largo plazo, liquidez de ~US$2,84B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
  - **cited_text**: Cash and cash equivalents as of August 1, 2026 (XBRL companyfacts)
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 2445.708
  - **escala**: M
  - **periodo**: instant
- [8]:
  - **claim_id**: c9
  - **contenido**: I+D de US$237M en FQ3 (+12% interanual), centrado en módems coherentes WaveLogic para capturar el tráfico de IA.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
  - **cited_text**: we invested $237 million in research and development activities, an increase of 12% compared to the third quarter of fiscal 2025
  - **source_date**: 2026-09-03
  - **known_at**: 2026-09-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Notas senior 2030 de US$400M al 4,00%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026040767/cien-20260502.htm
  - **cited_text**: Ciena issued $ 400.0million in aggregate principal amount of 4.00% fixed-rate senior notes due 2030
  - **source_date**: 2026-06-04
  - **known_at**: 2026-06-04
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: La caída de ~48% del precio entre junio y noviembre de 2026 no tiene explicación verificada en mi evidencia. Hipótesis posibles (sin confirmar): rotación o recorte del trade de IA, temor a sustitución por pluggables o a un pico de capex de los hyperscalers.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000119312526267607/d118604dex991.htm
  - **cited_text**: last reported sale price of $466.67 per share of the Company's common stock on the NYSE on June 8, 2026
  - **source_date**: 2026-06-11
  - **known_at**: 2026-11-26
  - **materiality**: central
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c3
- c5
- c6
- c8

### bull
- **tesis**: Ciena es el proveedor de óptica coherente con más escala justo cuando la IA multiplica el tráfico entre data centers y la óptica entra al campus y al scale-across. El backlog de más de US$10B da visibilidad hasta 2028; el apalancamiento operativo (márgenes de 41%→45%, EPS +215%) se sostiene, y la caída de ~48% desde junio deja el precio en ~4x el revenue del piso FY27. La convertible a US$746 y 0% de cupón asegura capacidad de suministro sin dilución cercana.
- **supuestos**:
  - Revenue FY29 de ~US$13B (~27% CAGR desde FY26)
  - Margen EBITDA de 27% (escala + mix software/pluggables)
  - Múltiplo de salida 16x EBITDA (líder con crecimiento de ~20%)
  - La cadena de suministro se libera y la competencia de Nokia/Infinera no erosiona precios
- **contraste_con_calculadoras**: El EBITDA terminal de ~US$3,5B a 16x da un EV de ~US$56B contra ~US$34,8B hoy: un MOIC de ~1,6–1,7x en 3 años. Exige sostener >20% de CAGR por 3 años (tasa base gr_sales_20_3y ≈22%), por eso P(bull)=0,25.
- **evidencia**: []

### bear
- **tesis**: FY26–FY27 son un pico cíclico de capex de IA: la historia de Ciena (2000–2002, 2017, 2023–24) muestra ciclos de digestión de inventario de clientes de −20–30%. Los hyperscalers migran a pluggables ZR/ZR+ y a ópticas internas, lo que comprime el contenido de sistemas, mientras Nokia+Infinera compite por precio. Los márgenes de FQ3 incluyen reembolsos de aranceles no recurrentes. El backlog no es take-or-pay y puede cancelarse o reprogramarse. La caída de 48% sin explicar puede estar descontando algo que todavía no está en los filings.
- **supuestos**:
  - El revenue vuelve a ~US$5,5B en FY29 (ciclo de digestión)
  - Margen EBITDA de ~12% (precio y mix)
  - Múltiplo de 10x EBITDA (hardware cíclico sin crecimiento)
  - La convertible no convierte: queda como deuda de US$2,88B, compensada por la caja
- **contraste_con_calculadoras**: Un EBITDA de ~US$0,66B a 10x da un EV de ~US$6,6B más caja neta de ~US$0,3B: equity ~80% por debajo del precio actual. Así cotizaba Ciena antes de la IA (~US$7–10B de market cap en 2023–24).
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados FQ4/FY2026 y guía formal FY2027 (confirmar el piso de US$8,3–8,4B y el backlog >US$10B)
  - **fecha_esperada**: 2026-12-10
  - **tipo**: earnings
- [1]:
  - **descripcion**: Guías de capex 2027 de los hyperscalers (MSFT/GOOGL/AMZN/META) en los resultados del Q4 calendario
  - **fecha_esperada**: 2027-02-05
  - **tipo**: otro
- [2]:
  - **descripcion**: Resultados FQ1 2027: primer trimestre del año del piso de guía
  - **fecha_esperada**: 2027-03-05
  - **tipo**: earnings
- [3]:
  - **descripcion**: Ampliación de capacidad de suministro financiada con la convertible 2031
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: La acción cayó de US$466,67 (8-jun-2026) a US$242,79 (26-nov-2026), −48%, sin causa verificada en mi evidencia. No tuve búsquedas disponibles para confirmar si hubo un recorte de guía, la pérdida de un cliente o un selloff sectorial.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000119312526267607/d118604dex991.htm
    - **source_date**: 2026-06-11
    - **verification**: hypothesis
- [1]:
  - **tipo**: margen_no_recurrente
  - **severidad**: media
  - **cita**:
    - **claim**: La expansión del margen bruto de FQ3 incluye reembolsos de aranceles.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000162828026060361/cien-20260801.htm
    - **source_date**: 2026-09-03
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: backlog_no_firme
  - **severidad**: media
  - **cita**:
    - **claim**: El backlog de >US$10B y el piso FY27 son declaraciones de la gerencia. El RPO en XBRL es de apenas US$2,5B (backlog_coverage del pack: 0,52x).
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/ciena-corporation-q3-2026-earnings-172313935.html
    - **source_date**: 2026-09-03
    - **verification**: media_report
- [3]:
  - **tipo**: capped_call_no_verificado
  - **severidad**: baja
  - **cita**:
    - **claim**: No encontré evidencia de un capped call asociado a la convertible 2031. El precio de conversión (US$746,66) está ~3x por encima del precio actual.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000936395/000119312526267607/d118604d8k.htm
    - **source_date**: 2026-06-11
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el revenue de FQ1 2027 (trimestre cerrado ~ene-2027) es menor a US$1,80B, el piso FY27 de US$8,3B (~US$2,08B por trimestre) es inalcanzable y la tesis de crecimiento estructural por IA se vuelve cíclica.
- **fecha_limite**: 2027-03-31
- **que_lo_mataria**: Un revenue trimestral por debajo del FQ4 guiado (US$1,75B) o un recorte del piso FY27, junto con hyperscalers que recortan su capex 2027.
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Capex agregado guiado para 2027 por MSFT+GOOGL+AMZN+META
  - **umbral**: Crecimiento interanual < 0%
  - **comparador**: Capex agregado reportado de 2026
  - **fuente_medicion**: 10-K/10-Q y earnings calls de los cuatro hyperscalers (ene–feb 2027)
  - **accion_si_dispara**: Despertar al PM: recortar 50% y reevaluar el bear de ciclo de digestión
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_q
- **operador**: <
- **umbral**: 1800000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía formal FY2027 (resultados de FQ4, ~dic-2026) y ejecución del FQ1 2027 que confirme ≥30% de crecimiento con el margen sostenido.
- **months_to_inflection**: 4
- **fundamental_impact_if_successful**: Revenue de ~US$8,3B+ y margen operativo ajustado de ~20%+ → EBIT de ~US$1,7B; el precio actual quedaría en ~20x EV/EBIT, con espacio de re-rating si el crecimiento sigue hasta 2028.
- **independent_evidence**: Revenue +37% interanual y margen bruto de 45,4% en filings SEC; un mercado de capitales que absorbió US$2,88B de convertible al 0% con 60% de prima (jun-2026). Falta evidencia independiente reciente que explique la caída de 48% en el precio.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Total: liquidez de ~US$2,84B, ganancia operativa GAAP de US$301M por trimestre y sin vencimientos antes de 2030 (notas por US$400M) y 2031 (convertible). No depende de capital nuevo.
- **stress_funding_gap**: Ninguno en 24 meses, aun con una caída de revenue de 30%: la caja cubre con holgura los US$3,28B de deuda, que vencen recién en 2030–2031.
- **subsequent_capital_need**: Ninguna para monetizar. El riesgo es de asignación: capex de suministro y working capital (inventario de US$872M) si el ciclo se da vuelta.
- **dilution_exposure**: Baja: SBC de ~1%/año (dilución 12m del pack: 0,68%). La convertible convierte recién por encima de US$746,66 (~3,9M acciones, ~2,7%).
- **price_implied_requirements**: Requiere ≥20% de CAGR de revenue por ~3 años (FY26→FY29 hasta ~US$10–11B) con margen EBITDA ≥24%. Según la tasa base gr_sales_20_3y, lo logra ~22% de las empresas comparables. Para una empresa de hardware de redes con historia cíclica, es exigente pero no extremo a ~4x revenue forward.
- **dependencia_politica_publica**: Baja. Aranceles y reembolsos afectan el margen (los reembolsos de FQ3 son no recurrentes); no hay subsidios en el camino crítico.
- **critical_unverified_assumption**: Que la demanda de óptica para IA sea estructural y no un pico de capex con posterior digestión, y que los pluggables de terceros no canibalicen el contenido de sistemas de Ciena.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde: Ciena es rentable y genera FCF, así que la espera no destruye capital por dilución. El costo es de oportunidad y de múltiplo: en un ciclo de digestión 2027–28 el múltiplo se comprimiría a 10–12x EBITDA y el precio podría caer 40–60% antes de recuperarse. Sobrevive, pero con un drawdown grande.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: 27.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 5000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1500000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 24.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1200000000.0
  - **buyback_shares**: 4500000.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 660000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 12.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 2500000.0
  - **dilucion_sbc**: 0.03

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
  - **motivo**: XBRL: coincide (1.671e+09 ≈ 1.671e+09)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.593e+08 ≈ 7.593e+08)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.012e+08 ≈ 3.012e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.446e+09 ≈ 2.446e+09)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central c6: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea