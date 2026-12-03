# AVAV — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-09-10 · **Visto hasta:** None


## Tesis (resumen de la ficha)

AeroVironment (AVAV) fabrica UAS tácticos (Puma/Raven/JUMP 20), municiones merodeadoras (Switchblade 300/600) y, desde que compró BlueHalo (2025), también energía dirigida, contra-UAS, espacio/antenas y ciber. El cuello que le toca son las municiones merodeadoras y los drones tácticos ya aprobados como programa de registro del US Army: hay un presupuesto de drones del DoD que crece fuerte (FY27 ~US$70B según prensa) y AVAV tiene backlog financiado récord de US$1,5B (RPO XBRL US$1,458B). Captura de valor: no es un cuello exclusivo. Anduril, Teledyne FLIR, Kratos y una ola de proveedores baratos

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.05
- **deuda_neta**: 55053000.0
- **acciones**: 50820702.0
- **caja**: 675004000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 187.6803, 'base': 104.0998, 'bear': 37.0327}, 'e_v': 104.8748, 'precio': 109.03, 'retorno_esperado': -0.0129, 'perdida_bear': -0.6603, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $68.96; hoy $109.03 (retorno esperado -1%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 540000000.0
  - **multiplo_salida**: 18.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 350000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 390000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 220000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: -150000000.0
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

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue FY27 (año cerrado el 30-04
  - **afirmacion**: Si el revenue FY27 (año cerrado el 30-04-2027, reportado en el 10-K) es menor a US$2.000M, por debajo del piso de la guía de US$2.125B y casi plano contra FY26, la tesis de captura del presupuesto de drones cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 2000000000.0
  - **fecha_limite**: 2027-07-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 68.9569
- **recorte**: 83.253
- **salida**: 148.9867

### Factores de carga
- **ciclo_defensa**: 1.0
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
AeroVironment (AVAV) fabrica UAS tácticos (Puma/Raven/JUMP 20), municiones merodeadoras (Switchblade 300/600) y, desde que compró BlueHalo (2025), también energía dirigida, contra-UAS, espacio/antenas y ciber. El cuello que le toca son las municiones merodeadoras y los drones tácticos ya aprobados como programa de registro del US Army: hay un presupuesto de drones del DoD que crece fuerte (FY27 ~US$70B según prensa) y AVAV tiene backlog financiado récord de US$1,5B (RPO XBRL US$1,458B). Captura de valor: no es un cuello exclusivo. Anduril, Teledyne FLIR, Kratos y una ola de proveedores baratos tipo Ucrania compiten justo en el segmento que más crece, y en un mercado así de atomizado el que captura el valor es el comprador (DoD), con contratos firm-fixed-price. El crecimiento del sector NO equivale a crecimiento capturable: la guía FY27 es solo ~10% a/a (US$2,125–2,225B), mucho menos que el crecimiento del presupuesto de drones. Ya hubo una ruptura estructural: la Space Force canceló el contrato SCAR/BADGER (~US$1,7B), que era un pilar de la tesis de BlueHalo, y eso trajo deterioros de goodwill y una demanda colectiva. Explicación del precio: la acción pasó de >US$307 (enero 2026) a ~US$183 (fines de marzo, tras el SCAR), quedó −70% desde máximos a comienzos de noviembre y hoy cotiza a US$106,89. El tramo junio→diciembre 2026 no lo pude explicar del todo con fuentes (ver red flag brecha_informativa). La evidencia operativa más fresca es el Q1 FY27 (09-09-2026, 85 días). El Q2 FY27 sale el 08-12-2026, en 5 días: es un evento binario que este dossier no incorpora.


### Valuacion que exige el precio
EV de ~US$5,49B = 2,78x el revenue FY26 (~2,5x la guía FY27) y 11x el gross profit. Si en 3 años el múltiplo se normaliza a ~14x EBITDA (defensa mid-cap con crecimiento de un dígito alto), el precio exige ~US$390M de EBITDA terminal: revenue de ~US$2,6B (≈10% CAGR desde FY26, en línea con la guía) con margen EBITDA ~15%. O sea, el precio descuenta que la guía se cumple y el margen mejora en forma moderada, sin premio de "líder de drones". No exige hipercrecimiento, pero tampoco tiene margen de seguridad si la guía se rompe. El patrimonio del pack (US$575M) es de 2023 y está desactualizado; además, ~US$3,4B de goodwill+intangibles hacen que el ROIC sobre capital invertido sea bajo.


### Conviccion: 0.4


### Caja neta terminal: 80000000.0 · Dilucion esperada %: 0.05


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue FY2026 (cerrado el 30-04-2026) de US$1.976,8M, contra US$820,6M del año previo; el salto es mayormente inorgánico (BlueHalo).
  - **tipo**: hecho
  - **source_url**: https://www.avinc.com/2026/09/09/aerovironment-announces-fiscal-2027-first-quarter-results/
  - **cited_text**: XBRL companyfacts Revenues FY2026 1,976,845 (miles)
  - **source_date**: 2026-06-29
  - **known_at**: 2026-06-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1976.845
  - **escala**: M
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue del Q1 FY27 de US$480,5M, +6% a/a.
  - **tipo**: hecho
  - **source_url**: https://www.avinc.com/2026/09/09/aerovironment-announces-fiscal-2027-first-quarter-results/
  - **cited_text**: Revenue for the first quarter of fiscal 2027 was $480.5 million, an increase of 6%
  - **source_date**: 2026-09-09
  - **known_at**: 2026-09-10
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 480.49
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Pérdida operativa FY2026 de −US$311M, explicada por deterioros de goodwill ligados al SCAR (≈US$151M en el Q3 y ≈US$240M en total según prensa).
  - **tipo**: hecho
  - **source_url**: https://spacenews.com/space-force-officially-terminates-aerovironment-contract-for-satellite-control-antennas/
  - **cited_text**: XBRL OperatingIncomeLoss FY2026 -310,995 (miles)
  - **source_date**: 2026-06-29
  - **known_at**: 2026-06-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -310.995
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Flujo operativo FY2026 de −US$78,4M; en el Q1 FY27 fue +US$13,5M, con capex del trimestre de US$44M.
  - **tipo**: hecho
  - **source_url**: https://www.avinc.com/2026/09/09/aerovironment-announces-fiscal-2027-first-quarter-results/
  - **cited_text**: XBRL NetCashProvidedByUsedInOperatingActivities FY2026 -78,404
  - **source_date**: 2026-06-29
  - **known_at**: 2026-06-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: -78.404
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja de US$278,4M al cierre del Q1 FY27; con inversiones, la liquidez llega a ~US$675M contra deuda de largo plazo de US$730M (casi toda la convertible 2030).
  - **tipo**: hecho
  - **source_url**: https://www.avinc.com/2026/09/09/aerovironment-announces-fiscal-2027-first-quarter-results/
  - **cited_text**: XBRL CashAndCashEquivalents 278,390 (miles) al 01-08-2026
  - **source_date**: 2026-09-10
  - **known_at**: 2026-09-10
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 278.39
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Backlog financiado récord de US$1,5B (+37% a/a) y book-to-bill de 1,4 en el Q1 FY27.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investor.avinc.com/news-releases/news-release-details/aerovironment-announces-fiscal-2027-first-quarter-results
  - **cited_text**: Record funded backlog of $1.5 billion, up 37% year-over-year
  - **source_date**: 2026-09-09
  - **known_at**: 2026-09-10
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: La empresa reafirmó la guía de revenue FY27 en US$2,125–2,225B (~10% a/a en el punto medio).
  - **tipo**: declaracion_empresa
  - **source_url**: https://in.investing.com/news/stock-market-news/aerovironment-q1-fy27-slides-record-backlog-directed-energy-wins-93CH-5587323
  - **cited_text**: reaffirmed revenue guidance of $2.125 billion to $2.225 billion, representing 10% year-over-year growth at the midpoint
  - **source_date**: 2026-09-09
  - **known_at**: 2026-09-10
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La US Space Force terminó formalmente el contrato SCAR/BADGER (~US$1,7B) que venía con BlueHalo.
  - **tipo**: hecho
  - **source_url**: https://spacenews.com/space-force-officially-terminates-aerovironment-contract-for-satellite-control-antennas/
  - **cited_text**: The U.S. Space Force has formally terminated an estimated $1.7 billion contract with defense technology firm AeroVironment
  - **source_date**: 2026-03-11
  - **known_at**: 2026-03-11
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Hay una demanda colectiva por valores que alega declaraciones engañosas sobre el SCAR.
  - **tipo**: hecho
  - **source_url**: https://www.tipranks.com/news/class-action/aerovironment-faces-federal-securities-lawsuit-over-alleged-misrepresentations-about-1-7-billion-space-force-contract
  - **cited_text**: Space Force's SCAR program was secure, expanding, and on track, even as the Space Force was reconsidering its acquisition strategy
  - **source_date**: 2026-06-10
  - **known_at**: 2026-06-10
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Convertible senior notes 0% con vencimiento 2030: oferta ampliada a US$650M en junio de 2025, junto con una emisión de acciones comunes.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1368622/000110465925064956/tm2519048d10_fwp.htm
  - **cited_text**: $650,000,000 0% Convertible Senior Notes due 2030
  - **source_date**: 2025-07-01
  - **known_at**: 2025-07-01
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: La acción quedó −70% desde máximos tras la cancelación del SCAR; la prensa marca un presupuesto de drones del DoD de ~US$70B para FY2027.
  - **tipo**: hecho
  - **source_url**: https://www.fool.com/investing/2026/11/02/aerovironment-is-down-70-from-its-high-while-drone/
  - **cited_text**: AeroVironment stock has plummeted 70% after the U.S. Space Force canceled a $1.7 billion contract
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Resultados del Q2 FY27 (trimestre cerrado el 31-10-2026) se publican el 08-12-2026 después del cierre.
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/aerovironment-inc-announce-second-quarter-190000094.html
  - **cited_text**: will report its financial results for the second quarter fiscal year 2027, which ended October 31, 2026, after the market closes on Tuesday, December 8
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C5

### bull
- **tesis**: El presupuesto de drones/municiones merodeadoras y de contra-UAS del DoD se expande en forma estructural (FY27 ~US$70B) y AVAV, con programas de registro (Switchblade, Puma) y backlog financiado récord de US$1,5B, crece ~15% anual hacia FY29. Las sinergias de BlueHalo (energía dirigida, contra-UAS) y la nueva capacidad (capex) sostienen un margen EBITDA de ~18%. Con la limpieza del SCAR ya en el precio, el múltiplo se re-rata a ~18x EBITDA.
- **supuestos**:
  - Revenue FY29 ~US$3,0B (≈15% CAGR desde US$1,98B)
  - Margen EBITDA 18% → ~US$540M
  - Múltiplo de salida 18x EBITDA (peer de defensa con crecimiento de dos dígitos)
  - FCF acumulado +US$350M en 3 años; la convertible 2030 sigue sin convertir (fuera del dinero)
- **contraste_con_calculadoras**: El EV implícito de ~US$9,7B más que duplica el EV actual de US$5,49B. Exige superar la guía (+10%) y expandir margen, algo que según la tasa base (margin_expand_5y, ~20%) se sostiene poco. La backlog_coverage del pack es de 0,74x: el backlog todavía no cubre un año de ventas a ese ritmo.
- **evidencia**: []

### bear
- **tesis**: El cuello de los drones tácticos no es capturable: Anduril y proveedores baratos/attritables comoditizan las municiones merodeadoras, y el DoD presiona con contratos firm-fixed-price. BlueHalo resultó una compra cara: ya perdió el SCAR y le quedan ~US$3,4B de goodwill/intangibles con riesgo de más deterioros. El crecimiento orgánico es de un dígito (Q1 +6%) pese a un presupuesto que explota, señal de pérdida de participación. Los márgenes se quedan ~10%, el múltiplo comprime a 10x y la gerencia pierde credibilidad (demanda colectiva).
- **supuestos**:
  - Revenue FY29 ~US$2,2B (plano contra la guía FY27)
  - Margen EBITDA 10% → ~US$220M
  - Múltiplo de salida 10x EBITDA
  - FCF acumulado −US$150M (capex de capacidad sin retorno, working capital)
  - Sin emisión de capital: la liquidez de US$675M alcanza, pero la convertible de 2030 (~US$730M en libros) obliga a refinanciar
- **contraste_con_calculadoras**: EV terminal de ~US$2,2B menos deuda neta ≈ US$40/acción: −60% contra US$106,89. La quema FY26 (CFO −US$78M, capex US$62,5M) y la deuda neta casi nula (liquidez US$675M vs deuda US$730M) muestran que el colchón no es un cash-box: en el bear el balance no protege.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q2 FY27: revenue vs guía, márgenes, book-to-bill, ¿reafirman la guía de US$2,125–2,225B?
  - **fecha_esperada**: 2026-12-08
  - **tipo**: earnings
- [1]:
  - **descripcion**: Apropiaciones de defensa FY27: monto efectivo de UAS/municiones merodeadoras/contra-UAS que se asigna a programas de AVAV
  - **fecha_esperada**: 2027-03-31
  - **tipo**: regulatorio
- [2]:
  - **descripcion**: Licitación de seguimiento del SCAR/antenas con el BADGER rediseñado
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [3]:
  - **descripcion**: 10-K FY27: revenue anual y posibles deterioros adicionales de goodwill
  - **fecha_esperada**: 2027-06-30
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: deterioro_goodwill_adquisicion
  - **severidad**: alta
  - **cita**:
    - **claim**: Cancelación del SCAR (~US$1,7B) y deterioros de goodwill de BlueHalo; quedan ~US$2,49B de goodwill + US$0,89B de intangibles
    - **source_url**: https://spacenews.com/space-force-officially-terminates-aerovironment-contract-for-satellite-control-antennas/
    - **source_date**: 2026-03-11
    - **verification**: media_report
- [1]:
  - **tipo**: litigio_valores
  - **severidad**: media
  - **cita**:
    - **claim**: Demanda colectiva por presuntas declaraciones engañosas sobre el SCAR
    - **source_url**: https://www.tipranks.com/news/class-action/aerovironment-faces-federal-securities-lawsuit-over-alleged-misrepresentations-about-1-7-billion-space-force-contract
    - **source_date**: 2026-06-10
    - **verification**: media_report
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La caída de ~US$183 (marzo) a ~US$107 (diciembre) es >30% en 6 meses y no pude atribuirla a un hecho puntual posterior al Q1 FY27 (que superó estimaciones); posibles causas: guía de solo +10%, rotación sectorial, litigio. Sin confirmar.
    - **source_url**: https://simplywall.st/stocks/us/capital-goods/nasdaq-avav/aerovironment/news/aerovironment-is-down-51-even-though-sales-rose
    - **source_date**: 2026-10-29
    - **verification**: hypothesis
- [3]:
  - **tipo**: balance_desactualizado_pack
  - **severidad**: baja
  - **cita**:
    - **claim**: El stockholders_equity del pack es de 2023 (pre-BlueHalo); flag_balance_desactualizado=1
    - **source_url**: https://www.avinc.com/2026/09/09/aerovironment-announces-fiscal-2027-first-quarter-results/
    - **source_date**: 2026-09-09
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si el revenue FY27 (año cerrado el 30-04-2027, reportado en el 10-K) es menor a US$2.000M, por debajo del piso de la guía de US$2.125B y casi plano contra FY26, la tesis de captura del presupuesto de drones cae.
- **fecha_limite**: 2027-07-15
- **que_lo_mataria**: Revenue FY27 < US$2,0B mientras el gasto del DoD en UAS/contra-UAS crece >20%: confirma pérdida de participación y que el cuello lo capturan otros.
- **id**: F-AVAV-REV-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento orgánico de revenue de AVAV en FY27 vs crecimiento del presupuesto de UAS/municiones merodeadoras/contra-UAS del DoD
  - **umbral**: crecimiento de AVAV < la mitad del crecimiento del presupuesto relevante
  - **comparador**: Líneas de UAS/contra-UAS de las apropiaciones de defensa FY27 (DoD budget justification) y crecimiento de Kratos (KTOS) como peer cotizado
  - **fuente_medicion**: 10-K FY27 de AVAV (sec.gov, XBRL Revenues); documentos del presupuesto del DoD (comptroller.defense.gov); 10-K de KTOS
  - **accion_si_dispara**: Despertar al PM: recortar 50% y revisar si el cuello es capturable por AVAV
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 2000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el revenue FY27 cumpla la guía (≥US$2,125B) con margen operativo GAAP positivo y FCF positivo, verificable en el 10-K FY27
- **months_to_inflection**: 7
- **fundamental_impact_if_successful**: Confirma ~10% de crecimiento con la base de BlueHalo estabilizada y FCF positivo; sostiene un EV de ~US$5,5–6B y abre el re-rating si las apropiaciones de drones se traducen en contratos
- **independent_evidence**: Presupuesto de drones del DoD FY27 en fuerte alza (prensa), backlog financiado récord de US$1,5B y RPO XBRL de US$1,46B; Q1 FY27 por encima del consenso
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Cubierta: liquidez de US$675M (caja+inversiones), runway del pack 57 meses (44 en estrés), CFO del Q1 positivo; no necesita capital nuevo para llegar al hito
- **stress_funding_gap**: Bajo estrés (FCF −US$150M) la liquidez alcanza hasta 2029; la convertible de 2030 (~US$730M en libros) es el muro de refinanciación
- **subsequent_capital_need**: Refinanciar la convertible 2030 (≈US$650–750M) si queda fuera del dinero (conversión muy por encima del precio actual)
- **dilution_exposure**: Baja en el corto plazo: 1,8% a 12m por SBC; la convertible está muy fuera del dinero y una emisión solo haría falta en el bear para refinanciar
- **price_implied_requirements**: Requiere ~10% CAGR por 3 años con margen EBITDA ~15% (≈US$390M). Que el revenue sostenga ≥20% CAGR por 3 años solo lo logra ~22% de las empresas (gr_sales_20_3y); el precio exige menos que eso, pero también una expansión de margen que según margin_expand_5y (~20%) se sostiene poco
- **dependencia_politica_publica**: Alta: casi todo el revenue es DoD/FMS. Las apropiaciones de drones son ley anual (obligado al apropiarse), pero cambios de estrategia de adquisición (como en el SCAR) pueden revertir programas
- **critical_unverified_assumption**: Que AVAV capture una parte proporcional del aumento de presupuesto de drones/contra-UAS frente a Anduril y proveedores attritables, en lugar de ser desplazada
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, la liquidez (US$675M) cubre el bache y no hay dilución forzada; pero el retorno se diluye en el tiempo y el atraso empuja el desafío de margen contra el vencimiento de la convertible 2030, con riesgo de refinanciar caro. Pérdida de costo de oportunidad, no de capital, salvo que el atraso venga con más deterioros
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 540000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 18.0
  - **margen_terminal_pct**: 18.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 350000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 390000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 15.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 220000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 10.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: ciclo_defensa
  - **intensidad**: 1.0
- [1]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento_revenue_sostenible
- **metrica_obligatoria_bajo**: 0.06
- **metrica_obligatoria_alto**: 0.15
- **banda_inputs**:
  - **g_exigido**: 0.1
  - **g_sost_bajo**: 0.06
  - **g_sost_alto**: 0.15
- **precio_referencia**: 106.89
- **financing_gap**: None
- **permanent_loss_mechanism**: Que el DoD compre a competidores más baratos/attritables (pérdida de los programas Switchblade/Puma) y que los ~US$3,4B de goodwill/intangibles de BlueHalo resulten irrecuperables, dejando márgenes de un dígito y refinanciación de la convertible 2030 en malas condiciones.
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
  - **motivo**: XBRL: coincide (1.977e+09 ≈ 1.977e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.805e+08 ≈ 4.805e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-3.11e+08 ≈ -3.11e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-7.84e+07 ≈ -7.84e+07)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.784e+08 ≈ 2.784e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea