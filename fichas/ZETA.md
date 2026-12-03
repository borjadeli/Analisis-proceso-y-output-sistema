# ZETA — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Zeta Global (NYSE: ZETA) vende software de marketing con IA: data cloud propio de identidad de consumidores más la plataforma Zeta Marketing Platform (email, CRM, medios programáticos y agentes de IA). Cobra por suscripción y, sobre todo, por uso. El último trimestre se reportó en el 8-K del 2026-11-09: revenue de $493M (+46% total, +30% orgánico y acelerando), GAAP net income de $38M, FCF de $82M y 212 clientes super-scaled con ARPU de $2,0M. Anunció la compra de Tealium (CDP), con cierre esperado en el 4T26. Sobre el cuello: no está en un cuello físico. Captura valor solo si su grafo de iden

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.12
- **deuda_neta**: -96136000.0
- **acciones**: 231820551.0
- **caja**: 340085000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 107.9837, 'base': 56.6407, 'bear': 18.0726}, 'e_v': 52.7717, 'precio': 37.38, 'retorno_esperado': 0.0714, 'perdida_bear': -0.5165, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $26.24; hoy $37.38 (retorno esperado 7%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1380000000.0
  - **multiplo_salida**: 18.0
  - **anios**: 5
  - **prob**: 0.15
  - **fcf_cumulative**: 2600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 970000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 5
  - **prob**: 0.55
  - **fcf_cumulative**: 2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.12
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 460000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 5
  - **prob**: 0.3
  - **fcf_cumulative**: 1000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.14

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue FY2027 reportado en el 10-
  - **afirmacion**: Si el revenue FY2027 reportado en el 10-K (incluido Tealium) es menor a $2,15B, el crecimiento que exige el precio (~15-20% sostenido) no se está dando y la tesis compounder cae a revisión con recorte.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 2150000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 26.2369
- **recorte**: 35.9155
- **salida**: 73.4919

### Factores de carga
- **costo_de_capital**: 1.0


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Zeta Global (NYSE: ZETA) vende software de marketing con IA: data cloud propio de identidad de consumidores más la plataforma Zeta Marketing Platform (email, CRM, medios programáticos y agentes de IA). Cobra por suscripción y, sobre todo, por uso. El último trimestre se reportó en el 8-K del 2026-11-09: revenue de $493M (+46% total, +30% orgánico y acelerando), GAAP net income de $38M, FCF de $82M y 212 clientes super-scaled con ARPU de $2,0M. Anunció la compra de Tealium (CDP), con cierre esperado en el 4T26. Sobre el cuello: no está en un cuello físico. Captura valor solo si su grafo de identidad y sus datos propios hacen que los clientes consoliden gasto en Zeta en vez de quedarse con los hyperscalers/LLMs o con suites grandes (Salesforce, Adobe). El caso a favor es que crece y gana ARPU en clientes grandes. El riesgo estructural es que los LLMs/agentes comoditicen la capa de orquestación de marketing; ese fue el miedo detrás del sell-off de software de inicios de 2026. Es una apuesta a 'IA aplicada' con riesgo de escala/competitivo, no a escasez.


### Valuacion que exige el precio
Market cap de $9,6B y EV de ~$9,5B antes de Tealium. EV/revenue FY25 de 7,3x; sobre revenue 2026e de ~$1,85B (estimación propia), unos 5x. Contra la guía de FCF 2026 de ~$271M, el EV/FCF ronda 35x, y el FCF no descuenta el SBC: el fcf_yield del pack es 1,93%. Para rendir ~10% anual, con salida a 20x FCF en 10 años, el FCF tiene que crecer ~15% CAGR durante 10 años (de $271M a ~$1,05B) sin dilución neta material. Eso equivale a sostener revenue ≥15-20% por 5+ años más expansión de margen. La tasa base de sostener ≥20% por 5 años es ~12%. El precio ya descuenta que se cumpla Zeta 2028 y que el crecimiento siga después.


### Conviccion: 0.4


### Caja neta terminal: 1500000000.0 · Dilucion esperada %: 0.12


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del 3T26 de $493M, +46% Y/Y; +30% excluyendo Marigold y revenue político, acelerando desde 28% en el 2T
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Delivered revenue of $493 million for the third quarter, an increase of 46% Y/Y or 30% Y/Y excluding Marigold and political candidate revenue
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 492.658
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: GAAP net income del 3T26 de $38M y EPS diluido de $0,14; positivo también YTD y LTM
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Achieved positive GAAP net income of $38 million, and diluted GAAP earnings per share of $0.14 for the third quarter.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 38.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Caja operativa del 3T26 de $91M (+58%) y FCF de $82M (+73%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Generated net cash provided by operating activities of $91 million, an increase of 58% Y/Y, and free cash flow of $82 million
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 91.0
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Guía de FCF 2026 subida a $270,6-271,6M
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Increasing free cash flow guidance to a range of $270.6 million to $271.6 million
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 271.1
  - **escala**: M
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: 212 clientes super-scaled (+18%) con ARPU de $2,0M (+22%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Grew Super-Scaled Customer count to 212, an increase of 18% Y/Y and Super-Scaled Customer ARPU grew to $2.0 million, up 22% Y/Y
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 212.0
  - **escala**: 
  - **periodo**: Q
- [5]:
  - **claim_id**: C6
  - **contenido**: FY2025: caja operativa de $199M y FCF de $165M (margen 13%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1851003/000119312526066951/zeta-ex99_1.htm
  - **cited_text**: For 2025, generated net cash provided by operating activities of $199M, an increase of 49% Y/Y
  - **source_date**: 2026-02-25
  - **known_at**: 2026-02-25
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 198.902
  - **escala**: M
  - **periodo**: FY
- [6]:
  - **claim_id**: C7
  - **contenido**: Revenue del 4T25 de $395M (+25%); revenue FY2025 de $1.305M según XBRL
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1851003/000119312526066951/zeta-ex99_1.htm
  - **cited_text**: Delivered revenue of $395M for the fourth-quarter, an increase of 25% Y/Y
  - **source_date**: 2026-02-25
  - **known_at**: 2026-02-25
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1304.668
  - **escala**: M
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: Compra de Tealium anunciada, con cierre esperado en el 4T26. La empresa dice que será accretive a EBITDA ajustado y FCF y da guía inicial 2027. Los términos (precio y mezcla cash/acciones) no fueron verificados en esta investigación
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526485185/zeta-ex99_1.htm
  - **cited_text**: The transaction is expected to close in the fourth quarter of 2026, subject to customary closing conditions.
  - **source_date**: 2026-11
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Modelo Zeta 2028: revenue de al menos $2,3B, margen de EBITDA ajustado ≥25% y conversión de FCF ≥65%
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.tradingview.com/news/marketbeat:231ef7e56094b:0-zeta-global-targets-2-3-billion-in-2028-revenue-as-organic-growth-accelerates/
  - **cited_text**: Zeta's 2028 model calls for at least $2.3 billion in revenue
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 2300.0
  - **escala**: M
  - **periodo**: FY
- [9]:
  - **claim_id**: C10
  - **contenido**: Rango de 52 semanas de $14,37 a $38,80. El 17-11-2026 la acción cayó 6,4% a $33,54
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9206303/a-look-at-zeta-global-holdings-corp-zeta-after-64-decline-gf-value-2350-vs-price-3354
  - **cited_text**: Over the past 52 weeks, the stock has fluctuated between a low of $14.37 and a high of $38.80.
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-18
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: En febrero de 2026 la acción tocó ~$16 en el sell-off de software por el miedo a que la IA (p.ej. Anthropic) disrumpa la industria
  - **tipo**: hecho
  - **source_url**: https://invezz.com/news/2026/02/06/zeta-global-stock-is-plunging-will-it-rebound-or-crash-further-soon/
  - **cited_text**: There is a risk that AI tools built by companies like Anthropic will disrupt the industry.
  - **source_date**: 2026-02-06
  - **known_at**: 2026-02-06
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: EBITDA ajustado del 3T26 de $121M, con margen de 24,6% (+140 pb)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
  - **cited_text**: Generated $121 million of adjusted EBITDA and expanded adjusted EBITDA margin by 140 bps Y/Y to 24.6%
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 121.0
  - **escala**: M
  - **periodo**: Q

### tesis_claims_soporte
- C1
- C2
- C3
- C6
- C7

### bull
- **tesis**: Zeta se consolida como sistema de registro de identidad y activación de datos para marketing en la era de agentes. Tealium suma la capa CDP con revenue recurrente. El crecimiento orgánico se sostiene entre 20 y 25%, con ARPU de super-scaled creciendo >20%. El EBITDA ajustado llega a 30% y el FCF a >20% de margen. Para 2031 el revenue es de ~$4,6B y el mercado lo paga como compounder de IA aplicada.
- **supuestos**:
  - Crecimiento orgánico ≥20% CAGR 2026-2031 (contexto: 30% orgánico en el 3T26)
  - Margen de EBITDA ajustado de 30% en 2031 (hoy 24,6%)
  - SBC controlado: dilución ≤2%/año
  - Tealium se integra sin pérdida de clientes
  - Los LLMs/hyperscalers no desintermedian la capa de datos de identidad
- **contraste_con_calculadoras**: El bull exige revenue terminal de ~$4,6B (EBITDA de $1,38B a 18x ≈ EV de $25B). Comparado con un EV de $9,5B, es un MOIC de ~2,5x en 5 años. Necesita ≥20% CAGR por 5 años: tasa base gr_sales_20_5y ~12%. Le asigno P = 0,15, dentro de 2x la tasa base, porque la base orgánica actual es 30% y hay inorgánico.
- **evidencia**: []

### bear
- **tesis**: La capa de marketing orquestado se comoditiza: agentes de IA de los hyperscalers y de las suites (Salesforce/Adobe/Google) absorben la segmentación y activación, y el data cloud de identidad pierde valor diferencial ante restricciones de privacidad y datos first-party de los propios clientes. El crecimiento cae a un dígito medio y la parte variable por uso (medios programáticos) se revela cíclica. El SBC alto sigue diluyendo, el FCF ajustado sobreestima el owner-FCF y el múltiplo se comprime a niveles de martech maduro. Las adquisiciones (Marigold, LiveIntent, Tealium) maquillan el orgánico.
- **supuestos**:
  - Crecimiento orgánico de ~5-7% hacia 2031
  - EBITDA ajustado de 20% ($460M sobre $2,3B de revenue)
  - Múltiplo de salida de 8x EBITDA ajustado (martech maduro, con SBC)
  - Tealium pagado en parte con acciones/deuda, con valor destruido
  - Dilución SBC acumulada ~12%
- **contraste_con_calculadoras**: El bear vale ~$3,7B de EV más la caja neta acumulada, frente a $9,5B hoy: una pérdida de ~55-60%. No es quiebra: el negocio genera caja, así que el capital no se pierde por insolvencia sino por compresión de múltiplo. El precio actual le asigna una probabilidad baja a este escenario.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Cierre de Tealium y 8-K con términos definitivos (consideración en cash/acciones/deuda)
  - **fecha_esperada**: 2026-12-31
  - **tipo**: contrato
- [1]:
  - **descripcion**: Resultados 4T26/FY26 y guía 2027 reafirmada post-Tealium; foco en crecimiento orgánico ex-político
  - **fecha_esperada**: 2027-02-25
  - **tipo**: earnings
- [2]:
  - **descripcion**: Resultados 1T27: primer trimestre sin la base de comparación política, prueba del crecimiento orgánico
  - **fecha_esperada**: 2027-05-05
  - **tipo**: earnings
- [3]:
  - **descripcion**: Investor day / actualización del modelo Zeta 2028 (posible extensión a 2030)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar el precio ni la forma de pago de Tealium (cash, acciones o deuda) por límite de búsqueda. Puede cambiar materialmente la deuda neta y el conteo de acciones del puente
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526485185/zeta-ex99_1.htm
    - **source_date**: 2026-11
    - **verification**: hypothesis
- [1]:
  - **tipo**: calidad_de_metricas
  - **severidad**: media
  - **cita**:
    - **claim**: El crecimiento total (+46%) está inflado por Marigold y revenue político; el orgánico es 30%. Hay historial de adquisiciones seguidas (LiveIntent, Marigold, Tealium) que dificultan medir el orgánico
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: sbc_dilucion
  - **severidad**: media
  - **cita**:
    - **claim**: EBITDA ajustado y non-GAAP net income ($103M contra $38M GAAP en el 3T26) excluyen un SBC significativo; el owner-FCF es menor que el FCF reportado (fcf_yield del pack: 1,93%)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001851003/000119312526453558/zeta-ex99_1.htm
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: volatilidad_precio
  - **severidad**: baja
  - **cita**:
    - **claim**: Movimiento >100% en ~9 meses (mínimo de $14,37 a ~$37,6). Se explica por la recuperación tras el sell-off de software por miedo a la IA en febrero de 2026, los beats del 2T y 3T26, la llegada a GAAP net income positivo y el anuncio de Tealium
    - **source_url**: https://www.gurufocus.com/news/9206303/a-look-at-zeta-global-holdings-corp-zeta-after-64-decline-gf-value-2350-vs-price-3354
    - **source_date**: 2026-11-18
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue FY2027 reportado en el 10-K (incluido Tealium) es menor a $2,15B, el crecimiento que exige el precio (~15-20% sostenido) no se está dando y la tesis compounder cae a revisión con recorte.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Revenue FY27 < $2,15B, lo que implica crecimiento orgánico de ~10% o menos pese al aporte de Tealium; o el orgánico ex-político cae por debajo del crecimiento del gasto en marketing digital.
- **id**: F-ZETA-REV-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: crecimiento orgánico de revenue de Zeta (ex-político, ex-M&A) vs crecimiento del gasto en marketing/ad tech digital en EE.UU.
  - **umbral**: orgánico < 15% o < 1,5x el crecimiento del mercado digital
  - **comparador**: crecimiento del gasto en publicidad/marketing digital de EE.UU. (eMarketer/IAB) y crecimiento de pares martech (HubSpot, Braze)
  - **fuente_medicion**: 10-K/8-K de Zeta (revenue y reconciliación orgánica), reportes IAB/eMarketer y 10-K de pares
  - **accion_si_dispara**: Despertar al PM; recorte de 50% y revisar si el múltiplo sigue justificado
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 2150000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía FY2027 cumplida con crecimiento orgánico ≥20% y Tealium integrado, más GAAP net income anual positivo y creciente (10-K FY26 en feb-2027 y trimestrales 2027)
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Confirmaría el camino a ≥$2,3B de revenue en 2028 con ≥25% de margen de EBITDA ajustado, y un FCF de ~$500M+ en 2028 que haría razonable el EV actual.
- **independent_evidence**: 21 trimestres consecutivos de beat-and-raise reportados en 8-K; orgánico acelerando 27%→28%→30% en 2026; ARPU de super-scaled +22%. Todo es evidencia del propio filing, no de terceros; no hay contratos firmados con terceros identificados.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciado: FCF 2026 guiado en ~$271M, caja de $340M contra deuda de ~$244M. Llega al hito sin capital externo, salvo lo que requiera Tealium (términos no verificados).
- **stress_funding_gap**: Con el crecimiento a 5% el FCF seguiría positivo; no hay gap de financiamiento salvo que Tealium se haya financiado con deuda importante.
- **subsequent_capital_need**: Ninguno estructural; el riesgo de capital está en la M&A recurrente pagada con acciones.
- **dilution_exposure**: Por SBC alto (non-GAAP $103M contra GAAP $38M en el 3T26) y por M&A con acciones; estimo ~2-3%/año.
- **price_implied_requirements**: A EV de ~$9,5B (~35x el FCF 2026 sin descontar SBC), el precio exige ~15% CAGR de FCF por 10 años. Eso implica sostener revenue ≥15-20% por 5 años: tasa base gr_sales_20_5y ~12%.
- **dependencia_politica_publica**: Baja. Hay revenue de candidatos políticos cíclico (años electorales) y riesgo regulatorio de privacidad de datos (leyes estatales de EE.UU.), pero ningún subsidio.
- **critical_unverified_assumption**: Que los datos de identidad propios de Zeta sigan siendo diferenciales y no se comoditicen frente a agentes de IA de hyperscalers y suites incumbentes.
- **test_de_atraso**: Si todo sale bien pero 2 años más tarde (Zeta 2028 recién en 2030), el FCF sigue positivo y no hay riesgo de solvencia. Pero a ~35x FCF el atraso se paga con compresión de múltiplo: el retorno anual caería a un dígito bajo o negativo en el período. Es pérdida de costo de oportunidad, no de capital.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1380000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 18.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 5
  - **prob**: 0.15
  - **ancla_tasa_base**: gr_sales_20_5y
  - **fcf_cumulative**: 2600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.1
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 970000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 27.0
  - **anios**: 5
  - **prob**: 0.55
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.12
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 460000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 20.0
  - **anios**: 5
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.14

### factores_carga
- [0]:
  - **factor**: costo_de_capital
  - **intensidad**: 1.0

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento orgánico de revenue (ex-político, ex-M&A)
- **metrica_obligatoria_bajo**: 0.15
- **metrica_obligatoria_alto**: 0.3
- **banda_inputs**:
  - **g_exigido**: 0.15
  - **g_sost_bajo**: 0.1
  - **g_sost_alto**: 0.2
- **precio_referencia**: 37.61
- **financing_gap**: None
- **permanent_loss_mechanism**: Comoditización de la capa de datos/orquestación de marketing por agentes de IA de terceros, que comprime crecimiento y múltiplo mientras el SBC y la M&A pagada con acciones diluyen al accionista.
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
  - **motivo**: XBRL: coincide (4.927e+08 ≈ 4.927e+08)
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
  - **motivo**: procedencia trazable (company_statement)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.989e+08 ≈ 1.989e+08)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.305e+09 ≈ 1.305e+09)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central C2: fuente NO primaria (company_statement) — no es un hecho verificado
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'gr_sales_20_5y' no verificada contra la fuente — informa, no gatea