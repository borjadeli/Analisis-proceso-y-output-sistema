# S — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-08-28 · **Visto hasta:** None


## Tesis (resumen de la ficha)

SentinelOne (NYSE: S): plataforma de ciberseguridad (EDR/XDR "Singularity", SIEM/data lake, nube, AI security). ~$1.2B de revenue guiado para FY27 (cierre 31-01-2027) y ARR de $1.218B que crece 22%. No es un cuello de botella físico. Es un proveedor nº 3-4 en un mercado de endpoint/XDR donde CrowdStrike, Microsoft (Defender, incluido en el bundle E5) y Palo Alto definen precio y arquitectura. La captura de valor es débil. El valor de seguridad lo capturan las plataformas con mayor distribución, y Microsoft puede regalar la funcionalidad. S compite por precio y por tecnología (agente autónomo, 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: -813246000.0
- **acciones**: 342184493.0
- **caja**: 813246000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 48.7308, 'base': 28.7015, 'bear': 10.125}, 'e_v': 27.1344, 'precio': 27.56, 'retorno_esperado': -0.0031, 'perdida_bear': -0.6326, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $13.49; hoy $27.56 (retorno esperado -0%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3000000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 5
  - **prob**: 0.2
  - **fcf_cumulative**: 2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2320000000.0
  - **multiplo_salida**: 4.5
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.15
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1610000000.0
  - **multiplo_salida**: 2.5
  - **anios**: 5
  - **prob**: 0.3
  - **fcf_cumulative**: 500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 1250000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.18

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue del FY28 (cerrado el 31-01
  - **afirmacion**: Si el revenue del FY28 (cerrado el 31-01-2028, reportado en el 10-K) es menor a $1.40B (<~16% de crecimiento sobre la guía del FY27), la tesis de compounder que justifica ~7x revenue cae. Esto se refuerza si además S crece más de 5pp por debajo de CrowdStrike en el mismo período.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1400000000.0
  - **fecha_limite**: 2028-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 13.4906
- **recorte**: 18.4672
- **salida**: 33.1654

### Factores de carga
- **costo_de_capital**: 1.0
- **ai_datacenter_capex**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
SentinelOne (NYSE: S): plataforma de ciberseguridad (EDR/XDR "Singularity", SIEM/data lake, nube, AI security). ~$1.2B de revenue guiado para FY27 (cierre 31-01-2027) y ARR de $1.218B que crece 22%. No es un cuello de botella físico. Es un proveedor nº 3-4 en un mercado de endpoint/XDR donde CrowdStrike, Microsoft (Defender, incluido en el bundle E5) y Palo Alto definen precio y arquitectura. La captura de valor es débil. El valor de seguridad lo capturan las plataformas con mayor distribución, y Microsoft puede regalar la funcionalidad. S compite por precio y por tecnología (agente autónomo, Purple AI), con margen bruto GAAP del 72% (bajando desde 75%). La demanda de seguridad por IA hace crecer al sector, pero eso no equivale a crecimiento que S pueda capturar: tiene que ganar share frente al líder. Hechos recientes: la acción subió ~53% en 6 meses por el beat del Q2 (+10,7% el día del reporte), la suba de guía de revenue e ingreso operativo, un primer margen operativo non-GAAP del 10% y un flujo de incidentes cibernéticos en EE.UU./Europa. Hace unas 8 semanas emitió $1.25B en notas convertibles al 0% con vencimiento 2031, con términos no verificados. Mañana (2026-12-03) reporta el Q3 FY27.


### Valuacion que exige el precio
Market cap de ~$9.0B. EV de ~$8.2B pre-convertible (la convertible suma deuda y caja casi por igual; el capped call, si existe, resta caja). Eso es 8,2x revenue del FY26 y ~6,8x la guía del FY27; EV/ganancia bruta de 11x; FCF yield de 0,84%. El FCF owner, neto de SBC (~30% del revenue), es negativo. Con salida a 4,5x revenue en 5 años y 10% de costo de capital, el precio exige ~17% de CAGR de revenue durante 5 años (hasta ~$2.6B) más una expansión hacia ~20% de margen FCF real. El base que planteo (14% de CAGR, 4,5x) da un valor por acción de ~$28: el precio ya descuenta el base. Para un MOIC atractivo hace falta el bull (≥20% de CAGR durante 5 años, tasa base ~12%).


### Conviccion: 0.35


### Caja neta terminal: 2000000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del Q2 FY27 (cerrado el 31-07-2026) de $292M, +21% interanual
  - **tipo**: hecho
  - **source_url**: https://secure.businesswire.com/news/home/20260827742397/en/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results
  - **cited_text**: Revenue grew 21% year-over-year to $292 million, exceeding guidance
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 291.981
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue del FY26 de $1,001M vs $821M del FY25 (+21,9%)
  - **tipo**: hecho
  - **source_url**: https://secure.businesswire.com/news/home/20260827742397/en/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results
  - **cited_text**: Revenue = 1001278000 (XBRL FY)
  - **source_date**: 2026-03-19
  - **known_at**: 2026-03-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1001.278
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Pérdida operativa GAAP del Q2 FY27 de -$90.8M (margen -31%). La SBC equivale a ~32% del revenue
  - **tipo**: hecho
  - **source_url**: https://investors.sentinelone.com/press-releases/news-details/2026/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results/default.aspx
  - **cited_text**: GAAP operating margin was (31)%, compared to (33)%. Non-GAAP operating margin was 10%
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -90.761
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Ganancia bruta del Q2 FY27 de $210.4M. Margen bruto GAAP del 72% vs 75% un año antes
  - **tipo**: hecho
  - **source_url**: https://investors.sentinelone.com/press-releases/news-details/2026/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results/default.aspx
  - **cited_text**: GAAP gross margin was 72%, compared to 75%
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 210.418
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: ARR de $1.218B al 31-07-2026 (+22%). Clientes con ARR ≥$100K: 1,715 (+13%)
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.sentinelone.com/press-releases/news-details/2026/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results/default.aspx
  - **cited_text**: Annualized recurring revenue (ARR) grew 22% to $1,218 million as of July 31, 2026
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Guía FY27: revenue de $1.202-1.207B (~20% de crecimiento) e ingreso operativo non-GAAP de $124-128M (~10% de margen)
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/technology/ai/articles/q2-earnings-call-spotlights-ai-140000999.html
  - **cited_text**: raised fiscal 2027 revenue guidance to $1.202 billion to $1.207 billion and operating income guidance to $124 million to $128 million
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Emisión de $1.25B en notas convertibles senior al 0% con vencimiento 2031 (colocación privada, ~oct-2026). No verifiqué precio de conversión, capped call ni uso de fondos
  - **tipo**: declaracion_empresa
  - **source_url**: https://finance.yahoo.com/quote/S/press-releases/
  - **cited_text**: SentinelOne Announces Pricing of Offering of $1.25 Billion of 0.00% Convertible Senior Notes Due 2031
  - **source_date**: 2026-10-13
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La acción tocó máximo de 52 semanas en $26.51: ~+56% en un año y ~+53% en 6 meses
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/company-news/sentinelone-stock-hits-52week-high-at-2651-usd-93CH-5056398
  - **cited_text**: Over the past year, the stock has gained roughly 56%, with an equally striking ~53% surge over just the last six months.
  - **source_date**: 2026-11-30
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Resultados del Q3 FY27 el 3-12-2026 después del cierre. Las opciones descuentan un movimiento de ~13%
  - **tipo**: hecho
  - **source_url**: https://www.tipranks.com/news/sentinelone-stock-s-set-for-near-13-swing-after-q3-earnings-tomorrow-say-options-traders
  - **cited_text**: S stock is set for a 13% move in either direction following Q3 earnings tomorrow
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Margen de free cash flow del Q2 de -5%: el margen operativo non-GAAP todavía no se traduce en caja trimestral
  - **tipo**: hecho
  - **source_url**: https://secure.businesswire.com/news/home/20260827742397/en/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results
  - **cited_text**: Operating cash flow margin · (2 · )% ... Free cash flow margin · (5 · )%
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Acciones promedio ponderadas del Q2: 341.5M vs 330.9M un año antes (~3,2% de dilución anual por SBC)
  - **tipo**: hecho
  - **source_url**: https://secure.businesswire.com/news/home/20260827742397/en/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results
  - **cited_text**: basic and diluted · 341,527,623 · 330,938,421
  - **source_date**: 2026-08-27
  - **known_at**: 2026-08-28
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 341.527623
  - **escala**: M
  - **periodo**: Q

### tesis_claims_soporte
- C1
- C2
- C3
- C11

### bull
- **tesis**: La demanda de seguridad por IA y la consolidación de plataformas (SIEM/data lake + Purple AI + seguridad de agentes) mantienen el crecimiento de ARR en ≥20% durante 5 años. El margen non-GAAP pasa de 10% a 25%+ y la SBC baja a <15% del revenue. El precio relativo frente a CrowdStrike le gana share en mid-market y en gobierno/defensa. Con una escala de ~$3B, o cotiza como compounder o es un objetivo de M&A (de PANW, de un hyperscaler o de private equity).
- **supuestos**:
  - CAGR de revenue del 20% FY27→FY32: de $1.205B a ~$3.0B
  - Margen FCF/operativo terminal del 25% y SBC normalizada por debajo del 15% del revenue
  - Múltiplo de salida de 6x revenue, en línea con un compounder de seguridad que crece >15% con margen del 25%
  - Dilución por SBC de ~12% acumulada; la convertible convierte (~44M acciones estimadas)
- **contraste_con_calculadoras**: Valor por acción en el bull: ~$47 (EV de $18B + caja neta de ~$2.0B sobre ~427M acciones) → MOIC de ~1,8x en 5 años (~13% anual). Exige sostener ≥20% de CAGR durante 5 años, algo que según la tasa base gr_sales_20_5y logra ~12% de las empresas. Uso P(bull)=0,20, por debajo de 2x esa tasa base. Aun en el bull el retorno es moderado, porque el precio ya incorpora gran parte de la mejora.
- **evidencia**: []

### bear
- **tesis**: S es un jugador subescala en un mercado que se consolida en CrowdStrike, Microsoft (bundle E5) y Palo Alto. El margen bruto ya cae (75%→72%) por mezcla y presión de precio, y el crecimiento de clientes grandes (+13%) va por detrás del ARR. Cuando el ciclo de incidentes se enfría, el crecimiento converge a un dígito alto. La SBC del ~30% del revenue hace que el 'beneficio non-GAAP' no llegue al accionista: el owner-FCF sigue negativo y la dilución es crónica. La convertible de $1.25B, de uso no explicado, agrega una pierna de dilución y a la vez señala apetito de M&A, con riesgo de una adquisición cara. El múltiplo se comprime a valor de target de private equity.
- **supuestos**:
  - CAGR de revenue del 6%: ~$1.6B en el FY32
  - Margen terminal del 12%; la SBC sigue >20%
  - Múltiplo de 2,5x revenue (valor de take-private de un negocio de seguridad de bajo crecimiento)
  - Dilución por SBC de ~18% acumulada; la convertible no convierte y se paga con la caja
- **contraste_con_calculadoras**: Valor por acción en el bear: ~$13 (EV de $4.0B + caja neta de ~$1.3B sobre ~400M acciones), un downside de ~-50%. El piso no lo da la caja: la liquidez de ~$0.8B pre-convertible cubre <10% del market cap. Con el precio en $25.85 ≈ al base, la asimetría es desfavorable: ~+80% en el bull vs ~-50% en el bear.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q3 FY27: net new ARR, margen bruto, FCF y si mantiene o sube la guía del FY27. Mercado descuenta ±13%
  - **fecha_esperada**: 2026-12-03
  - **tipo**: earnings
- [1]:
  - **descripcion**: 10-Q del Q3 FY27: términos de la convertible 2031 (precio de conversión, capped call, uso de fondos)
  - **fecha_esperada**: 2026-12-10
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Guía del FY28 con el Q4 FY27: ¿sostiene ~20% de crecimiento?
  - **fecha_esperada**: 2027-03-15
  - **tipo**: earnings
- [3]:
  - **descripcion**: Posible M&A financiado con la caja de la convertible (riesgo/catalizador)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: Convertible de $1.25B al 0% con vencimiento 2031 emitida en ~oct-2026: no pude verificar precio de conversión, capped call ni uso de fondos. Las acciones potenciales son estimadas
    - **source_url**: https://finance.yahoo.com/quote/S/press-releases/
    - **source_date**: 2026-10-13
    - **verification**: media_report
- [1]:
  - **tipo**: sbc_excesiva
  - **severidad**: alta
  - **cita**:
    - **claim**: La SBC equivale a ~32% del revenue: el margen non-GAAP del 10% esconde un margen GAAP de -31%
    - **source_url**: https://secure.businesswire.com/news/home/20260827742397/en/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results
    - **source_date**: 2026-08-27
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: compresion_margen_bruto
  - **severidad**: media
  - **cita**:
    - **claim**: Margen bruto GAAP del 72% vs 75% interanual
    - **source_url**: https://investors.sentinelone.com/press-releases/news-details/2026/SentinelOne-Announces-Second-Quarter-Fiscal-Year-2027-Financial-Results/default.aspx
    - **source_date**: 2026-08-27
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: balance_desactualizado
  - **severidad**: media
  - **cita**:
    - **claim**: El último 10-Q es del 28-08-2026 (96 días) y no incluye la convertible. El Q3 se reporta mañana: el dossier puede quedar desactualizado en 24h
    - **source_url**: https://www.tipranks.com/news/sentinelone-stock-s-set-for-near-13-swing-after-q3-earnings-tomorrow-say-options-traders
    - **source_date**: 2026-12-02
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue del FY28 (cerrado el 31-01-2028, reportado en el 10-K) es menor a $1.40B (<~16% de crecimiento sobre la guía del FY27), la tesis de compounder que justifica ~7x revenue cae. Esto se refuerza si además S crece más de 5pp por debajo de CrowdStrike en el mismo período.
- **fecha_limite**: 2028-03-31
- **que_lo_mataria**: Revenue del FY28 < $1.40B en el 10-K: el crecimiento converge a la zona del bear y S pierde share frente al líder.
- **id**: F-S-REV-FY28
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual de revenue de S vs crecimiento interanual de revenue de CrowdStrike (CRWD), mismo año fiscal
  - **umbral**: Crecimiento de S < crecimiento de CRWD − 5pp, o revenue de S en el FY28 < $1.40B
  - **comparador**: CrowdStrike Holdings (líder de endpoint/XDR)
  - **fuente_medicion**: 10-K de SentinelOne y 10-K/10-Q de CrowdStrike en SEC EDGAR (tag XBRL Revenues)
  - **accion_si_dispara**: Despertar al PM; recorte del 50% de la posición o salida si coincide con caída del margen bruto
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1400000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Guía del FY28 (mar-2027) que sostenga ≥18% de crecimiento con margen FCF positivo y creciente (no solo margen non-GAAP)
- **months_to_inflection**: 4
- **fundamental_impact_if_successful**: Valida la durabilidad del crecimiento ≥18% con apalancamiento operativo y sostiene un múltiplo de 6-7x revenue
- **independent_evidence**: Crecimiento de revenue del 21-22% verificado en XBRL; demanda del sector impulsada por incidentes y seguridad de IA (prensa). No hay evidencia independiente de ganancia de share frente a CRWD
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente financiada: liquidez de ~$813M al 31-07-2026 + $1.25B de la convertible; sin necesidad de capital operativo
- **stress_funding_gap**: Ninguno operativo. El riesgo es de dilución por SBC y convertible, no de solvencia
- **subsequent_capital_need**: Ninguno para operar; el capital nuevo serviría para M&A
- **dilution_exposure**: SBC de ~3%/año en neto + convertible de ~44M acciones (estimado, ~13%) si convierte; capped call no verificado
- **price_implied_requirements**: ~17% de CAGR de revenue durante 5 años más un margen FCF real de ~20%. Sostener ≥20% durante 5 años lo logra ~12% de las empresas (gr_sales_20_5y); ≥15% es más común, pero con SBC del 30% el owner-FCF sigue negativo
- **dependencia_politica_publica**: Baja; algo de exposición a presupuesto federal/defensa (cyber), sin subsidios
- **critical_unverified_assumption**: Que S pueda sostener ~20% de crecimiento sin perder margen bruto frente al bundle de Microsoft y el precio de CrowdStrike, y que la SBC baje materialmente
- **test_de_atraso**: Si el apalancamiento operativo llega dos años tarde, la SBC del ~30% diluye ~6% adicional y el múltiplo (hoy ~7x) se comprime con el crecimiento: el retorno desde $25.85 queda cerca de cero o negativo en 5 años. No hay riesgo de solvencia (caja abundante), pero el costo de oportunidad es total
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 25.0
  - **anios**: 5
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_5y
  - **fcf_cumulative**: 2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2320000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 4.5
  - **margen_terminal_pct**: 20.0
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.15
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1610000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.5
  - **margen_terminal_pct**: 12.0
  - **anios**: 5
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1250000000.0
  - **debt_repaid**: 1250000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.18

### factores_carga
- [0]:
  - **factor**: costo_de_capital
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento_yoy_revenue (proxy de ARR)
- **metrica_obligatoria_bajo**: 0.15
- **metrica_obligatoria_alto**: 0.22
- **banda_inputs**:
  - **g_exigido**: 0.17
  - **g_sost_bajo**: 0.12
  - **g_sost_alto**: 0.2
- **precio_referencia**: 25.85
- **financing_gap**: None
- **permanent_loss_mechanism**: Pérdida permanente de share frente a CrowdStrike/Microsoft: el crecimiento cae a un dígito mientras la SBC crónica diluye y el múltiplo se re-rata a valor de take-private (~2-3x revenue).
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
  - **motivo**: XBRL: coincide (2.92e+08 ≈ 2.92e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.001e+09 ≈ 1.001e+09)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-9.076e+07 ≈ -9.076e+07)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.104e+08 ≈ 2.104e+08)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.415e+08 ≈ 3.422e+08)

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'gr_sales_20_5y' no verificada contra la fuente — informa, no gatea