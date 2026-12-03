# STRL — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Construcción y EPC de datacenters · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-10-29 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Sterling Infrastructure (STRL) es contratista de obra civil y obra especializada. Su segmento E-Infrastructure (preparación de terreno, movimiento de suelo, servicios y, desde la compra de CEC, obra eléctrica) hace los primeros trabajos en campus de datacenters y fábricas de semiconductores. Los otros dos segmentos son Transportation y Building Solutions (residencial). Captura de valor: STRL no tiene la escasez de fondo del sector, que está en la energía, los equipos eléctricos y el enfriamiento (ahí se paran FIX, EME y los proveedores de equipos). Su ventaja es la velocidad y el alcance integ

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: -121810000.0
- **acciones**: 30502537.0
- **caja**: 216937000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 695.0192, 'base': 334.0029, 'bear': 121.5321}, 'e_v': 360.5157, 'precio': 336.74, 'retorno_esperado': 0.023, 'perdida_bear': -0.6391, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $237.04; hoy $336.74 (retorno esperado 2%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1600000000.0
  - **multiplo_salida**: 11.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 2300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 800000000.0
  - **buyback_shares**: 2000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1000000000.0
  - **multiplo_salida**: 8.5
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 1600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 2000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 420000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 1500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si el RPO (backlog firmado) informado en
  - **afirmacion**: Si el RPO (backlog firmado) informado en el 10-Q del Q2-2027 es menor a $3,5B, la tesis de durabilidad de la demanda de E-Infrastructure cae: confirmaría que el book-to-burn <1x del Q3-26 era el inicio de una contracción y no ruido.
  - **metrica**: rpo
  - **operador**: <
  - **umbral**: 3500000000.0
  - **fecha_limite**: 2027-08-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 237.0449
- **recorte**: 286.189
- **salida**: 551.7286

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
Sterling Infrastructure (STRL) es contratista de obra civil y obra especializada. Su segmento E-Infrastructure (preparación de terreno, movimiento de suelo, servicios y, desde la compra de CEC, obra eléctrica) hace los primeros trabajos en campus de datacenters y fábricas de semiconductores. Los otros dos segmentos son Transportation y Building Solutions (residencial). Captura de valor: STRL no tiene la escasez de fondo del sector, que está en la energía, los equipos eléctricos y el enfriamiento (ahí se paran FIX, EME y los proveedores de equipos). Su ventaja es la velocidad y el alcance integrado (terreno + eléctrico) en sitios de hyperscalers, y eso hoy se ve en un margen bruto de ~24% (377M/1.564M en el Q3-26). Es una ventaja de ejecución, no estructural: hay muchos contratistas regionales de movimiento de suelo, y el cliente (hyperscaler o desarrollador) concentra el poder de negociación. Si el capex de IA se desacelera o los clientes multiplican proveedores, el margen se comprime. El crecimiento del sector NO es todo capturable por STRL. El +127% del Q3 tiene una parte inorgánica (aparecen costos de adquisición en el estado de resultados) y una parte de adelantamiento de fases. Además, el book-to-burn del backlog firmado bajó a 0,9x en el Q3-26.


### Valuacion que exige el precio
Con $260,7 el market cap es de ~$7,95B y el EV de ~$7,83B (caja neta de ~$122M). Contra la guía 2026 (Adj. EBITDA de ~$975M, Adj. EPS de ~$21,8), el precio implica ~8x EV/EBITDA y ~12x P/E. Para justificar $260 a un múltiplo normalizado de contratista (7-9x) no hace falta crecer más: alcanza con que el EBITDA se sostenga en ~$0,9-1,0B. El precio descuenta que 2026 es un pico y que el EBITDA vuelve a la mitad (~$450-500M, nivel 2024-25) sin re-rating. El pack muestra un FCF yield de 4,56% sobre el FCF de 2025. Con el ritmo de 9M-26 (CFO de $427M) el yield run-rate es de ~6-7%.


### Conviccion: 0.45


### Caja neta terminal: 121810000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del Q3-2026 de $1.563.927K contra $689.019K en el Q3-2025. Revenue de 9M-2026 de $3.557.781K contra $1.734.436K.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000874238/000087423826000125/strl-20260930.htm
  - **cited_text**: Revenues | $1,563,927 | $689,019 | $3,557,781 | $1,734,436
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1563927000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Gross profit del Q3-2026 de $377.279K (contra $170.216K en el Q3-25). Margen bruto ~24%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000874238/000087423826000125/strl-20260930.htm
  - **cited_text**: Gross profit | 377,279 | 170,216 | 861,532 | 408,196
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 377279000.0
  - **escala**: 
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Net income del Q3-26 de $214,9M ($6,92 por acción diluida), +133% interanual.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/874238/000087423826000122/a20261028ex991earningsrele.htm
  - **cited_text**: Net income of $214.9 million, or $6.92 per diluted share, both increases of 133%.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Book-to-burn del Q3-26 de 0,9x para el backlog firmado y de 1,4x para el combined backlog: el backlog firmado se achicó en el trimestre.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/874238/000087423826000122/a20261028ex991earningsrele.htm
  - **cited_text**: Third quarter 2026 book-to-burn ratios were 0.9x for Backlog and 1.4x for Combined Backlog.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja y equivalentes de $216,9M al 30-09-2026. Deuda de largo plazo de ~$95M (pack), así que la caja neta es positiva.
  - **tipo**: hecho
  - **source_url**: https://www.nasdaq.com/press-release/sterling-reports-record-third-quarter-results-and-raises-full-year-2026-guidance-2026
  - **cited_text**: Cash and cash equivalents totaled $216.9 million at September 30, 2026.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: cash
  - **valor_num**: 216.9
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Flujo operativo de $427,1M en 9M-2026 y recompras de $107,3M en el mismo período.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.nasdaq.com/press-release/sterling-reports-record-third-quarter-results-and-raises-full-year-2026-guidance-2026
  - **cited_text**: Cash flows from operations totaled $427.1 million for the nine months ended September 30, 2026.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Guía 2026 elevada: Adjusted EBITDA de $970-981M, Adjusted EPS de $21,70-21,96, revenue de $4,63-4,73B.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.nasdaq.com/press-release/sterling-reports-record-third-quarter-results-and-raises-full-year-2026-guidance-2026
  - **cited_text**: Adjusted EBITDA(1) of $970 million to $981 million
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La empresa declara ~$8B de 'total scoped work' (+~90% interanual), de los cuales ~$7B son E-Infrastructure. Es trabajo no firmado.
  - **tipo**: declaracion_empresa
  - **source_url**: https://gloom.sh/stocks/strl/transcripts/q3-2026
  - **cited_text**: Total scoped work: nearly $8 billion up approximately 90% year over year
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: 30.502.537 acciones en circulación al 27-10-2026; el conteo baja por las recompras.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/874238/000087423826000125/strl-20260930.htm
  - **cited_text**: The number of shares outstanding of the registrant’s common stock as of October 27, 2026 – 30,502,537
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 30502537.0
  - **escala**: 
  - **periodo**: instant
- [9]:
  - **claim_id**: C10
  - **contenido**: La acción cerró en $275,26 el 17-11-2026, 35,1% debajo del cierre del 16-10. El 4-11 cayó 21,5% en un día.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/sterling-infrastructure-stock-down-35-113858452.html
  - **cited_text**: The stock dropped 21.5% on November 4 alone.
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-25
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Rango de 52 semanas reportado entre $239,36 y $1.005,68. El máximo no cuadra con el cierre de $421 del 1-4-2026 (posible error del proveedor de datos).
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9218764/a-look-at-sterling-infrastructure-inc-strl-after-81-decline-gf-value-40303-vs-price-25615
  - **cited_text**: 52-week range from a high of $1005.68 to a low of $239.36
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-25
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Al 30-06-2026 el backlog firmado era de $4,3B (+116% interanual) y el combined de $5,6B.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/sterlings-backlog-strengthen-infrastructure-growth-155400089.html
  - **cited_text**: At June 30, 2026, signed backlog increased 116% year over year to $4.3 billion, while combined backlog rose 150% to $5.6 billion.
  - **source_date**: 2026-08-17
  - **known_at**: 2026-08-17
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: Después del Q2-26 la acción cayó ~10% por la valuación y por la mezcla de márgenes, pese a superar estimaciones.
  - **tipo**: hecho
  - **source_url**: https://seekingalpha.com/article/4933724-sterling-infrastructure-q2-2026-review-a-triple-beat-sold-on-the-mix
  - **cited_text**: yet shares dropped 10% due to high valuation and margin mix conce
  - **source_date**: 2026-08-08
  - **known_at**: 2026-08-08
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: EV de ~$7,83B / Adj. EBITDA guiado 2026 de ~$975M ≈ 8,0x. Precio / Adj. EPS guiado de ~$21,8 ≈ 12x. El mercado descuenta un pico cíclico.
  - **tipo**: inferencia
  - **source_url**: https://www.nasdaq.com/press-release/sterling-reports-record-third-quarter-results-and-raises-full-year-2026-guidance-2026
  - **cited_text**: Adjusted Diluted EPS(1) of $21.70 to $21.96
  - **source_date**: 2026-10-28
  - **known_at**: 2026-11-25
  - **materiality**: central
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [14]:
  - **claim_id**: C15
  - **contenido**: JP Morgan inició cobertura con Overweight el 10-11-2026, después de la caída.
  - **tipo**: hecho
  - **source_url**: https://www.benzinga.com/quote/STRL/price-targets
  - **cited_text**: JP Morgan initiated coverage of Sterling Infrastructure with an Overweight rating
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-25
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C4
- C5
- C9

### bull
- **tesis**: El capex de datacenters de hyperscalers sigue en expansión hasta 2028-29. El alcance integrado de STRL (terreno + eléctrico vía CEC) le asegura fases sucesivas en campus multi-año (de ahí los ~$8B de scoped work). El EBITDA crece de ~$975M en 2026 a ~$1,6B en 2029. El FCF (>$600M/año) financia recompras con caja neta positiva. El múltiplo se re-ratea de 8x a ~11-12x cuando el mercado acepta la durabilidad.
- **supuestos**:
  - El combined backlog sigue creciendo (book-to-burn >1x) a pesar del 0,9x del Q3-26
  - El margen bruto se mantiene ≥22% (sin compresión por competencia)
  - Adj. EBITDA 2029 de ~$1,6B (CAGR ~18% desde la guía 2026)
  - Múltiplo de salida de 11,5x EV/EBITDA, en línea con contratistas especializados de crecimiento de dos dígitos (EME/FIX)
  - Recompras de ~$800M acumulados
- **contraste_con_calculadoras**: El precio exige ~8x sobre el EBITDA 2026, sin crecimiento. El bull exige además un CAGR de ~18% por 3 años, comparable con la tasa base gr_sales_20_3y (~22% de las empresas). P(bull)=0,25, dentro de 2x de la tasa base. El EV/RPO del pack es 1,93x y el backlog coverage 1,63x: la visibilidad de ~1,5 años es real, pero no cubre 2028-29.
- **evidencia**: []

### bear
- **tesis**: 2026 es el pico de un ciclo de capex de IA comprimido. El book-to-burn de 0,9x del backlog firmado (Q3-26) ya muestra que la reposición no acompaña la ejecución acelerada: se adelantaron fases que vacían el pipeline futuro. El terreno de datacenters es un servicio poco diferenciado: cuando el capex se normaliza, los hyperscalers multiplican proveedores y el margen bruto de ~24% vuelve al mid-teens. El EBITDA cae a ~$400-450M. La caída de ~40% desde mediados de octubre, con un -21,5% en un día, sin explicación pública que yo haya podido verificar, podría reflejar información negativa (cliente, adjudicación, márgenes) todavía no incorporada en los filings.
- **supuestos**:
  - Recorte o estancamiento del capex de hyperscalers en 2027-28
  - El backlog firmado baja de $3,5B a mediados de 2027
  - Margen bruto <18% y EBITDA 2029 de ~$420M
  - Múltiplo de 7x (contratista cíclico en fase descendente)
  - La caja neta sobrevive (el negocio genera caja aun en contracción): el bear no es quiebra, sino un re-rating a la baja con ganancias a la mitad
- **contraste_con_calculadoras**: El bear exige que el EBITDA caiga ~55% desde la guía 2026. A 7x da un EV de ~$2,9B más la caja acumulada, o ~$140/acción. El precio de $260 ya está a mitad de camino entre ese bear y un base sin crecimiento: el mercado le asigna una probabilidad alta al bear.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q4-2026 y guía 2027 (punto clave: reposición del backlog firmado, book-to-burn >1x o no)
  - **fecha_esperada**: 2027-02-25
  - **tipo**: earnings
- [1]:
  - **descripcion**: Guías de capex 2027 de los hyperscalers (MSFT/GOOGL/AMZN/META) en sus resultados de enero-febrero
  - **fecha_esperada**: 2027-02-05
  - **tipo**: otro
- [2]:
  - **descripcion**: Adjudicación de nuevas fases o campus nuevos en E-Infrastructure (conversión de los ~$8B de scoped work en backlog firmado)
  - **fecha_esperada**: 2027-05-05
  - **tipo**: contrato
- [3]:
  - **descripcion**: Explicación de la caída del 4-11-2026 (8-K, comentario de la gerencia o noticia de cliente)
  - **fecha_esperada**: 2026-12-31
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: El 4-11-2026 la acción cayó 21,5% en un día, una semana después de resultados récord, y quedó ~35% debajo del cierre del 16-10. No pude identificar la causa (el límite de búsquedas impidió verificarla).
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/sterling-infrastructure-stock-down-35-113858452.html
    - **source_date**: 2026-11-18
    - **verification**: media_report
- [1]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El máximo de 52 semanas de $1.005,68 reportado por el proveedor no cuadra con los ~$421 de abril-26 ni con los ~$424 de octubre-26 y no tiene explicación. Es posible un error de datos o un movimiento extremo no explicado.
    - **source_url**: https://www.gurufocus.com/news/9218764/a-look-at-sterling-infrastructure-inc-strl-after-81-decline-gf-value-40303-vs-price-25615
    - **source_date**: 2026-11-24
    - **verification**: media_report
- [2]:
  - **tipo**: desaceleracion_backlog
  - **severidad**: media
  - **cita**:
    - **claim**: Book-to-burn del backlog firmado de 0,9x en el Q3-26
    - **source_url**: https://www.sec.gov/Archives/edgar/data/874238/000087423826000122/a20261028ex991earningsrele.htm
    - **source_date**: 2026-10-28
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: concentracion_ciclica
  - **severidad**: media
  - **cita**:
    - **claim**: El crecimiento depende casi exclusivamente de E-Infrastructure (datacenters/semis): ~$7B de los ~$8B de scoped work
    - **source_url**: https://gloom.sh/stocks/strl/transcripts/q3-2026
    - **source_date**: 2026-10-29
    - **verification**: company_statement
- [4]:
  - **tipo**: crecimiento_inorganico
  - **severidad**: baja
  - **cita**:
    - **claim**: Hay costos de adquisición en 2026. Parte del +127% es inorgánico y no está separado en este dossier.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000874238/000087423826000125/strl-20260930.htm
    - **source_date**: 2026-10-29
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el RPO (backlog firmado) informado en el 10-Q del Q2-2027 es menor a $3,5B, la tesis de durabilidad de la demanda de E-Infrastructure cae: confirmaría que el book-to-burn <1x del Q3-26 era el inicio de una contracción y no ruido.
- **fecha_limite**: 2027-08-15
- **que_lo_mataria**: RPO < $3.500M al 30-06-2027 (hoy $4.049M), en un contexto de capex de hyperscalers estable o en baja
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Capex trimestral agregado de MSFT+GOOGL+AMZN+META (guía 2027 contra 2026)
  - **umbral**: Guía de capex 2027 agregada menor o igual al capex realizado en 2026
  - **comparador**: Capex realizado 2026 de los cuatro hyperscalers
  - **fuente_medicion**: 10-K/10-Q y earnings calls de los hyperscalers (enero-febrero 2027 y abril-mayo 2027)
  - **accion_si_dispara**: Despertar al PM: si coincide con un RPO en baja, recorte del 50%; si el RPO también cae bajo el umbral, salida
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: rpo
- **operador**: <
- **umbral**: 3500000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía 2027 con reposición del backlog firmado (book-to-burn >1x) y conversión del scoped work en contratos firmes, en los resultados del Q4-26
- **months_to_inflection**: 3
- **fundamental_impact_if_successful**: Confirma que el EBITDA de ~$1B es una base y no un pico. Re-rating desde ~8x EV/EBITDA hacia los múltiplos de contratistas especializados en crecimiento.
- **independent_evidence**: Q3-26 en el 10-Q: revenue de $1,56B (+127%) y gross profit de $377M. RPO de $4,05B en XBRL. JPM inició con Overweight después de la caída. Las guías de capex de los hyperscalers son la evidencia externa pendiente.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Total: genera caja (CFO de $427M en 9M-26) y tiene caja neta positiva (~$122M). No necesita capital externo para el hito.
- **stress_funding_gap**: Ninguno: aun con el EBITDA a la mitad el negocio sigue generando caja. El riesgo es de valuación y de ganancias, no de solvencia.
- **subsequent_capital_need**: Ninguno material. Capex de ~$140M en 2026; las adquisiciones son opcionales.
- **dilution_exposure**: Baja. La dilución en 12 meses fue de -0,71% (recompras) y no hay convertibles ni warrants.
- **price_implied_requirements**: ~8x EV/EBITDA y ~12x P/E sobre la guía 2026: el precio exige sostener ~$0,9-1,0B de EBITDA, no crecer. Comparado con la tasa base de que la expansión de margen se sostenga (margin_expand_5y ~20%, domina la reversión), el precio ya asume reversión parcial.
- **dependencia_politica_publica**: Baja en el motor principal (capex privado de IA). Transportation depende de fondos federales y estatales (IIJA), con riesgo de reautorización en 2026-27, pero es un segmento secundario.
- **critical_unverified_assumption**: Que el capex de datacenters de hyperscalers no se contraiga en 2027-28 y que STRL mantenga su cuota y su margen en preparación de terreno frente a competidores regionales. Además, que la caída del 4-11-2026 no refleje un hecho negativo específico (cliente o adjudicación).
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el daño es moderado: el negocio genera caja y recompra acciones, y a ~8x el costo de oportunidad lo amortigua el FCF yield (~6% run-rate). El riesgo real no es el atraso, sino que un atraso del capex de IA sea en realidad un pico cíclico: ahí el EBITDA cae y el múltiplo se comprime a la vez.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 11.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 2300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 800000000.0
  - **buyback_shares**: 2000000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 2000000.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 420000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 95000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 1500000.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.564e+09 ≈ 1.564e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.773e+08 ≈ 3.773e+08)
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
  - **motivo**: XBRL: coincide (2.169e+08 ≈ 2.169e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.05e+07 ≈ 3.05e+07)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [12]:
  - **claim_id**: C13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [13]:
  - **claim_id**: C14
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [14]:
  - **claim_id**: C15
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- central C4: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea