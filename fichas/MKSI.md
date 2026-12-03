# MKSI — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Subsistemas WFE (RF power, vacío, flujo, válvulas, piezas) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-27 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

MKS (ex MKS Instruments) vende subsistemas críticos para equipos de semiconductores: vacío, medición de presión y caudal, entrega de gases reactivos, potencia RF/DC y fotónica. A eso suma láseres y equipos para electrónica y PCB/packaging, y la química de recubrimiento de Atotech, que es un consumible con ingreso recurrente. El cuello existe, pero MKS no captura todo su valor. Le vende a OEMs concentrados (AMAT, LRCX, TEL), que tienen poder de negociación, y compite con AEIS en RF power y con UCTT/ICHR en gas delivery y piezas. Su ventaja es la amplitud del portafolio, ser proveedor calificado

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 1640024000.0
- **acciones**: 67620475.0
- **caja**: 736976000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 459.9918, 'base': 276.1274, 'bear': 92.7777}, 'e_v': 267.0886, 'precio': 225.27, 'retorno_esperado': 0.0584, 'perdida_bear': -0.5881, 'horizonte': 3, 'exige_el_precio': 'rendir 12% a 3a pide ≤ $190.11; hoy $225.27 (retorno esperado 6%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 4200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1300000000.0
  - **distributions**: 1000000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1800000000.0
  - **multiplo_salida**: 11.0
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 3200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1300000000.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 2500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 900000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 800000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 1500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02

### Falsadores (ficha)
- [0]:
  - **id**: La tesis de que el EBITDA de pico es en 
  - **afirmacion**: La tesis de que el EBITDA de pico es en gran parte estructural cae si el revenue trimestral reportado en el 10-Q del 3T27 es menor a US$1.100M (una caída de ~22% desde el 3T26), lo que indicaría que fue pico cíclico y no un escalón.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1100000000.0
  - **fecha_limite**: 2027-11-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 190.1084
- **recorte**: 212.0235
- **salida**: 365.1563

### Factores de carga
- **cadena_semis**: 1.0
- **ai_datacenter_capex**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-27


### Negocio y posicion en el cuello
MKS (ex MKS Instruments) vende subsistemas críticos para equipos de semiconductores: vacío, medición de presión y caudal, entrega de gases reactivos, potencia RF/DC y fotónica. A eso suma láseres y equipos para electrónica y PCB/packaging, y la química de recubrimiento de Atotech, que es un consumible con ingreso recurrente. El cuello existe, pero MKS no captura todo su valor. Le vende a OEMs concentrados (AMAT, LRCX, TEL), que tienen poder de negociación, y compite con AEIS en RF power y con UCTT/ICHR en gas delivery y piezas. Su ventaja es la amplitud del portafolio, ser proveedor calificado dentro de herramientas que ya se están instalando (cambiar de proveedor cuesta mucho) y la parte de consumibles químicos, que amortigua el ciclo. Lo que captura MKS es una participación del gasto en WFE y en packaging avanzado para IA, no una renta monopólica. Al 3T26 crece fuerte: 43% interanual, semis +54%, con margen operativo en máximos de 8 años. Hay que separar dos cosas: la parte cíclica del sector y la parte que MKS captura de forma estructural, que sale del aumento de contenido por herramienta (gas reactivo y vacío en GAA/HBM) y del packaging.


### Valuacion que exige el precio
Market cap de US$12,8B (pack). Sumando la convertible de US$1,4B, que está in-the-money y es casi equity, y la deuda neta restante, el EV ronda US$16B. El run-rate del 4T26 (revenue ~US$6B anualizado; EBITDA ajustado del 3T26 de US$434M, ~US$1,8–1,9B anualizado) da cerca de 8,5x EV/EBITDA y unas 9–10x sobre el EPS ajustado anualizado de la guía (US$5,00 x 4). Si se toma el FY2025 (revenue US$3,93B, operating income GAAP US$528M), el múltiplo es mucho más alto. Conclusión: el precio NO exige más crecimiento. Exige que el EBITDA del pico cíclico actual no caiga más de ~25–30% en la próxima baja de WFE/packaging. Si vuelve a los niveles de 2024–25 (~US$0,9–1,0B de EBITDA), con 9–10x el EV justo sería ~US$9B y el equity ~US$5,5–6B, o sea ~US$80–90 por acción contra US$189,55.


### Conviccion: 0.5


### Caja neta terminal: -800000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue récord del 3T26 de US$1.413M, por encima del techo de la guía.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
  - **cited_text**: Record revenue of $1,413 million, above the high end of guidance
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1413.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Guía del 4T26: revenue de US$1.490M ± US$40M y margen bruto de 47,5% ± 1,0%.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
  - **cited_text**: Revenue of $1,490 million, plus or minus $40 million • Gross margin of 47.5%, plus or minus 1.0%
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 1490.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Las convertibles se pueden convertir durante el 4T26 porque la acción cumplió la condición de precio. Al 30/9/26 estaban clasificadas como deuda de corto plazo.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
  - **cited_text**: the convertible senior notes are convertible, in whole or in part, at the option of the noteholders at any time during the fourth quarter of 2026
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: En noviembre de 2026 prepagó voluntariamente US$100M del term loan B en USD; ya había hecho prepagos iguales en mayo y en agosto de 2026.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
  - **cited_text**: In November 2026, the Company made a voluntary principal prepayment of $100 million on its USD term loan B.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 100.0
  - **escala**: M
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Al 30/6/26 la deuda incluía US$1.500M de term loan garantizado, US$1.400M de convertibles y €1.000M de senior notes, más un revolver de hasta US$1.000M.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investor.mks.com/news-releases/news-release-details/mks-inc-reports-second-quarter-2026-financial-results
  - **cited_text**: $1.5 billion of secured term loan principal outstanding, $1.4 billion of convertible senior notes outstanding, €1.0 billion of senior notes outstanding
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Convertibles al 1,25% con vencimiento 2030 por US$1.400M; precio de conversión de unos US$154,32 (6,4799 acciones por cada US$1.000).
  - **tipo**: hecho
  - **source_url**: https://investor.mks.com/news-releases/news-release-details/mks-instruments-announces-closing-private-offering-14-billion
  - **cited_text**: equivalent to an initial conversion price of approximately $154.32 per share
  - **source_date**: 2024-05-16
  - **known_at**: 2024-05-16
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 154.32
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: El capped call de las convertibles tiene un cap inicial de US$237,42 por acción.
  - **tipo**: hecho
  - **source_url**: https://investor.mks.com/node/22606/pdf
  - **cited_text**: The cap price of the capped call transactions is initially $237.42 per share of MKS common stock
  - **source_date**: 2024-05-13
  - **known_at**: 2024-05-13
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 237.42
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Revenue de semiconductores del 3T26: US$638M, +15% contra el trimestre anterior y +54% interanual. Electrónica y packaging: US$415M, +43% interanual.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.benzinga.com/news/26/11/62924819/mks-instruments-q3-2026-earnings-call-transcript
  - **cited_text**: Third quarter semiconductor revenue was 638 million, up 15% sequentially and 54% year over year.
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 638.0
  - **escala**: M
  - **periodo**: Q
- [8]:
  - **claim_id**: C9
  - **contenido**: Margen operativo (non-GAAP) del 3T26 de 27,8%, unos 700 pb arriba interanual. El operating income GAAP del XBRL es US$326M.
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/mks-mksi-q3-2026-earnings-213241704.html
  - **cited_text**: operating margin improving approximately 700-basis-point year-over-year to 27.8%
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: Q
- [9]:
  - **claim_id**: C10
  - **contenido**: Anunció un programa de recompra de acciones por US$500M junto con los resultados del 3T26.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9172782/mks-instruments-mksi-reports-strong-q3-results-announces-500m-buyback-program
  - **cited_text**: unveiled a $500 million share repurchase plan
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 500.0
  - **escala**: M
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: La guía de EPS ajustado del 4T26 tiene punto medio en US$5,00, contra un consenso de US$3,04; la acción subió 9% tras el reporte.
  - **tipo**: declaracion_empresa
  - **source_url**: https://ng.investing.com/news/stock-market-news/mks-instruments-soars-9-on-semiconductor-strength-q4-guidance-93CH-2784247
  - **cited_text**: midpoint of $5.00 that is substantially above the analyst consensus of $3.04
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 5.0
  - **escala**: 
  - **periodo**: Q
- [11]:
  - **claim_id**: C12
  - **contenido**: Leverage neto aproximado: deuda bruta de unos US$3,9B (TLB ~US$1,3B post-noviembre + €1B en notas + US$1,4B convertibles) contra caja de US$511M. El long_term_debt del pack (US$2.377M) no incluye la convertible, que está reclasificada a corto plazo.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
  - **cited_text**: were classified as short-term debt, net of issuances costs, at September 30, 2026
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: cash
  - **valor_num**: 511.0
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- C1
- C2
- C3

### bull
- **tesis**: El ciclo de IA (GAA, HBM, packaging avanzado y PCB de alta densidad para servidores) le sube a MKS el contenido por herramienta y el volumen de químicos de Atotech de forma estructural. El EBITDA se sostiene arriba de US$2B hasta 2029, el desapalancamiento (prepagos de TLB) más la recompra de US$500M concentran el valor en el accionista, y el múltiplo se re-rata a 12–13x por la mezcla de consumibles.
- **supuestos**:
  - Revenue 2029 de ~US$7,0–7,5B (CAGR de ~10–12% desde un 2026 de ~US$5,2B estimado)
  - Margen EBITDA ajustado de ~33–35% (2029: EBITDA ~US$2,5B)
  - Múltiplo de salida de 13x EBITDA, en línea con semicap de alta calidad en mitad de ciclo
  - Sin una baja de WFE mayor al 15% en el período
- **contraste_con_calculadoras**: El pack da un FCF yield de 3,88% sobre datos de 2025. Para el bull, el FCF tiene que llegar a ~US$1,4B/año (~11% sobre el market cap actual), lo que implica sostener el run-rate del 4T26 durante 3 años. Eso es más exigente que lo que pide el precio: el precio solo pide que el EBITDA aguante ~US$1,5B.
- **evidencia**: []

### bear
- **tesis**: El 3T26/4T26 es un pico cíclico: el revenue creció 43% interanual en una industria que históricamente cae 20–40% en las bajas. Sumando la convertible, MKS tiene ~US$3,9B de deuda bruta, y al semicap se le paga múltiplo de pico justo antes de la baja. Si el capex de memoria/IA se normaliza en 2027–28, el revenue vuelve a ~US$4B y el EBITDA a ~US$0,9B. Además, la conversión de las notas (in-the-money, con cobertura solo hasta US$237) y el leverage comprimen el valor por acción. Los OEMs se quedan con la parte del cuello que se puede capturar y AEIS/ICHR compiten por precio.
- **supuestos**:
  - Baja de WFE/electrónica de ~25–30% desde el pico en 2027–28
  - Revenue 2029 de ~US$4,2B y margen EBITDA de ~22% (EBITDA ~US$0,9B)
  - Múltiplo de 9x EBITDA de trough
  - La convertible se liquida con caja/acciones al vencer en 2030; el TLB se repaga parcialmente con FCF
- **contraste_con_calculadoras**: El burden del precio actual (~8,5x el EBITDA de run-rate de pico) es bajo solo si ese EBITDA es sostenible. Medido contra el EBITDA a mitad de ciclo (~US$1,2B), el EV de ~US$16B equivale a ~13x, que es caro para un subsistema cíclico.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del 4T26 y guía del 1T27 (confirmar los US$1.490M y si la guía sigue arriba de US$1,4B)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Liquidación o conversión de las notas convertibles 2030 (convertibles a opción del tenedor en el 4T26) y método de liquidación
  - **fecha_esperada**: 2027-02-28
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Ejecución de la recompra de US$500M y más prepagos del TLB
  - **fecha_esperada**: 2027-06-30
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: Actualización de pronósticos de WFE 2027 por SEMI y por los OEMs (AMAT/LRCX)
  - **fecha_esperada**: 2027-01-31
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Me quedé sin búsquedas antes de reconstruir la trayectoria del precio de los últimos 6 meses. Sé que la acción ya estaba cerca de máximos en febrero de 2026, que subió 9% tras el 3T26 y que cotizaba a ~US$195 el 4/11. No puedo confirmar ni explicar un movimiento mayor al 30% en 6 meses.
    - **source_url**: https://ng.investing.com/news/stock-market-news/mks-instruments-soars-9-on-semiconductor-strength-q4-guidance-93CH-2784247
    - **source_date**: 2026-11-04
    - **verification**: media_report
- [1]:
  - **tipo**: apalancamiento_y_convertible_itm
  - **severidad**: media
  - **cita**:
    - **claim**: Las convertibles por US$1,4B están clasificadas como deuda de corto plazo y se pueden convertir en el 4T26; con conversión a US$154,32, son dilutivas por encima del cap del capped call (US$237,42).
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: pico_ciclico
  - **severidad**: alta
  - **cita**:
    - **claim**: Revenue +43% interanual y margen operativo en máximos de 8 años: los resultados son de pico de ciclo de semicap.
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/mks-mksi-q3-2026-earnings-213241704.html
    - **source_date**: 2026-11-04
    - **verification**: media_report
- [3]:
  - **tipo**: brecha_datos_pack
  - **severidad**: baja
  - **cita**:
    - **claim**: El cash_used_ops_q del pack es del 1T26 (US$53M); no tengo el flujo de caja operativo del 3T26, así que el FCF de run-rate es una estimación.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001049502/000119312526447410/mksi-ex99_1.htm
    - **source_date**: 2026-11-04
    - **verification**: analyst_prior

### falsador
- **afirmacion**: La tesis de que el EBITDA de pico es en gran parte estructural cae si el revenue trimestral reportado en el 10-Q del 3T27 es menor a US$1.100M (una caída de ~22% desde el 3T26), lo que indicaría que fue pico cíclico y no un escalón.
- **fecha_limite**: 2027-11-15
- **que_lo_mataria**: revenue_q del 3T27 < US$1.100M en el 10-Q
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Variación interanual del revenue de semiconductores de AEIS (comparable directo en RF power) y del WFE global reportado por SEMI
  - **umbral**: Revenue de MKS en el 3T27 menor a -15% interanual mientras el revenue semi de AEIS o el WFE de SEMI crece o cae menos de 5%
  - **comparador**: AEIS (10-Q del 3T27) y SEMI Worldwide Semiconductor Equipment Market Statistics
  - **fuente_medicion**: 10-Q de AEIS en sec.gov y comunicado trimestral de SEMI WWSEMS
  - **accion_si_dispara**: Si MKS cae y los pares no: pérdida de cuota → SALIDA. Si cae todo el sector: baja cíclica → recorte de 50% y revisión del múltiplo
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1100000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Que el 1S27 sostenga un revenue trimestral ≥US$1,4B con margen bruto ≥47%, junto con la resolución de la convertible (liquidación neta) y la ejecución de la recompra.
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Confirma un EBITDA de ~US$1,8–1,9B/año y un FCF de ~US$1,2B+, y permite bajar la deuda neta a menos de 1,5x EBITDA hacia fines de 2027.
- **independent_evidence**: El crecimiento de semis (+54% interanual) coincide con un ciclo de WFE impulsado por IA/HBM. Los comparables AEIS/ICHR no fueron verificados en este dossier porque se agotaron las búsquedas.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciada: es generadora de caja (operating income GAAP de US$326M en el 3T26), tiene caja de US$511M y un revolver de hasta US$1B. El hito no requiere capital externo.
- **stress_funding_gap**: En una baja de 30%, el FCF sigue positivo (~US$0,4–0,6B). El riesgo es la convertible de US$1,4B (2030) y el TLB: se refinanciarían o se diluiría si la acción cae por debajo de la conversión.
- **subsequent_capital_need**: Ninguno para operar. Refinanciar los US$1,4B de convertibles 2030 y el TLB es rutina si se mantiene el grado de leverage.
- **dilution_exposure**: Baja por SBC (0,67% en 12 meses según el pack). Con la convertible in-the-money hay ~9,07M de acciones potenciales; el capped call las neutraliza hasta US$237,42, y la dilución neta es ~2–4% por encima del cap.
- **price_implied_requirements**: El precio exige mantener un EBITDA de ~US$1,5B a lo largo del ciclo (~8,5x el run-rate de pico, ~13x el de mitad de ciclo). No exige CAGR alto, pero sí que la baja sea menor al 25%. Tasa base: la expansión de margen sostenida 5 años se da en ~20% de los casos, porque domina la reversión.
- **dependencia_politica_publica**: Baja en forma directa. Indirecta: controles de exportación a China (EE.UU.) sobre el WFE y aranceles. No depende de subsidios.
- **critical_unverified_assumption**: Que la mayor parte del salto de 2026 sea estructural (contenido por herramienta en GAA/HBM/packaging) y no cíclico.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el negocio sigue generando caja, el desapalancamiento continúa y el retorno se demora pero no se destruye. El riesgo real no es el atraso: es comprar en el pico del ciclo, lo que puede significar un drawdown de 40–50% en el medio.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 34.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 4200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1300000000.0
  - **distributions**: 1000000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 11.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1300000000.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 2500000.0
  - **dilucion_sbc**: 0.02
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 900000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 22.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 800000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 1500000.0
  - **dilucion_sbc**: 0.02

### factores_carga
- [0]:
  - **factor**: cadena_semis
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5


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
  - **motivo**: XBRL: coincide (1.413e+09 ≈ 1.413e+09)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **motivo**: XBRL: coincide (5.11e+08 ≈ 5.11e+08)

### Flags de supervivencia


### Motivos / notas
- central C2: fuente NO primaria (company_statement) — no es un hecho verificado
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea