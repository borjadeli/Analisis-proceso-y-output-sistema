# MU — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-27 · **Conocido hasta:** 2026-10-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Micron (MU) es uno de los tres fabricantes de DRAM a escala mundial (con SK hynix y Samsung) y uno de los grandes de NAND. Es el único fabricante de HBM con sede en EE.UU. El cuello de botella es la memoria para servidores de IA (HBM, LPDDR/SOCAMM de servidor, SSD de data center). La oferta está concentrada en 3 jugadores y sumar capacidad requiere fabs de años y decenas de miles de millones, así que en la escasez el poder de precio queda en el fabricante y no en el cliente: en FQ4-26 los ASP de DRAM subieron high-teens % QoQ mientras los bits crecían apenas mid-single-digit, y el margen bruto

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.015
- **deuda_neta**: -40642000000.0
- **acciones**: 1131423212.0
- **caja**: 43434000000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 1420.3128, 'base': 667.0214, 'bear': 214.4673}, 'e_v': 681.9135, 'precio': 771.94, 'retorno_esperado': -0.0405, 'perdida_bear': -0.7222, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $448.37; hoy $771.94 (retorno esperado -4%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 195000000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: 350000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2792000000.0
  - **distributions**: 100000000000.0
  - **buyback_shares**: 120000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 82000000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 240000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2792000000.0
  - **distributions**: 60000000000.0
  - **buyback_shares**: 80000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 18000000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 100000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 30000000000.0
  - **buyback_shares**: 45000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FY2027 (10-K, ~oct-2027
  - **afirmacion**: Si el revenue de FY2027 (10-K, ~oct-2027) es menor a $200B, la tesis de durabilidad de las ganancias muere: implicaría que el revenue trimestral cayó fuerte desde los $61.5B guiados para FQ1-27 dentro del mismo año, o sea que el ciclo ya dio vuelta.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 200000000000.0
  - **fecha_limite**: 2027-10-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 448.3692
- **recorte**: 541.3249
- **salida**: 1127.4901

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **precio_commodity**: 0.5
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-27


### Negocio y posicion en el cuello
Micron (MU) es uno de los tres fabricantes de DRAM a escala mundial (con SK hynix y Samsung) y uno de los grandes de NAND. Es el único fabricante de HBM con sede en EE.UU. El cuello de botella es la memoria para servidores de IA (HBM, LPDDR/SOCAMM de servidor, SSD de data center). La oferta está concentrada en 3 jugadores y sumar capacidad requiere fabs de años y decenas de miles de millones, así que en la escasez el poder de precio queda en el fabricante y no en el cliente: en FQ4-26 los ASP de DRAM subieron high-teens % QoQ mientras los bits crecían apenas mid-single-digit, y el margen bruto llegó a 87%. Por qué captura MU y no otro: oligopolio de 3, nodo 1-gamma con adopción rápida, primera implementación de HBM custom con Nvidia y RPO de $134B con $13B de anticipos de clientes (contratos de largo plazo). El riesgo estructural es que la captura sea cíclica y no permanente: el crecimiento de FY26 (+256%) es sobre todo PRECIO, y el precio de la memoria históricamente revierte cuando los 3 agregan capacidad (Micron misma está gastando fuerte en capex). No hay que confundir el capex de IA del sector con márgenes de 87% sostenibles para MU. Nota de mandato: con un market cap de $734B ya no es small/mid cap.


### Valuacion que exige el precio
El market cap es de $734B y el EV de $694B, que equivale a 5.2x el revenue trailing, 7x el EBIT FY26 y un FCF yield de 8% sobre el owner-FCF trailing de ~$59B. Contra la guía FQ1-27 anualizada (~$246B de revenue con margen bruto de 86%), el EV queda en ~3.5x el EBIT run-rate. Para justificar el precio no hace falta sostener el pico: alcanza con acumular ~$200-250B de FCF en 3 años y que el negocio quede en FY2029 con ~$80B de EBITDA, a 6x. En otras palabras, el precio descuenta que el revenue caiga ~40% desde el run-rate y que el margen se normalice. El riesgo NO es que el precio exija crecimiento heroico, sino la profundidad y la velocidad de la reversión: en un bust como el de 2023 (revenue a la mitad y márgenes cerca de cero), el valor cae a una fracción.


### Conviccion: 0.45


### Caja neta terminal: 220000000000.0 · Dilucion esperada %: 0.015


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue FY2026 (cerrado el 3-sep-2026) de $133.188B vs $37.378B en FY2025.
  - **tipo**: hecho
  - **source_url**: https://www.nasdaq.com/press-release/micron-technology-inc-reports-record-fiscal-fourth-quarter-and-full-year-2026-results
  - **cited_text**: Revenue of $133.19 billion versus $37.38 billion for the prior year
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 133188.0
  - **escala**: M
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Ingreso operativo FY2026 de $99.34B (XBRL del 10-K).
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json
  - **cited_text**: OperatingIncomeLoss FY2026 = 99340000000
  - **source_date**: 2026-10-09
  - **known_at**: 2026-10-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 99340.0
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Flujo operativo FY2026 de $89.675B y capex de $30.712B: owner-FCF de unos $59B.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json
  - **cited_text**: NetCashProvidedByOperatingActivities FY2026 = 89675000000
  - **source_date**: 2026-10-09
  - **known_at**: 2026-10-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 89675.0
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: RPO de $134B y contract liability de $13B al cierre de FY2026: hay contratos de largo plazo con anticipos de clientes.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json
  - **cited_text**: RevenueRemainingPerformanceObligation = 134000000000
  - **source_date**: 2026-10-09
  - **known_at**: 2026-10-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 134000.0
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: Guía FQ1-27 (trimestre a ~dic-2026): revenue de $61.5B ± $1.5B y margen bruto GAAP de ~85.95%.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Fiscal-Fourth-Quarter-and-Full-Year-2026-Results/
  - **cited_text**: Revenue · $61.5 billion ± $1.5 billion
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 61500.0
  - **escala**: M
  - **periodo**: Q
- [5]:
  - **claim_id**: C6
  - **contenido**: Revenue FQ4-26 de $54.23B (+31% QoQ, +379% YoY), con margen bruto de 87%.
  - **tipo**: hecho
  - **source_url**: https://www.cnbc.com/2026/09/30/micron-mu-q4-earnings-report-2026.html
  - **cited_text**: Revenue: $54.23 billion vs. $51.07 billion expected
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: revenue
  - **valor_num**: 54229.0
  - **escala**: M
  - **periodo**: Q
- [6]:
  - **claim_id**: C7
  - **contenido**: Guía FQ4-26 dada en junio: revenue de $50.0B ± $1.0B y margen bruto de ~86%. El real ($54.2B) superó el techo del rango.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000723125/000072312526000013/a2026q3ex991-pressrelease.htm
  - **cited_text**: Revenue $50.0 billion ± $1.0 billion
  - **source_date**: 2026-06-25
  - **known_at**: 2026-06-25
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 50000.0
  - **escala**: M
  - **periodo**: Q
- [7]:
  - **claim_id**: C8
  - **contenido**: Trayectoria: revenue FQ2-26 de $23.86B vs $13.64B en FQ1-26 y $8.05B un año antes.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/723125/000072312526000004/a2026q2ex991-pressrelease.htm
  - **cited_text**: Revenue of $23.86 billion versus $13.64 billion for the prior quarter and $8.05 billion for the same period last year
  - **source_date**: 2026-03-18
  - **known_at**: 2026-03-18
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 23860.0
  - **escala**: M
  - **periodo**: Q
- [8]:
  - **claim_id**: C9
  - **contenido**: En FQ4-26 el crecimiento de DRAM vino del precio: bits +mid-single-digit QoQ y ASP +high-teens QoQ.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/company-news/micron-q4-2026-slides-record-54b-revenue-tight-supply-outlook-93CH-4926010
  - **cited_text**: bit shipments increasing in the mid-single digit percentage range quarter-over-quarter and average selling prices rising in the high-teens
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Micron es el único fabricante de HBM con sede en EE.UU. y trabaja con Nvidia en la primera implementación de HBM custom de la industria.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.cnbc.com/2026/09/30/micron-mu-q4-earnings-report-2026.html
  - **cited_text**: Micron is the only U.S.-based maker of high-bandwidth memory, HBM
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Free cash flow ajustado de $62.31B en FY2026. Caja más inversiones (incluida restringida) de $73.48B al cierre.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.nasdaq.com/press-release/micron-technology-inc-reports-record-fiscal-fourth-quarter-and-full-year-2026-results
  - **cited_text**: Micron ended the year with cash, marketable investments, and restricted cash of $73.48 billion.
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 73480.0
  - **escala**: M
  - **periodo**: instant
- [11]:
  - **claim_id**: C12
  - **contenido**: Caja de $38.364B, inversiones de corto plazo de $5.07B y deuda de largo plazo de $2.792B (XBRL): caja neta de corto plazo de unos $40.6B.
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json
  - **cited_text**: CashAndCashEquivalents = 38364000000
  - **source_date**: 2026-10-09
  - **known_at**: 2026-10-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 38364.0
  - **escala**: M
  - **periodo**: instant
- [12]:
  - **claim_id**: C13
  - **contenido**: Al anunciar FQ4 la acción bajó en el after-hours: el mercado pesó el plan de capex alto contra la guía fuerte. La acción subió más de 500% en el año previo a sep-2026.
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-micron-tops-q4-2026-estimates-as-demand-stays-hot-93CH-4925992
  - **cited_text**: the shares slipped in after-hours trading as investors weighed the company's heavy spending plans against its strong outlook
  - **source_date**: 2026-09-30
  - **known_at**: 2026-09-30
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: Inferencia: la guía FQ1-27 anualizada da ~$246B de revenue y ~$190B+ de resultado operativo, o sea un EV/EBIT run-rate de ~3.5x. El precio NO extrapola el pico: descuenta una reversión fuerte del ciclo de memoria.
  - **tipo**: inferencia
  - **source_url**: https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Fiscal-Fourth-Quarter-and-Full-Year-2026-Results/
  - **cited_text**: Gross margin · Approximately 85.95%
  - **source_date**: 2026-09-30
  - **known_at**: 2026-11-27
  - **materiality**: central
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C4
- C12

### bull
- **tesis**: La memoria de IA pasó a ser un cuello estructural y dejó de ser un commodity cíclico. La HBM consume 3x la oblea por bit, lo que limita la oferta efectiva de DRAM. Los contratos de largo plazo con anticipos (RPO de $134B, $13B de contract liabilities) estiran la visibilidad, y la disciplina del oligopolio de 3 sostiene márgenes altos por más tiempo que en ciclos previos. MU genera >$150B de FCF en FY27-FY28, recompra acciones y llega a FY2029 con revenue de ~$260B.
- **supuestos**:
  - El capex de IA de los hyperscalers sigue creciendo hasta 2028
  - Samsung y SK hynix no inundan el mercado: la capacidad nueva se absorbe en HBM
  - El margen EBITDA se queda en ~75% hasta FY2029
  - Revenue FY2029 de ~$260B (~25% de CAGR desde FY26, pero plano contra el run-rate de FQ1-27)
  - Múltiplo de salida de 6x EBITDA: de commodity, no de software
- **contraste_con_calculadoras**: Sostener ≥20% de CAGR por 3 años lo logra ~22% de las empresas (gr_sales_20_3y), y acá además desde un pico de precio. Asigno P(bull)=0.20, por debajo de 2x la tasa base. El EV/EBIT run-rate de ~3.5x muestra que el bull no necesita múltiplo alto: necesita duración.
- **evidencia**: []

### bear
- **tesis**: Es un pico clásico de ciclo de memoria. El crecimiento es casi todo ASP (bits +mid-single-digit, precio +high-teens QoQ). Los tres fabricantes, MU incluida, están en un capex récord, y cuando la capacidad nueva entre en 2027-28 los precios contractuales de DRAM y NAND colapsan, como en 2019 y 2023. Si además el capex de IA se digiere (sobreinversión de hyperscalers), el bust se amplifica. Los márgenes de 87% son irrepetibles, el RPO se renegocia (los contratos de memoria suelen fijar volumen, no precio), y el revenue de FY2029 vuelve a ~$60B con margen EBITDA de ~30%.
- **supuestos**:
  - Los precios contractuales de DRAM caen >50% desde el pico entre 2027 y 2029
  - Samsung recupera la calificación de HBM y compite por precio
  - El capex de MU sigue alto (fabs de Idaho/NY) mientras el precio cae
  - Revenue FY2029 de ~$60B y EBITDA de ~$18B a 7x (múltiplo de valle)
  - La caja acumulada en FY27 amortigua la caída pero no la evita
- **contraste_con_calculadoras**: En el bear, el equity terminal ronda ~$236B ($126B de EV más ~$110B de caja neta), unos $220/acción, es decir −65%. La expansión de margen sostenida 5 años tiene una tasa base de ~20% (margin_expand_5y): la reversión domina, por lo que el bear tiene una probabilidad material (0.30).
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados FQ1-27 contra la guía de $61.5B ± $1.5B y margen bruto de ~86%, más la guía de FQ2-27 (la primera señal de si el ASP sigue subiendo)
  - **fecha_esperada**: 2026-12-17 (aprox., mediados/fines de diciembre)
  - **tipo**: earnings
- [1]:
  - **descripcion**: Precios contractuales de DRAM/NAND de 1Q27 (TrendForce): ¿siguen subiendo o se aplanan?
  - **fecha_esperada**: 2026-12 / 2027-01
  - **tipo**: otro
- [2]:
  - **descripcion**: Ramp de HBM4/HBM custom con Nvidia y calificación de Samsung en HBM4 (riesgo competitivo)
  - **fecha_esperada**: 2027-H1
  - **tipo**: producto
- [3]:
  - **descripcion**: Plan de capex de FY27 y fechas de capacidad nueva (Idaho/NY): señal de la oferta futura
  - **fecha_esperada**: 2027 (fechas no verificadas en esta sesión)
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: ciclicidad_pico
  - **severidad**: alta
  - **cita**:
    - **claim**: El crecimiento de DRAM de FQ4-26 es casi todo precio: ASP +high-teens QoQ contra bits +mid-single-digit, con margen bruto de 87%
    - **source_url**: https://www.investing.com/news/company-news/micron-q4-2026-slides-record-54b-revenue-tight-supply-outlook-93CH-4926010
    - **source_date**: 2026-09-30
    - **verification**: company_statement
- [1]:
  - **tipo**: capex_oferta
  - **severidad**: media
  - **cita**:
    - **claim**: El mercado reaccionó con baja en el after-hours por los planes de gasto altos: es la semilla de la sobreoferta
    - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-micron-tops-q4-2026-estimates-as-demand-stays-hot-93CH-4925992
    - **source_date**: 2026-09-30
    - **verification**: media_report
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar noticias posteriores al 30-sep-2026 (se agotó el límite de búsqueda) ni explicar el movimiento de precio de los últimos 6 meses. Solo consta una suba >500% en el año previo a sep-2026, impulsada por la demanda de IA y el precio de la memoria. El precio actual ($646.95) no está contrastado con noticias de oct-nov 2026
    - **source_url**: https://www.cnbc.com/2026/09/30/micron-mu-q4-earnings-report-2026.html
    - **source_date**: 2026-09-30
    - **verification**: media_report
- [3]:
  - **tipo**: fuera_de_mandato
  - **severidad**: baja
  - **cita**:
    - **claim**: Market cap de ~$734B: no es small/mid cap
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0000723125.json
    - **source_date**: 2026-11-27
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si el revenue de FY2027 (10-K, ~oct-2027) es menor a $200B, la tesis de durabilidad de las ganancias muere: implicaría que el revenue trimestral cayó fuerte desde los $61.5B guiados para FQ1-27 dentro del mismo año, o sea que el ciclo ya dio vuelta.
- **fecha_limite**: 2027-10-31
- **que_lo_mataria**: Revenue FY2027 < $200B, o precios contractuales de DRAM en caída >10% QoQ durante dos trimestres consecutivos antes de sep-2027
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Precio contractual promedio de DRAM (PC/servidor) QoQ
  - **umbral**: caída >10% QoQ en dos trimestres consecutivos
  - **comparador**: contra el trimestre previo (precio de mercado de la industria, no el roadmap de MU)
  - **fuente_medicion**: Reportes trimestrales de precios contractuales de TrendForce/DRAMeXchange
  - **accion_si_dispara**: Despertar al PM; recortar la posición un 50% y revisar el bear como escenario base
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 200000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Resultados FQ1-27/FQ2-27 (dic-2026 / mar-2027): confirmar revenue ≥$60B por trimestre con margen bruto ≥85% y una guía que no baje, es decir, que el precio de la memoria no dio vuelta
- **months_to_inflection**: 4
- **fundamental_impact_if_successful**: Cada trimestre a ~$60B con margen operativo de ~80% genera ~$40B de FCF, ~5-6% del market cap por trimestre
- **independent_evidence**: Precios contractuales de DRAM/NAND de terceros (TrendForce), capex de hyperscalers y beats sucesivos contra la guía (FQ4 $54.2B contra $50B ± 1 guiado, según el 8-K en sec.gov)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente financiado: liquidez de corto plazo de $43.4B, deuda LT de $2.8B y FCF de ~$59B en FY26. No necesita capital externo
- **stress_funding_gap**: Ninguno en estrés razonable: aun en un bust tipo 2023, la caja acumulada en FY27 cubre capex y pérdidas
- **subsequent_capital_need**: Ninguno externo. El riesgo es de asignación: capex récord en fabs que se terminen cuando el precio ya cayó
- **dilution_exposure**: Baja: 0.53% en 12m y sin convertibles ni warrants materiales. Probables recompras netas
- **price_implied_requirements**: El precio exige ~$200-250B de FCF acumulado en 3 años y un EBITDA terminal de ~$80B a 6x, es decir, un revenue ~40% por debajo del run-rate. No exige crecimiento: exige que la reversión no sea un bust profundo y temprano (la expansión de margen sostenida tiene una tasa base de ~20%)
- **dependencia_politica_publica**: Baja para la tesis económica. Hay subsidios CHIPS Act para las fabs de EE.UU. (montos no reverificados en esta sesión) y riesgo de controles de exportación a China
- **critical_unverified_assumption**: Que los contratos de largo plazo/RPO protejan PRECIO y no solo volumen: si se renegocian con el mercado spot, la visibilidad de $134B es ilusoria
- **test_de_atraso**: Si todo sale bien dos años más tarde, la tesis no se rompe por caja (MU genera caja), pero sí se rompe si el pico de precios se corta antes: un atraso de la demanda de IA en una industria que agrega capacidad lleva directo al bear. El tiempo juega en contra del precio de la memoria, no de la solvencia
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 195000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 75.0
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 350000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2792000000.0
  - **distributions**: 100000000000.0
  - **buyback_shares**: 120000000.0
  - **dilucion_sbc**: 0.015
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 82000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 55.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 240000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2792000000.0
  - **distributions**: 60000000000.0
  - **buyback_shares**: 80000000.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 18000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 100000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 30000000000.0
  - **buyback_shares**: 45000000.0
  - **dilucion_sbc**: 0.015

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: precio_commodity
  - **intensidad**: 0.5
- [2]:
  - **factor**: cadena_semis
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
  - **motivo**: XBRL: coincide (1.332e+11 ≈ 1.332e+11)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.934e+10 ≈ 9.934e+10)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.968e+10 ≈ 8.968e+10)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.34e+11 ≈ 1.34e+11)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 5.423e+10 vs XBRL 4.146e+10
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
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 2.386e+10 vs XBRL 4.146e+10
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.836e+10 ≈ 3.836e+10)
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

### Flags de supervivencia


### Motivos / notas
- no-central C6 contradice XBRL: difiere: claim 5.423e+10 vs XBRL 4.146e+10
- no-central C8 contradice XBRL: difiere: claim 2.386e+10 vs XBRL 4.146e+10
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea