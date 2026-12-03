# CCJ — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-03-19 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Cameco (CCJ) es el mayor productor de uranio de Occidente con activos de primer nivel en Athabasca (Cigar Lake, McArthur River/Key Lake), tiene una participación en JV Inkai (Kazajistán), un segmento de servicios de combustible (UO2/UF6, conversión en Port Hope, uno de los pocos convertidores occidentales) y el 49% de Westinghouse (reactores AP1000 y servicios de combustible). Por qué ESTA empresa captura valor del cuello: (1) tiene minas de bajo costo y alta ley en una jurisdicción OCDE, y las utilities occidentales pagan prima de seguridad de suministro frente a Rusia y Kazajistán; (2) contr

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 104652455.28999996
- **acciones**: 435457978.0
- **caja**: 603001635.46
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 135.047, 'base': 85.0256, 'bear': 38.4149}, 'e_v': 81.0467, 'precio': 67.905, 'retorno_esperado': 0.036, 'perdida_bear': -0.4343, 'horizonte': 5, 'exige_el_precio': 'rendir 12% a 5a pide ≤ $45.99; hoy $67.91 (retorno esperado 4%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3800000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 5
  - **prob**: 0.2
  - **fcf_cumulative**: 7000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2800000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: 4500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1500000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 5
  - **prob**: 0.3
  - **fcf_cumulative**: 2500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FY2027 reportado en el 
  - **afirmacion**: Si el revenue de FY2027 reportado en el 40-F (XBRL) es menor a US$2.200M (por debajo del nivel de FY2025 aunque el uranio de término sigue ≥US$85), la tesis de recontratación a precios más altos y captura del ciclo está rota.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 2200000000.0
  - **fecha_limite**: 2028-03-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 45.9881
- **recorte**: 55.159
- **salida**: 91.9107

### Factores de carga
- **demanda_nuclear**: 1.0
- **precio_commodity**: 0.5
- **ai_datacenter_capex**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Cameco (CCJ) es el mayor productor de uranio de Occidente con activos de primer nivel en Athabasca (Cigar Lake, McArthur River/Key Lake), tiene una participación en JV Inkai (Kazajistán), un segmento de servicios de combustible (UO2/UF6, conversión en Port Hope, uno de los pocos convertidores occidentales) y el 49% de Westinghouse (reactores AP1000 y servicios de combustible). Por qué ESTA empresa captura valor del cuello: (1) tiene minas de bajo costo y alta ley en una jurisdicción OCDE, y las utilities occidentales pagan prima de seguridad de suministro frente a Rusia y Kazajistán; (2) contrata a largo plazo con mecanismos de precio que tienen pisos y techos escalados, así que captura el precio de término (~US$90-99/lb) con retardo y amortiguado; (3) es la única con exposición integrada a mina + conversión + diseño de reactor. Riesgos estructurales para la captura: los techos de los contratos limitan el upside si el precio se dispara, la oferta nueva de NexGen/Denison en Athabasca y de los ISR de EE.UU. (UEC, UUUU) puede liberar el cuello hacia 2029-2031, y en Westinghouse el valor lo pueden capturar los dueños de proyectos o el gobierno de EE.UU. en vez de Cameco. Ojo: el crecimiento del sector nuclear no equivale a crecimiento capturable por Cameco, porque el volumen está limitado por licencias y producción (guía 2026: Cigar 17,5-18 Mlb y McArthur 14-16,5 Mlb al 100%).


### Valuacion que exige el precio
A US$68,26: market cap ≈ US$29,7B, EV ≈ US$29,8B, 12,2x revenue y 36x gross profit (pack). Contra el EBITDA ajustado estimado con Westinghouse (~US$1,9B, estimación), el precio paga ~15-16x. Para justificar retorno de doble dígito, el precio exige que el EBITDA crezca ~10-15% anual por 5 años hasta ~US$2,8-3,8B, con uranio de término sostenido ≥US$85-90/lb y recontratación a precios más altos a medida que vencen los contratos viejos, y que Westinghouse convierta pedidos de AP1000 en EBITDA creciente. Con el EBITDA plano en ~US$1,9-2,0B, el precio de hoy implica 15x perpetuo para un negocio cíclico, caro frente a mineros de mitad de ciclo (8-12x). La caída de 43% desde agosto comprimió el múltiplo pero no lo llevó a valor de mitad de ciclo.


### Conviccion: 0.45


### Caja neta terminal: 3800000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Cameco reportó el Q3 2026 (cerrado el 30-09-2026) con un desempeño acumulado del año 'según lo esperado' y declaró el dividendo anual el 30-10-2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex991.htm
  - **cited_text**: Cameco reports third quarter results: year-to-dateperformance as expected; nuclear industry fundamentals continue to strengthen
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [1]:
  - **claim_id**: C2
  - **contenido**: Q3 2026: ganancia neta consolidada de C$43M; el segmento uranio tuvo ganancias antes de impuestos de C$175M (en CAD, no comparable con el XBRL en USD del pack).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex992.htm
  - **cited_text**: Third quarter results included net earnings of $43 million ... third quarter earnings before taxes were $175 million
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Guía de producción 2026 (base 100%): Cigar Lake 17,5-18 Mlb, McArthur River/Key Lake 14-16,5 Mlb, servicios de combustible 13-14 MkgU; la empresa espera fuerte generación de caja.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1009001/000119312526139308/d711806dex991.pdf
  - **cited_text**: plan to produce between 17.5 million and 18 million pounds (100% basis) at Cigar Lake, between 14 million and 16.5 million pounds (100% basis) at McArthur River/Key Lake
  - **source_date**: 2026-03-19
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: En el MD&A del Q2 2026, Cameco presentó un marco de negocio actualizado para Westinghouse que reemplazó guías anteriores. Es un cambio material de las expectativas sobre el segmento.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex992.htm
  - **cited_text**: In our 2026 second quarter MD&A, we provided an updated business framework for Westinghouse that superseded
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: El proceso de renovación de licencia está en curso, con audiencias previstas para el Q4 2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex992.htm
  - **cited_text**: The relicensing process is underway and on track, with hearings scheduled for the fourth quarter of 2026.
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Q1 2026: Cameco recibió una distribución de US$49M de Westinghouse.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526205080/d103546dex992.htm
  - **cited_text**: of US$49 million from Westinghouse during the first quarter
  - **source_date**: 2026-05-05
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: La parte de Cameco en el EBITDA ajustado de Westinghouse fue de C$122M en el Q1 2026, contra C$92M en el Q1 2025.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.cameco.com/media/news/cameco-reports-2026-first-quarter-results
  - **cited_text**: In the first quarter of 2026, our share of Westinghouse's adjusted EBITDA was $122 million
  - **source_date**: 2026-05-05
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La acción cayó ~9,9% el 30-10-2026 tras reportar menores ganancias a 9 meses y acotar la guía de producción y ventas del año.
  - **tipo**: hecho
  - **source_url**: https://www.rttnews.com/3706729/cameco-stock-falls-10-after-lower-9-month-profit.aspx
  - **cited_text**: lower earnings for the first nine months of 2026 and a narrowed full-year production and sales outlook
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: CCJ perdió 43,3% desde el 24-08-2026; la caída del 20-11 coincidió con un sell-off de acciones ligadas a IA.
  - **tipo**: hecho
  - **source_url**: https://www.trefis.com/stock/ccj/articles/627836/what-sent-cameco-stock-lower-again/2026-11-23
  - **cited_text**: Cameco has lost 43.3% since August 24, 2026
  - **source_date**: 2026-11-23
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Uranio spot ~US$89,78/lb a fines de noviembre de 2026, levemente debajo de los US$91,55 de fines de octubre; el indicador de largo plazo tocó un récord de ~US$99/lb.
  - **tipo**: hecho
  - **source_url**: https://mugglehead.com/uranium-stocks/
  - **cited_text**: spot uranium at US$89.78 a pound at the end of November
  - **source_date**: 2026-12-03
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Revenue del último año fiscal ≈ US$2.439M (+10,9% interanual), contrastable contra el XBRL del pack.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1009001/000119312526116229/d34605d40f.htm
  - **cited_text**: Annual Report on Form 40-F of the Entity for the fiscal year ended December 31, 2025
  - **source_date**: 2026-03-19
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 2439441088.0
  - **escala**: 
  - **periodo**: FY
- [11]:
  - **claim_id**: C12
  - **contenido**: Deuda de largo plazo ≈ US$707,5M y liquidez ≈ US$603M: deuda neta cercana a cero.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1009001/000119312526116229/d34605d40f.htm
  - **cited_text**: Cameco Corporation's Consolidated Audited Financial Statements as of December 31, 2025 and 2024
  - **source_date**: 2026-03-19
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 602874794.56
  - **escala**: 
  - **periodo**: instant
- [12]:
  - **claim_id**: C13
  - **contenido**: En el Q2 2026 los precios de largo plazo del uranio llegaron a máximos de una década, y Westinghouse identifica 91 oportunidades de AP1000 en el mundo.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-cameco-q2-2026-misses-estimates-but-shares-rise-93CH-4828432
  - **cited_text**: Westinghouse remains a major strategic asset, with 91 AP1000 opportunities identified globally.
  - **source_date**: 2026-07-30
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: Se redujo la guía de capex porque algunos proyectos pasaron a después de 2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-cameco-misses-q3-2026-estimates-as-shares-fall-93CH-4989724
  - **cited_text**: Capital expenditure guidance: reduced as some projects moved beyond 2026.
  - **source_date**: 2026-11-01
  - **known_at**: 2026-12-03
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [14]:
  - **claim_id**: C15
  - **contenido**: EV ≈ US$29,8B contra un EBITDA ajustado estimado ≈ US$1,9B (incluye la parte proporcional de Westinghouse): ≈15-16x EV/EBITDA. Es estimación del analista, no un dato reportado.
  - **tipo**: estimacion
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex992.htm
  - **cited_text**: See Consolidated financial results on page 15
  - **source_date**: 2026-10-30
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C3
- C4
- C11
- C12

### bull
- **tesis**: El cuello de oferta occidental (sanciones a Rusia, límites de Kazajistán, años de subinversión) mantiene el uranio de término ≥US$95/lb hasta 2030. Cameco va reemplazando contratos firmados a US$50-70 por contratos a US$90-110 y, con producción estable de ~32-34 Mlb al 100% y costos fijos, la expansión de margen va casi entera a la última línea. Westinghouse convierte la cartera de AP1000 (91 oportunidades, empuje del gobierno de EE.UU.) en pedidos firmes, y la parte de Cameco en el EBITDA del segmento pasa de ~C$0,5B a >C$1B. La caída de 43% vino de rotación de factor (sell-off de IA) y no de los fundamentos: el spot sigue ~US$90 y el término está en récord.
- **supuestos**:
  - Uranio de término ≥US$95/lb promedio 2027-2031
  - Producción atribuible estable o en alza (sin fallas en Cigar/McArthur)
  - Westinghouse: ≥4-6 AP1000 firmes antes de 2029
  - EBITDA total (con Westinghouse) ~US$3,8B en 2031 a 14x
- **contraste_con_calculadoras**: El bull exige pasar de ~US$1,9B a ~US$3,8B de EBITDA en 5 años (~15% CAGR) más expansión de margen: ancla margin_expand_5y (~20%). Con P(bull)=0,20 no supera la tasa base. Escenario bull: EV ≈ US$53B más caja neta → MOIC ~1,9x en 5 años.
- **evidencia**: []

### bear
- **tesis**: Uranio es un commodity cíclico y el precio de hoy capitaliza el pico de la narrativa (IA + nuclear). La oferta responde: NexGen Rook I, Denison Phoenix, los reinicios de ISR en EE.UU. y Kazajistán normalizando su producción llevan el término a US$65-70/lb hacia 2029-2030. Al mismo tiempo los proyectos de reactores sufren los atrasos y sobrecostos típicos (tasa base mega_nuclear ~5%), así que Westinghouse no materializa pedidos al ritmo prometido; el cambio de su 'marco de negocio' en el Q2 2026 ya es una señal. Cameco vuelve a un EBITDA de ~US$1,5B, valuado como minero de mitad de ciclo (~10x): el valor justo queda por debajo de US$40/acción. Los resultados débiles del Q3 y el recorte de guía muestran que la ejecución operativa no está garantizada.
- **supuestos**:
  - Uranio de término cae a US$65-70/lb hacia 2029-2030
  - Westinghouse sin pedidos firmes de AP1000 nuevos en EE.UU. antes de 2029
  - EBITDA total ~US$1,5B en 2031, múltiplo 10x
  - Sin dilución: el balance aguanta (deuda neta ~0)
- **contraste_con_calculadoras**: El bear no es quiebra: caja neta ~0 y FCF positivo incluso a US$65/lb. El valor terminal ≈ el negocio actual sin el futuro: EV ~US$15B más ~US$2,5B de caja acumulada ≈ US$40/acción, −40% desde US$68. La pérdida es de múltiplo y ciclo, no de capital por dilución.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados FY2026 y guía 2027 (producción, contratación de largo plazo, marco de Westinghouse)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Audiencias de renovación de licencia programadas para el Q4 2026 y la decisión del regulador (CNSC)
  - **fecha_esperada**: 2027-03-31
  - **tipo**: regulatorio
- [2]:
  - **descripcion**: Pedidos firmes de AP1000 de Westinghouse en EE.UU./Europa (contratos EPC/ingeniería de largo plazo)
  - **fecha_esperada**: 2027-12-31
  - **tipo**: contrato
- [3]:
  - **descripcion**: Nuevos contratos de largo plazo de uranio y conversión a precios del ciclo actual (anunciados en reportes trimestrales)
  - **fecha_esperada**: 2027-05-05
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción cayó 43,3% desde el 24-08-2026. Lo explican parcialmente el resultado del Q3 y la guía acotada (−9,9% el 30-10) y el sell-off de IA de noviembre. No pude verificar en el filing el detalle del nuevo marco de Westinghouse ni la magnitud del recorte de guía, que podrían explicar el resto.
    - **source_url**: https://www.trefis.com/stock/ccj/articles/627836/what-sent-cameco-stock-lower-again/2026-11-23
    - **source_date**: 2026-11-23
    - **verification**: media_report
- [1]:
  - **tipo**: cambio_de_guia_westinghouse
  - **severidad**: media
  - **cita**:
    - **claim**: El marco de negocio actualizado de Westinghouse en el Q2 2026 reemplazó guías anteriores
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001009001/000119312526439858/d106072dex992.htm
    - **source_date**: 2026-10-30
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: recorte_de_guia_operativa
  - **severidad**: media
  - **cita**:
    - **claim**: Menores ganancias a 9 meses y guía de producción y ventas acotada para 2026
    - **source_url**: https://www.rttnews.com/3706729/cameco-stock-falls-10-after-lower-9-month-profit.aspx
    - **source_date**: 2026-10-30
    - **verification**: media_report
- [3]:
  - **tipo**: correlacion_factor_IA
  - **severidad**: baja
  - **cita**:
    - **claim**: La caída del 20-11-2026 coincidió con un sell-off de acciones de IA: la acción opera como proxy de capex de IA
    - **source_url**: https://www.trefis.com/stock/ccj/articles/627836/what-sent-cameco-stock-lower-again/2026-11-23
    - **source_date**: 2026-11-23
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue de FY2027 reportado en el 40-F (XBRL) es menor a US$2.200M (por debajo del nivel de FY2025 aunque el uranio de término sigue ≥US$85), la tesis de recontratación a precios más altos y captura del ciclo está rota.
- **fecha_limite**: 2028-03-31
- **que_lo_mataria**: Revenue FY2027 < US$2,2B, o un precio de término de uranio < US$75/lb sostenido a fin de 2027 (la vara externa económica): cualquiera de los dos invalida la normalización de mitad de ciclo que usa la banda.
- **id**: F-CCJ-REV-FY2027
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Precio de término (long-term) de U3O8, indicador mensual
  - **umbral**: < US$75/lb en el indicador de fin de mes de diciembre de 2027
  - **comparador**: Precio de término de largo plazo usado en la banda de mitad de ciclo (US$80-90/lb) y el récord actual de ~US$99/lb
  - **fuente_medicion**: Indicador mensual de precio de término de UxC / TradeTech (publicado también por Cameco en su web y en el MD&A trimestral)
  - **accion_si_dispara**: Despertar al PM: recalcular el valor de mitad de ciclo con el término a US$70 y recortar la posición al 50% si el precio está por encima de la nueva banda
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 2200000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Recontratación de largo plazo a precios del ciclo actual reflejada en la guía 2027 (precio realizado promedio en alza) más pedidos firmes de AP1000 de Westinghouse
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: El precio realizado sube US$10-15/lb sobre ~30 Mlb vendidas: +US$300-450M de EBITDA anual. Cada AP1000 firme suma EBITDA de ingeniería y combustible por varios años.
- **independent_evidence**: Uranio spot ~US$90/lb y término en récord ~US$99/lb (fuentes de mercado de noviembre 2026). Westinghouse identifica 91 oportunidades de AP1000. La demanda la sostienen utilities con calificación IG.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente financiado: deuda neta ~0 (US$603M de liquidez contra US$707M de deuda), FCF positivo y dividendo. No necesita capital externo para llegar al hito.
- **stress_funding_gap**: Ninguno a US$60-65/lb: las minas Tier-1 siguen generando caja. El riesgo es de múltiplo, no de financiamiento.
- **subsequent_capital_need**: Bajo: expansiones de vida útil (Cigar Lake) y posibles aportes a proyectos de Westinghouse, financiables con FCF.
- **dilution_exposure**: Mínima: dilución de 0% en 12 meses (pack) y sin convertibles, preferidas ni warrants materiales.
- **price_implied_requirements**: A ~15-16x EBITDA (estimado), el precio exige ~10-15% de CAGR de EBITDA por 5 años con expansión de margen (tasa base margin_expand_5y ~20%). Con EBITDA plano, el precio solo se sostiene con un múltiplo de pico de ciclo perpetuo.
- **dependencia_politica_publica**: Media: parte del upside de Westinghouse depende del apoyo del gobierno de EE.UU. a nuevos AP1000 (financiamiento federal anunciado, no obligado por ley). El negocio de uranio también se beneficia de las restricciones a importaciones rusas, que están en ley vigente.
- **critical_unverified_assumption**: Que el precio de término se sostenga ≥US$85/lb mientras Cameco recontrata, es decir, que la nueva oferta (NexGen, Denison, ISR de EE.UU., Kazajistán) no libere el cuello antes de 2030.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde: el balance aguanta sin dilución y el dividendo sigue, pero a 15x el costo de oportunidad es alto y el múltiplo puede comprimirse otro 20-30% mientras se espera. El retorno a 5 años cae a ~1-1,3x. Por eso el tamaño debería ser moderado pese a la calidad del activo.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: None
  - **anios**: 5
  - **prob**: 0.2
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 7000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 700000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: None
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 4500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 600000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: None
  - **anios**: 5
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 2500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 500000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: demanda_nuclear
  - **intensidad**: 1.0
- [1]:
  - **factor**: precio_commodity
  - **intensidad**: 0.5
- [2]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: valor_por_accion_mitad_de_ciclo_USD (EBITDA normalizado US$2,0-2,6B con término US$80-85/lb × 12-14x, deuda neta ~0, 435,5M acciones)
- **metrica_obligatoria_bajo**: 55.0
- **metrica_obligatoria_alto**: 83.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 55.0
  - **valor_mitad_ciclo_alto**: 83.0
- **precio_referencia**: 68.26
- **financing_gap**: None
- **permanent_loss_mechanism**: Que la nueva oferta de Athabasca/ISR/Kazajistán lleve el término a <US$65/lb y quedarse con Westinghouse en un ciclo de sobrecostos nucleares: el múltiplo y el EBITDA de pico se comprimen juntos y el valor de mitad de ciclo cae a <US$40 sin recuperación dentro del horizonte.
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
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (company_statement)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.439e+09 ≈ 2.439e+09)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: sin DataPoint de referencia en el pack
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [14]:
  - **claim_id**: C15
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central C1: fuente NO primaria (company_statement) — no es un hecho verificado
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- central C4: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea