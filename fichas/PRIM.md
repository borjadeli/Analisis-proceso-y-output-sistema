# PRIM — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-04 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Primoris (PRIM) es un contratista de infraestructura de EE.UU. con dos segmentos. Utilities: servicios de power delivery/T&D, gas y comunicaciones, mayormente bajo MSA recurrentes con utilities. Es la pata que está en el cuello de T&D y tiene $8,1B de backlog sobre $14,1B totales al 30/9/2026. Energy: EPC de renovables (solar), generación a gas, industrial y, desde 2026, electrical construction vía PayneCrest. Entre mayo y junio de 2026 se rompió la ejecución de renovables (sobrecostos en pocos proyectos, recorte de guía, salida del COO) y la acción pasó de ~$185 a $72 (−60% en 6 meses). Captu

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.015
- **deuda_neta**: 518996000.0
- **acciones**: 52528702.0
- **caja**: 222804000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 174.1737, 'base': 94.8196, 'bear': 38.933}, 'e_v': 100.6865, 'precio': 72.14, 'retorno_esperado': 0.0869, 'perdida_bear': -0.4603, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $57.57; hoy $72.14 (retorno esperado 9%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 750000000.0
  - **multiplo_salida**: 11.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 400000000.0
  - **buyback_shares**: 3500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 510000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 1000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 3000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 350000000.0
  - **multiplo_salida**: 6.5
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 70000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02

### Falsadores (ficha)
- [0]:
  - **id**: Si el ingreso operativo de FY2027 (10-K)
  - **afirmacion**: Si el ingreso operativo de FY2027 (10-K) es menor a $300M (≈<4% de margen, debajo de MYRG/MTZ), la normalización de margen que exige el precio no ocurre y la tesis de 'franquicia T&D sana con Energy temporalmente roto' cae.
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 300000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 57.5678
- **recorte**: 74.0076
- **salida**: 128.0229

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **politica_industrial_us**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Primoris (PRIM) es un contratista de infraestructura de EE.UU. con dos segmentos. Utilities: servicios de power delivery/T&D, gas y comunicaciones, mayormente bajo MSA recurrentes con utilities. Es la pata que está en el cuello de T&D y tiene $8,1B de backlog sobre $14,1B totales al 30/9/2026. Energy: EPC de renovables (solar), generación a gas, industrial y, desde 2026, electrical construction vía PayneCrest. Entre mayo y junio de 2026 se rompió la ejecución de renovables (sobrecostos en pocos proyectos, recorte de guía, salida del COO) y la acción pasó de ~$185 a $72 (−60% en 6 meses). Captura de valor: en T&D, PRIM es un jugador de segundo nivel detrás de PWR y MTZ y comparable a MYRG. Captura parte de la escasez de mano de obra calificada vía margen (el margen bruto de Utilities subió a 13,0% en Q3-26 desde 11,7%), pero no tiene poder de precio dominante: el cuello lo capturan sobre todo los líderes con escala y las propias utilities vía tarifa regulada. El EPC solar es commodity y depende de política (créditos fiscales). Conclusión: la tesis no es 'cuello', es 'franquicia de MSA T&D decente + negocio de EPC renovable roto, a precio de cíclica deprimida'.


### Valuacion que exige el precio
EV ≈ $4,31B (data pack). Equivale a 0,57x revenue y ~9x un EBITDA anualizado de ~$480M (Q3-26: ingreso operativo de $94,9M más D&A estimado de ~$25–30M por trimestre; la D&A es estimación). FY2025 cerró con $411,5M de ingreso operativo. El precio exige solo recuperar un margen operativo de ~5–5,5% sobre ~$7,5–8B de revenue, es decir, volver aproximadamente al nivel 2025 sin crecimiento. No descuenta la ola de T&D ni la de data centers. Tampoco descuenta un colapso: si Energy siguiera perdiendo y el EBITDA quedara en ~$350M, el EV justo a 6,5x sería ~$2,3B (≈$34/acción con la deuda neta actual). El FCF yield de 8,98% del pack se apoya en el FCF de FY2025, pero 2026 tuvo un Q1 con caja operativa de −$122,6M. No pude verificar el cash flow de los 9 meses de 2026 ni la guía vigente (las búsquedas llegaron al límite), así que la lectura de FCF tiene un hueco.


### Conviccion: 0.4


### Caja neta terminal: 100000000.0 · Dilucion esperada %: 0.015


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue Q3-2026 de ~$2,0B, −10,4% interanual.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000035/prim-ex99.htm
  - **cited_text**: Revenue of $2.0 billion, down $0.2 billion, or 10.4%, compared to the third quarter of 2025
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1952.4
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Utilidad neta Q3-2026 de $51,3M ($0,95/acción diluida), $43,3M menos que en Q3-2025.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000035/prim-ex99.htm
  - **cited_text**: Net income of $51.3 million, or $0.95 per diluted share, a decrease of $43.3 million
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Backlog total al 30/9/2026 de $14,1B: Utilities ~$8,1B y Energy $6,0B, +$2,1B desde fin de 2025 por MSA de Utilities, gas y PayneCrest.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000035/prim-ex99.htm
  - **cited_text**: Total backlog as of September 30, 2026, was $14.1 billion, including Utilities backlog of approximately $8.1 billion and Energy backlog of $6.0 billion.
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: El margen bruto de Utilities en Q3-2026 subió a 13,0% (11,7% en Q3-2025) por mejor desempeño en power delivery.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000110465926122218/prim-20260930x10q.htm
  - **cited_text**: increased to 13.0% compared to 11.7% in the same period in 2025 primarily due to improved performance in our power delivery operations in 2026
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: El revenue de Energy en Q3-2026 cayó 17,6% por menor actividad en renovables (arranques y liberación de obra más lentos de lo esperado).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000110465926122218/prim-20260930x10q.htm
  - **cited_text**: Revenue decreased by $261.9 million, or 17.6%, for the three months ended September 30, 2026 ... primarily attributable to decreased renewable energy activity
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Pérdida neta de $24,2M en Q2-2026; revenue de $1.688,2M, −10,7%, por Energy.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000021/prim-20260731xex99d1.htm
  - **cited_text**: Net loss of $24.2 million, or $0.45 per diluted share, a decrease of $108.5 million
  - **source_date**: 2026-08-04
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: La gerencia atribuyó el Q1-2026 a presiones de costo en un número limitado de proyectos de renovables.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000014/prim-20260430xex99.htm
  - **cited_text**: Our first quarter financial results reflected cost pressures on a limited number of renewables projects
  - **source_date**: 2026-05-05
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Autorización de recompra de hasta $250M (~6,6% del market cap).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000035/prim-ex99.htm
  - **cited_text**: Announced share purchase authorization of up to $250 million of common shares.
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Tras el Q1-2026 (EPS $0,59 vs $0,85 esperado) la acción cayó ~45% after-hours, de $185,55 a $101,23.
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-primoris-q1-2026-earnings-miss-sparks-stock-plunge-93CH-4685306
  - **cited_text**: sharp after-hours stock price drop of 45.44%, down to $101.23 from $185.55
  - **source_date**: 2026-05-06
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: En junio de 2026 la empresa recortó otra vez la guía 2026, perdió al COO y la acción tuvo nuevas caídas por problemas de ejecución solar.
  - **tipo**: hecho
  - **source_url**: https://www.kavout.com/market-lens/primoris-renewables-rout-a-crisis-of-confidence-overshadowing-infrastructure-demand
  - **cited_text**: The company drastically cut its 2026 outlook and lost its COO.
  - **source_date**: 2026-07-16
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Al 31/3/2026 el Fixed Backlog bajó 16,1% a $4,2B y el MSA backlog subió 7,2% a $7,5B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000014/prim-20260430xex99.htm
  - **cited_text**: total Fixed Backlog was $4.2 billion, a decrease of $0.8 billion, or 16.1%
  - **source_date**: 2026-05-05
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: FY2025: revenue de Utilities +10,4% y margen bruto 11,5% (10,6% en 2024) por mejor power delivery.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1361538/000136153826000007/prim-20260217xex99.htm
  - **cited_text**: Gross profit as a percentage of revenue increased to 11.5% in 2025 compared to 10.6% in 2024.
  - **source_date**: 2026-02-23
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: Ingreso operativo de Q3-2026 de $94,9M (≈4,9% de margen sobre revenue de $1.952M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000110465926122218/prim-20260930x10q.htm
  - **cited_text**: OperatingIncomeLoss 2026-07-01 to 2026-09-30: 94.9 million (XBRL 10-Q Q3-2026)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 94.9
  - **escala**: M
  - **periodo**: Q
- [13]:
  - **claim_id**: C14
  - **contenido**: Caja de $203,5M y deuda de largo plazo de $741,8M al 30/9/2026 (deuda neta ≈ $538M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000110465926122218/prim-20260930x10q.htm
  - **cited_text**: CashAndCashEquivalents 2026-09-30: 203.5 million (XBRL 10-Q Q3-2026)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 203.5
  - **escala**: M
  - **periodo**: instant
- [14]:
  - **claim_id**: C15
  - **contenido**: Revenue FY2025 de $7.574,9M (+19% interanual), ingreso operativo de $411,5M y caja operativa de $470,4M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1361538/000136153826000007/prim-20260217xex99.htm
  - **cited_text**: Primoris achieved record highs for annual revenue, earnings, and backlog in 2025
  - **source_date**: 2026-02-23
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 7574.9
  - **escala**: M
  - **periodo**: FY
- [15]:
  - **claim_id**: C16
  - **contenido**: Se reportó una investigación de estudio de class action (Pomerantz) tras la caída.
  - **tipo**: hecho
  - **source_url**: https://pluang.com/en/news-feed/peringatan-investor-pomerantz-selidiki-tuntutan-primoris-services-corporation
  - **cited_text**: Primoris shares plunge over 50% after slashing 2026 earnings and revenue forecasts amid renewables project issues
  - **source_date**: 2026-07-09
  - **known_at**: 2026-12-03
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C3
- C4
- C5
- C13
- C14
- C15

### bull
- **tesis**: Utilities, ~57% del backlog y con MSA recurrentes con utilities, es una franquicia T&D con margen en expansión (11,5% FY25 → 13,0% Q3-26). Energy pasa de EPC solar de bajo margen a generación a gas y electrical para data centers (PayneCrest). Una vez cerrados los proyectos solares problemáticos, el margen consolidado vuelve a ~7% de EBITDA sobre ~$10B en 2030 y el múltiplo se re-rata hacia peers de T&D. La recompra de $250M a precios deprimidos achica el conteo.
- **supuestos**:
  - Los proyectos solares problemáticos se terminan sin nuevos cargos materiales en 2027
  - Utilities sostiene margen bruto ≥12,5% y crecimiento de un dígito alto
  - Energy reemplaza el volumen solar con gas y electrical a margen ≥ al histórico
  - EBITDA 2030 de ~$750M (7,5% sobre $10B) a 11x
  - FCF acumulado 2027-30 de ~$1,3B: repaga $500M de deuda y $400M van a recompras y dividendos
- **contraste_con_calculadoras**: El precio exige ~$480M de EBITDA a 9x. El bull exige expandir el margen ~250pb respecto del run-rate y crecer ~7% anual en revenue: es una tasa base de expansión de margen sostenida (~20%), no de hipercrecimiento. Ancla margin_expand_5y, P(bull) 0,25.
- **evidencia**: []

### bear
- **tesis**: El problema no son 'unos pocos proyectos': PRIM no tiene ventaja en EPC de precio fijo, y la caída de renovables por la retirada de créditos fiscales deja a Energy (~43% del backlog) sin un reemplazo de margen. El Fixed Backlog ya cayó 16% en Q1. El backlog de $14,1B incluye MSA estimados, que no son compromiso firme. La gerencia perdió credibilidad (guía recortada dos veces, salida del COO). Con deuda neta de ~$540M tras PayneCrest, el FCF se va a la deuda en vez de a las recompras. En T&D, los líderes (PWR, MTZ) capturan el cuello y PRIM queda como contratista de segundo nivel con múltiplo de cíclica.
- **supuestos**:
  - Nuevos cargos en Energy en 2027 y renovables a la baja
  - EBITDA estable en ~$350M (≈4,5% sobre ~$7,5B)
  - Múltiplo terminal de 6,5x (cíclica de construcción con problemas de ejecución)
  - FCF acumulado de solo ~$400M por capital de trabajo de proyectos con pérdidas
  - Sin recompras materiales
- **contraste_con_calculadoras**: Con EV de ~$2,3B y deuda neta similar a la actual, el equity vale ~$1,8B, ≈$34/acción (−50%). El precio de $72 sí descuenta parte de este escenario, pero no todo.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4/FY2026 y guía 2027 (primera guía anual tras la crisis de renovables); además, cash flow operativo del año completo
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [1]:
  - **descripcion**: Ejecución de la recompra de $250M (acciones retiradas en el 10-K)
  - **fecha_esperada**: 2027-02-28
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Q1-2027: confirmación de que no hay nuevos cargos en proyectos solares
  - **fecha_esperada**: 2027-05-06
  - **tipo**: earnings
- [3]:
  - **descripcion**: Adjudicaciones de MSA T&D/transmisión y de generación a gas para data centers
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [4]:
  - **descripcion**: Avance de la posible class action por la guía de 2026
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: ejecucion_proyectos
  - **severidad**: alta
  - **cita**:
    - **claim**: Cargos y presiones de costo en proyectos de renovables; pérdida neta en Q2-2026
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000021/prim-20260731xex99d1.htm
    - **source_date**: 2026-08-04
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: credibilidad_management
  - **severidad**: media
  - **cita**:
    - **claim**: Guía 2026 recortada dos veces y salida del COO
    - **source_url**: https://www.kavout.com/market-lens/primoris-renewables-rout-a-crisis-of-confidence-overshadowing-infrastructure-demand
    - **source_date**: 2026-07-16
    - **verification**: media_report
- [2]:
  - **tipo**: litigio
  - **severidad**: baja
  - **cita**:
    - **claim**: Investigación de class action de Pomerantz
    - **source_url**: https://pluang.com/en/news-feed/peringatan-investor-pomerantz-selidiki-tuntutan-primoris-services-corporation
    - **source_date**: 2026-07-09
    - **verification**: media_report
- [3]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No se verificó el cash flow de 9M-2026 ni la guía vigente post-Q3 (límite de búsquedas); el Q1-26 tuvo caja operativa de −$122,6M
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001361538/000110465926122218/prim-20260930x10q.htm
    - **source_date**: 2026-11-03
    - **verification**: hypothesis

### falsador
- **afirmacion**: Si el ingreso operativo de FY2027 (10-K) es menor a $300M (≈<4% de margen, debajo de MYRG/MTZ), la normalización de margen que exige el precio no ocurre y la tesis de 'franquicia T&D sana con Energy temporalmente roto' cae.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Que el ingreso operativo de FY2027 sea menor a $300M por nuevos cargos en Energy o por compresión del margen de Utilities.
- **id**: F-PRIM-OPINC-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: margen operativo FY2027 (operating_income_loss / revenue)
  - **umbral**: < 4% y por debajo del margen operativo de MYRG y MTZ en el mismo año
  - **comparador**: Margen operativo GAAP de MYR Group y MasTec en FY2027
  - **fuente_medicion**: 10-K de PRIM, MYRG y MTZ en SEC (XBRL OperatingIncomeLoss/Revenues)
  - **accion_si_dispara**: Despertar al PM; salida salvo evidencia de que es un cargo puntual ya cerrado
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 300000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: FY2026 y guía 2027 (feb-2027) más Q1-2027: dos o tres trimestres sin nuevos cargos en Energy, con margen operativo consolidado ≥5% y Utilities con margen bruto ≥12,5%.
- **months_to_inflection**: 6
- **fundamental_impact_if_successful**: Confirmaría que la base de EBITDA es ~$480–550M y no ~$350M. A 9–10x, el equity vale ~$80–95/acción, más la recompra.
- **independent_evidence**: Utilities mejoró margen por power delivery según el 10-Q (C4), y su backlog MSA crece (C3, C11). Los peers MYRG/MTZ muestran demanda T&D sostenida (inferencia: no verificado en esta sesión).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: es generador de caja (OCF FY25 $470M) con $203,5M de caja. No necesita capital externo para el hito.
- **stress_funding_gap**: Bajo estrés (más cargos y consumo de capital de trabajo) podría usar el revolver. Deuda neta ~$540M contra un EBITDA de ~$350M en el bear ≈1,5x: manejable, sin necesidad de emitir equity.
- **subsequent_capital_need**: Ninguno material. Capex de ~$130M/año en equipos, cubierto por OCF.
- **dilution_exposure**: Baja. El conteo bajó 2,8% en 12 meses y la recompra de $250M es neta antidilutiva. El SBC es menor.
- **price_implied_requirements**: A EV $4,31B el precio exige ~9x EBITDA de ~$480M, es decir, recuperar un margen operativo de ~5% sin crecer. Es más bien una apuesta de reversión a la media de margen. Ancla de tasa base: margin_expand_5y (~20%) solo para el bull.
- **dependencia_politica_publica**: Media. La caída de renovables está ligada a la retirada de créditos fiscales federales (ley vigente, no reversible a favor en el corto plazo). Utilities depende de capex regulado de utilities, no de subsidios.
- **critical_unverified_assumption**: Que los sobrecostos de renovables estén acotados a un número limitado de proyectos ya provisionados (declaración de la empresa, C7) y que no exista un problema sistémico de estimación en los contratos de precio fijo.
- **test_de_atraso**: Si la normalización llega dos años tarde (2029 en vez de 2027), Utilities sigue generando caja y la deuda baja, así que el capital no se destruye. El retorno se diluye a un dígito anual y el costo de oportunidad es alto, pero no hay riesgo de financiamiento. El atraso cuesta TIR, no capital.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 750000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 11.0
  - **margen_terminal_pct**: 7.5
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 400000000.0
  - **buyback_shares**: 3500000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 510000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 6.0
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 300000000.0
  - **buyback_shares**: 3000000.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 350000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.5
  - **margen_terminal_pct**: 4.5
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 70000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.02

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: infra
- **arquetipo_confirmado**: ciclica
- **override_razon**: Aunque tiene RPO/backlog alto, PRIM es un contratista de servicios con contratos de precio fijo y MSA estimados, no un activo con FCFE contratado. Sus márgenes oscilan con la ejecución y el ciclo de renovables (C5, C6, C7, C11), así que corresponde valuarla por owner-FCF normalizado a mitad de ciclo.
- **metrica_obligatoria_nombre**: owner_FCF_normalizado_mitad_ciclo (USD/año)
- **metrica_obligatoria_bajo**: 250000000.0
- **metrica_obligatoria_alto**: 350000000.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 57.0
  - **valor_mitad_ciclo_alto**: 100.0
- **precio_referencia**: 72.18
- **financing_gap**: None
- **permanent_loss_mechanism**: Que las pérdidas en contratos de precio fijo de Energy sean recurrentes y no puntuales. Eso consumiría capital de trabajo y FCF mientras la deuda neta de ~$540M bloquea recompras, y el negocio quedaría re-rateado permanentemente como contratista de bajo margen.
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
  - **motivo**: XBRL: coincide (1.952e+09 ≈ 1.952e+09)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (company_statement)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [12]:
  - **claim_id**: C13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.49e+07 ≈ 9.49e+07)
- [13]:
  - **claim_id**: C14
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.035e+08 ≈ 2.035e+08)
- [14]:
  - **claim_id**: C15
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.575e+09 ≈ 7.575e+09)
- [15]:
  - **claim_id**: C16
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea