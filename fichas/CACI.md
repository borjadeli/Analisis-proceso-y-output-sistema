# CACI — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-10-22 · **Visto hasta:** None


## Tesis (resumen de la ficha)

CACI es contratista federal de EE.UU. (~$9,6B de ingresos en FY26) que vende tecnología de misión (inteligencia de señales, guerra electrónica, espacio y C5ISR, en parte productos propios) y servicios/software empresariales sobre todo al DoD y a la Comunidad de Inteligencia. Captura de valor: CACI no está en un cuello físico. Su ventaja es la habilitación de seguridad, la incumbencia en programas clasificados y la IP propia en SIGINT/EW, que da algo de margen extra frente a servicios commodity. Pero el cliente es un monopsonio (el gobierno de EE.UU.) que fija precios por contrato, con recompet

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: 4509924000.0
- **acciones**: 22211835.0
- **caja**: 279389000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 1456.1818, 'base': 969.7769, 'bear': 418.8068}, 'e_v': 953.6356, 'precio': 698.525, 'retorno_esperado': 0.0642, 'perdida_bear': -0.4004, 'horizonte': 5, 'exige_el_precio': 'rendir 12% a 5a pide ≤ $541.12; hoy $698.52 (retorno esperado 6%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2000000000.0
  - **multiplo_salida**: 15.0
  - **anios**: 5
  - **prob**: 0.25
  - **fcf_cumulative**: 5600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 3600000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1620000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: 5000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 3750000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1100000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 5
  - **prob**: 0.25
  - **fcf_cumulative**: 3800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 2300000000.0
  - **buyback_shares**: 3800000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si los ingresos de FY27 (10-K esperado ~
  - **afirmacion**: Si los ingresos de FY27 (10-K esperado ~ago-2027) son menores a $10,4B, por debajo del piso de la guía subida ($10,7B) y con crecimiento <9% frente a FY26, la tesis de compounder del ciclo de defensa queda dañada.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 10400000000.0
  - **fecha_limite**: 2027-08-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 541.1185
- **recorte**: 649.0284
- **salida**: 991.0529

### Factores de carga
- **ciclo_defensa**: 1.0
- **costo_de_capital**: 0.5
- **espacio_lanzamiento**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
CACI es contratista federal de EE.UU. (~$9,6B de ingresos en FY26) que vende tecnología de misión (inteligencia de señales, guerra electrónica, espacio y C5ISR, en parte productos propios) y servicios/software empresariales sobre todo al DoD y a la Comunidad de Inteligencia. Captura de valor: CACI no está en un cuello físico. Su ventaja es la habilitación de seguridad, la incumbencia en programas clasificados y la IP propia en SIGINT/EW, que da algo de margen extra frente a servicios commodity. Pero el cliente es un monopsonio (el gobierno de EE.UU.) que fija precios por contrato, con recompeticiones y presión de "eficiencia" sobre los contratistas de servicios. Es un compounder del gasto de defensa/inteligencia, con crecimiento por adquisiciones (ARKA anunciada) y apalancamiento moderado. No tiene una ventaja que capture valor por encima del ciclo presupuestario. El crecimiento del sector (presupuesto de defensa) no se traduce 1:1 en crecimiento de CACI: depende de ganar recompeticiones y de su mezcla tecnológica.


### Valuacion que exige el precio
A $695,27: market cap ≈$15,45B; EV ≈$19,96B según el pack (deuda LP $4,79B, caja $0,28B). Con FCF de FY27 ≥$900M (guía, C3), el FCF yield sobre el equity es ≈5,8%. EBITDA de FY27 estimado ≈$1,3B (margen ~12% sobre $10,8B), con lo que el EV/EBITDA forward queda ≈15x. Con un costo de capital del equity ~9–10%, el precio exige que el FCF crezca ~4% anual a perpetuidad. Lo cubre el crecimiento orgánico de alto dígito simple de los últimos años más las recompras, pero deja poco colchón si el múltiplo vuelve a ~12x (el que tenía el sector en 2025). No exige crecimiento heroico: exige que el ciclo de defensa no se dé vuelta y que el múltiplo no se comprima.


### Conviccion: 0.5


### Caja neta terminal: -2500000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos del 1T FY27 (cerrado el 30-sep-2026) de $2,47B, +8,2% interanual; book-to-bill de 2,0x con $4,8B en adjudicaciones; la empresa sube la guía de FY27
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000016058/000162828026066740/fy27-q1caci20261021ex991.htm
  - **cited_text**: Revenues of $2.5 billion, up 8.2% YoY ... Contract awards of $4.8 billion and book-to-bill of 2.0x  Raising fiscal year 2027 guidance for Revenue
  - **source_date**: 2026-10-21
  - **known_at**: 2026-10-21
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 2474.6
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Ingresos FY26 de $9,6B, +10,9% interanual; FCF de FY26 de $735,4M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000016058/000162828026053448/fy26-q4caci20260805ex991.htm
  - **cited_text**: Annual revenues of $9.6 billion, up 10.9% YoY
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 9567.779
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Guía de FCF para FY27 de al menos $900M (reafirmada en octubre)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/16058/000162828026053448/fy26-q4caci20260805ex991.htm
  - **cited_text**: Free cash flow, a non-GAAP measure2 · at least $900
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 900.0
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Guía de ingresos de FY27 subida a $10,7–10,9B; FCF de al menos $900M reafirmado
  - **tipo**: declaracion_empresa
  - **source_url**: https://seekingalpha.com/news/4656044-caci-outlines-fiscal-2027-revenue-of-10_7b-10_9b-while-reaffirming-at-least-900m-in-free-cash
  - **cited_text**: CACI raised revenue guidance to $10.7–$10.9 billion
  - **source_date**: 2026-10-21
  - **known_at**: 2026-10-21
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Backlog total de $34,0B (+0,3% interanual), de los cuales $6,2B están financiados (funded)
  - **tipo**: hecho
  - **source_url**: https://www.tradingview.com/news/tradingview:0112df0226f28:0-caci-international-2026-revenue-2-47b-eps-5-84-10-q-summary/
  - **cited_text**: Total backlog reached $34.0 billion, up 0.3% year over year, including $6.2 billion in funded backlog
  - **source_date**: 2026-10-22
  - **known_at**: 2026-10-22
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: El backlog incluye años de opción no ejercidos, así que el backlog total sobreestima los ingresos firmes
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000016058/000162828026066827/caci-20260930.htm
  - **cited_text**: The Company includes unexercised option years in its backlog
  - **source_date**: 2026-10-22
  - **known_at**: 2026-10-22
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Cierre de $626,76 el 30-nov-2026; rango de 52 semanas $434,70–$694,01
  - **tipo**: hecho
  - **source_url**: https://www.fool.com/quote/nyse/caci/
  - **cited_text**: Over the past 52 weeks, CACI International has traded between $434.70 and $694.01.
  - **source_date**: 2026-11-30
  - **known_at**: 2026-11-30
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: En la asamblea anual (oct-2026) la empresa destacó un acuerdo con ARKA dentro de su estrategia 'technology-first'
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/technology/articles/caci-highlights-strong-fy2026-32b-180314327.html
  - **cited_text**: CACI Highlights Strong FY2026, $32B Backlog and ARKA Deal at Annual Meeting
  - **source_date**: 2026-10-15
  - **known_at**: 2026-10-15
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Margen EBITDA del 1T FY27 de 13,3% ($328,8M)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000016058/000162828026066740/fy27-q1caci20261021ex991.htm
  - **cited_text**: EBITDA of $328.8 million and EBITDA margin of 13.3%
  - **source_date**: 2026-10-21
  - **known_at**: 2026-10-21
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3

### bull
- **tesis**: CACI es el contratista federal de mayor contenido tecnológico propio (SIGINT/EW, espacio, C5ISR) y está sobreponderado justo donde crece el presupuesto: espacio, guerra electrónica e inteligencia. Book-to-bill de 2,0x en el 1T FY27 y guía subida. El FCF pasa de $735M a ≥$900M, financia recompras y adquisiciones tecnológicas (ARKA) y desapalanca. Con ~7–8% de crecimiento de ingresos y margen subiendo a ~13%, el EBITDA llega a ~$2B en FY31 y el mercado paga ~15x a un nombre de producto/tecnología de defensa.
- **supuestos**:
  - Ingresos FY31 ≈$15,5B (≈7,5% CAGR desde $10,8B)
  - Margen EBITDA ≈13% por la mezcla tecnológica
  - Múltiplo de salida de 15x EBITDA
  - FCF acumulado de ~$5,6B; ~$3,6B en recompras y ~$2B de repago de deuda
- **contraste_con_calculadoras**: El bull exige ~7,5% CAGR de ingresos por 5 años, debajo del umbral de 20% de la tabla. Lo que exige de verdad es expansión de margen sostenida (fila margin_expand_5y, ~20%). La P(bull) de 0,25 está cerca de esa tasa base. Frente al precio: con FCF yield de 5,8%, el bull ofrece un retorno de ~12–14% anual, no una multiplicación.
- **evidencia**: []

### bear
- **tesis**: CACI es un integrador de servicios para un monopsonio y su múltiplo actual (~15x EBITDA, máximos históricos cerca de $694) descuenta un ciclo de defensa perfecto. El backlog total casi no creció (+0,3% interanual) y solo $6,2B de $34B están financiados. Ese backlog incluye opciones no ejercidas que el gobierno puede no ejercer. Una ola de eficiencia sobre servicios (al estilo DOGE), un continuing resolution largo o perder recompeticiones grandes llevan el crecimiento a ~0–2% y comprimen márgenes. El apalancamiento (~3,5x deuda neta/EBITDA tras las adquisiciones) amplifica el golpe y el múltiplo vuelve a ~10x.
- **supuestos**:
  - Ingresos FY31 ≈$10,5B (planos desde FY27)
  - Margen EBITDA ≈10,5% (presión de precios en recompeticiones)
  - Múltiplo de 10x EBITDA (rating de servicios gubernamentales en recorte)
  - FCF acumulado de ~$3,8B, mayormente a deuda y recompras
- **contraste_con_calculadoras**: El bear no es quiebra: la empresa genera caja y no tiene converts. La pérdida es de múltiplo, de ~15x a ~10x sobre un EBITDA de ~$1,1B, o sea EV ~$11B frente a ~$20B hoy. Aun con recompras, el equity por acción caería ~35–45% en 5 años. El rango de 52 semanas ($434,70 de mínimo) muestra que el mercado ya puso al nombre en ese régimen hace menos de un año.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 2T FY27: confirmación de la guía de ingresos ($10,7–10,9B) y de FCF (≥$900M)
  - **fecha_esperada**: 2027-01-22
  - **tipo**: earnings
- [1]:
  - **descripcion**: Asignaciones (appropriations) del presupuesto de defensa FY27 frente a un continuing resolution prolongado
  - **fecha_esperada**: 2027-02-28
  - **tipo**: regulatorio
- [2]:
  - **descripcion**: Cierre e integración de la adquisición de ARKA (tamaño y financiamiento a confirmar)
  - **fecha_esperada**: 2027-03-31
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: 10-K FY27: FCF real frente a la guía de ≥$900M y guía de FY28
  - **fecha_esperada**: 2027-08-15
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El precio pasó de $626,76 (30-nov-2026) a $695,27 (3-dic-2026), +11% en 3 días y en máximos históricos. El rango de 52 semanas $434,70–$694,01 implica un movimiento probablemente >30% en ≤12 meses. No pude atribuir ni el salto de diciembre ni la fecha del mínimo a un evento concreto (agoté las búsquedas).
    - **source_url**: https://www.fool.com/quote/nyse/caci/
    - **source_date**: 2026-11-30
    - **verification**: media_report
- [1]:
  - **tipo**: calidad_backlog
  - **severidad**: media
  - **cita**:
    - **claim**: El backlog incluye años de opción no ejercidos; solo $6,2B de $34B están financiados y el total creció 0,3% interanual.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000016058/000162828026066827/caci-20260930.htm
    - **source_date**: 2026-10-22
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: adquisicion_no_dimensionada
  - **severidad**: baja
  - **cita**:
    - **claim**: El acuerdo con ARKA se anunció en oct-2026; no verifiqué ni el precio ni la financiación, que podrían subir la deuda.
    - **source_url**: https://finance.yahoo.com/technology/articles/caci-highlights-strong-fy2026-32b-180314327.html
    - **source_date**: 2026-10-15
    - **verification**: media_report

### falsador
- **afirmacion**: Si los ingresos de FY27 (10-K esperado ~ago-2027) son menores a $10,4B, por debajo del piso de la guía subida ($10,7B) y con crecimiento <9% frente a FY26, la tesis de compounder del ciclo de defensa queda dañada.
- **fecha_limite**: 2027-08-31
- **que_lo_mataria**: Ingresos FY27 < $10,4B (crecimiento <8,7%), señal de pérdida de recompeticiones o recorte presupuestario en servicios
- **id**: F-CACI-REV-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento orgánico de ingresos de CACI en FY27 frente a la mediana de pares de servicios/tecnología de defensa (Leidos, SAIC, Booz Allen, Parsons)
  - **umbral**: CACI orgánico < mediana de pares − 2pp, o ingresos totales < $10,4B
  - **comparador**: Mediana del crecimiento orgánico reportado por los pares en su año fiscal comparable
  - **fuente_medicion**: 10-K de CACI (XBRL Revenues) y 10-K/earnings de los pares en sec.gov
  - **accion_si_dispara**: Despertar al PM; recortar la posición 50% y revisar el múltiplo de salida a 12x
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 10400000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: 10-K FY27 (~ago-2027): FCF ≥$900M e ingresos dentro de $10,7–10,9B, con lo que el desapalancamiento y las recompras pasan a ser visibles
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: Confirma una capacidad de FCF de ~$1B/año (≈6,5% del market cap) y sostiene el EPS creciendo dos dígitos vía recompras
- **independent_evidence**: Book-to-bill de 2,0x y $4,8B de adjudicaciones en el 1T (filing 8-K); tendencia del presupuesto de defensa hacia espacio, guerra electrónica e inteligencia (vía appropriations del Congreso)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: FCF positivo de ~$900M/año; no necesita capital externo para llegar al hito
- **stress_funding_gap**: Bajo estrés (shutdown o continuing resolution largo) el capital de trabajo se tensa, pero la línea de crédito revolvente y el FCF cubren. No hay gap de financiamiento; el riesgo es el apalancamiento si ARKA se financia con deuda
- **subsequent_capital_need**: Ninguno para operar; el M&A se financia con deuda y FCF
- **dilution_exposure**: Baja: dilución de ~0,6% en 12m por SBC, compensada por recompras; sin convertibles vigentes identificados
- **price_implied_requirements**: ~4% de crecimiento perpetuo del FCF con FCF yield de 5,8%; con un múltiplo forward de ~15x EBITDA cualquier desaceleración comprime el múltiplo. No exige un CAGR >20% (tasa base gr_sales_20_3y no aplica); el riesgo está en la reversión del múltiplo, no en el crecimiento
- **dependencia_politica_publica**: Total: ~100% de los ingresos es del gobierno federal de EE.UU. y depende de appropriations anuales; un cambio de prioridades (eficiencia sobre contratistas de servicios) es el riesgo político principal
- **critical_unverified_assumption**: Que el presupuesto de defensa/inteligencia siga creciendo en las áreas de CACI y que el backlog no financiado (opciones) se ejerza en su mayoría
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el costo es bajo: el negocio genera FCF entretanto y recompra acciones, así que la demora cuesta retorno (~6% de FCF yield) pero no capital. El riesgo real no es el atraso, es la compresión del múltiplo
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 15.0
  - **margen_terminal_pct**: 13.0
  - **anios**: 5
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 5600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 3600000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1620000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 12.0
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 5000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 3750000.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 10.5
  - **anios**: 5
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 2300000000.0
  - **buyback_shares**: 3800000.0
  - **dilucion_sbc**: 0.03

### factores_carga
- [0]:
  - **factor**: ciclo_defensa
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5
- [2]:
  - **factor**: espacio_lanzamiento
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento sostenible de FCF/ingresos (g)
- **metrica_obligatoria_bajo**: 0.04
- **metrica_obligatoria_alto**: 0.08
- **banda_inputs**:
  - **g_exigido**: 0.04
  - **g_sost_bajo**: 0.04
  - **g_sost_alto**: 0.08
- **precio_referencia**: 695.27
- **financing_gap**: None
- **permanent_loss_mechanism**: Que el gobierno de EE.UU. recorte de forma estructural el gasto en servicios contratados y CACI pierda recompeticiones grandes mientras arrastra ~$4,8B de deuda: el EBITDA se estanca y el múltiplo se recalibra a ~10x de forma permanente.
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
  - **motivo**: XBRL: coincide (2.475e+09 ≈ 2.475e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.568e+09 ≈ 9.568e+09)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea