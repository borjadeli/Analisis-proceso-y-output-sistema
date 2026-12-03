# ENS — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** UPS y baterías de respaldo · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-03 · **Conocido hasta:** 2026-11-12 · **Visto hasta:** None


## Tesis (resumen de la ficha)

EnerSys (ENS) fabrica baterías industriales (sobre todo de plomo-ácido TPPL, cada vez más litio), sistemas de energía y electrónica de potencia. Tiene tres patas: Network & Infrastructure (telecom, cable y baterías para UPS de data centers), Motive (autoelevadores) y Precision/Specialty (defensa y aeroespacial). Es un industrial maduro y rentable. Vendió $3.75B en FY26 (+3.7%) y no quema caja: el flujo de operaciones fue $548M contra capex de $80M. Además recompra acciones (−2.3% de acciones en 12 meses). Cuello de data centers: ENS NO controla el UPS. Lo diseñan e integran Vertiv, Eaton y Sch

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.0
- **deuda_neta**: 510686000.0
- **acciones**: 35586729.0
- **caja**: 275500000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 296.1585, 'base': 168.5829, 'bear': 80.0668}, 'e_v': 178.3478, 'precio': 140.22, 'retorno_esperado': 0.0493, 'perdida_bear': -0.429, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $88.67; hoy $140.22 (retorno esperado 5%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 850000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 5
  - **prob**: 0.25
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 620000000.0
  - **multiplo_salida**: 10.5
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 420000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 5
  - **prob**: 0.25
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None

### Falsadores (ficha)
- [0]:
  - **id**: ENS captura el ciclo de energía para dat
  - **afirmacion**: ENS captura el ciclo de energía para data centers: las ventas de su segmento Network & Infrastructure crecen a un ritmo comparable al de los integradores de UPS.
  - **metrica**: ENS captura el ciclo de energía para data centers: las venta
  - **operador**: None
  - **umbral**: None
  - **fecha_limite**: 2027-06-30
  - **tipo**: BLANDO
  - **consecuencia**: REVISION
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 88.6704
- **recorte**: 121.3805
- **salida**: 201.5605

### Factores de carga



---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-03


### Negocio y posicion en el cuello
EnerSys (ENS) fabrica baterías industriales (sobre todo de plomo-ácido TPPL, cada vez más litio), sistemas de energía y electrónica de potencia. Tiene tres patas: Network & Infrastructure (telecom, cable y baterías para UPS de data centers), Motive (autoelevadores) y Precision/Specialty (defensa y aeroespacial). Es un industrial maduro y rentable. Vendió $3.75B en FY26 (+3.7%) y no quema caja: el flujo de operaciones fue $548M contra capex de $80M. Además recompra acciones (−2.3% de acciones en 12 meses). Cuello de data centers: ENS NO controla el UPS. Lo diseñan e integran Vertiv, Eaton y Schneider, que eligen la batería y negocian precio. ENS es un proveedor de componentes con buena posición en VRLA/TPPL de alto rendimiento. Captura valor si (a) sostiene la ventaja de plomo-TPPL en confiabilidad, costo y reciclabilidad frente al litio, y (b) la relocalización a EE.UU. (México → plantas en EE.UU., 45X, aranceles) le da ventaja frente a importados asiáticos. El riesgo estructural es que el respaldo de los data centers migre a litio (Samsung SDI, LG, CATL) o a BBU integrados en el rack, que capturan los integradores o los fabricantes de celdas. El crecimiento del sector data center no se traslada 1:1: es una porción minoritaria de las ventas totales, y la compañía creció apenas +4.8% en Q1 FY27 aunque las órdenes de data center subieron más de 80%. Estado del cuello: promesa.


### Valuacion que exige el precio
Market cap de $6.04B y EV de ~$6.5B (deuda LP $1.01B, caja $0.53B). Sobre owner FCF FY26 de ~$468M (flujo de operaciones $548M − capex $80M) el precio paga ~13–14x FCF del equity, unos ~7% de FCF yield. Pero ese FCF incluye el crédito 45X, que por la guía (EPS ajustado sin 45X de ~$2 vs $3.66 con 45X en Q1) representa una porción grande de la ganancia. Sin 45X, el precio exige ~20x+ ganancias normalizadas. Eso equivale a un crecimiento de EBITDA de ~7–9% anual por 5 años y que el 45X se sostenga o se reemplace con margen genuino del ciclo data center/defensa. No exige hipercrecimiento, pero sí que el margen récord no revierta.


### Conviccion: 0.45


### Caja neta terminal: 300000000.0 · Dilucion esperada %: 0.0


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ventas netas FY2026 (cierre 31-mar-2026) de $3,751.4M vs $3,617.6M en FY2025 (+3.7%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000119312526294525/d29774dars.pdf
  - **cited_text**: Net sales 3,751,376 3,617,579 3,581,871
  - **source_date**: 2026-06-01
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3751376000.0
  - **escala**: 
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Ganancia neta atribuible FY2026 de $293.6M, por debajo de los $363.7M de FY2025.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000119312526294525/d29774dars.pdf
  - **cited_text**: Net earnings attributable to EnerSys stockholders $ 293,557 $ 363,735 $ 269,096
  - **source_date**: 2026-06-01
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 293557000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Ventas Q1 FY2027 (cerrado el 5-jul-2026) de $935.6M, +4.8% a/a.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000162828026056208/ens-20260705.htm
  - **cited_text**: Delivered net sales of $936M, up +5%
  - **source_date**: 2026-08-12
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 935641000.0
  - **escala**: 
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Resultado operativo FY2026 de $426.5M y flujo de operaciones de $547.6M con capex de $80.1M. Genera caja (owner FCF ≈ $468M antes de dividendos y recompras).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000119312526294525/d29774dars.pdf
  - **cited_text**: Consolidated Statements of Income ... Fiscal year ended March 31, 2026
  - **source_date**: 2026-06-01
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 547596000.0
  - **escala**: 
  - **periodo**: FY
- [4]:
  - **claim_id**: C5
  - **contenido**: Recompra continua: entre el 6-jul y el 7-ago-2026 recompró 249,893 acciones por ~$50M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000162828026056208/ens-20260705.htm
  - **cited_text**: Between July 6, 2026 and August 7, 2026, the Company repurchased 249,893shares for approximately $ 50,042.
  - **source_date**: 2026-08-12
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 36065224.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Según la compañía, las órdenes de data center crecieron más de 80% a/a en Q1 FY27, con visibilidad plurianual para el negocio de plomo.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.theglobeandmail.com/investing/markets/stocks/ENS/pressreleases/3939874/enersys-ens-q1-2027-earnings-call-transcript/
  - **cited_text**: Data Center Orders -- Increased over 80% compared to the prior year, providing multiyear visibility for the lead-based business.
  - **source_date**: 2026-08-19
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Ventas del segmento Network & Infrastructure Solutions en Q1 FY27 de $428.3M, +9.4%, impulsadas por electrónica de potencia y data centers.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/08/19/enersys-ens-q1-2027-earnings-call-transcript/
  - **cited_text**: Network & Infrastructure Solutions Revenue -- $428.3 million, up 9.4% reflecting strong demand for power electronics and data center solutions.
  - **source_date**: 2026-08-19
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 428.3
  - **escala**: M
  - **periodo**: Q
- [7]:
  - **claim_id**: C8
  - **contenido**: La compañía guía a un EPS ajustado excluyendo 45X de $1.95–2.05 para el trimestre siguiente: el crédito 45X es una porción relevante de las ganancias reportadas (EPS ajustado Q1 con 45X: $3.66).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.aol.com/articles/enersys-ens-q1-2027-earnings-234407000.html
  - **cited_text**: Excluding 45X, we expect adjusted diluted EPS of $1.95 to $2.05 per share
  - **source_date**: 2026-08-19
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: Q
- [8]:
  - **claim_id**: C9
  - **contenido**: La planta de litio recibió una subvención de $150M (según el call).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/08/19/enersys-ens-q1-2027-earnings-call-transcript/
  - **cited_text**: lithium facility gets $150M grant
  - **source_date**: 2026-08-19
  - **known_at**: 2026-11-03
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 150.0
  - **escala**: M
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Apalancamiento neto de 0.8x EBITDA y $60M devueltos a accionistas en Q1 FY27. Dividendo aumentado 10% a $0.2875.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000162828026056216/ex992_dividendx1qfy27.htm
  - **cited_text**: approved an increase to its quarterly cash dividend of 10% to $0.2875 per share
  - **source_date**: 2026-08-12
  - **known_at**: 2026-11-03
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Resultados de Q2 FY27 (período cerrado el 4-oct-2026) se publican el 11-nov-2026 después del cierre.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investor.enersys.com/news/news-details/2026/EnerSys-Announces-Date-of-Second-Quarter-Fiscal-2027-Financial-Results-Release-and-Conference-Call/default.aspx
  - **cited_text**: will release its second quarter fiscal 2027 financial results for the period ended October 4, 2026, after the market close on Wednesday, November 11, 2026
  - **source_date**: 2026-10-21
  - **known_at**: 2026-11-03
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Inferencia: EV ≈ $6.04B de market cap + $1.01B de deuda − $0.53B de caja ≈ $6.5B, ~12.6x un EBITDA FY26 estimado de ~$515M (resultado operativo $426M + D&A estimada ~$90M), con 45X incluido. Excluyendo 45X, el múltiplo sería sustancialmente mayor.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000119312526294525/d29774dars.pdf
  - **cited_text**: Net sales 3,751,376
  - **source_date**: 2026-06-01
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 426460000.0
  - **escala**: 
  - **periodo**: FY

### tesis_claims_soporte
- C1
- C3
- C4
- C8

### bull
- **tesis**: Data centers (órdenes +80%), defensa y relocalización a EE.UU. convierten a ENS en el proveedor doméstico preferido de baterías TPPL y electrónica de potencia. La mezcla de precio/producto sostiene márgenes brutos récord, N&I crece de dos dígitos, y el FCF financia recompras (−2%/año de acciones). El EBITDA llega a ~$850M en FY31 y el mercado lo re-rateá como 'infraestructura de energía' (13x).
- **supuestos**:
  - Ventas N&I crecen ≥10% anual por 5 años gracias a data center + telecom
  - El margen EBITDA sube de ~14% a ~17% y se sostiene aun con la reducción gradual del 45X
  - El plomo-TPPL retiene una cuota relevante en el respaldo de UPS frente al litio
  - La planta de litio en EE.UU. arranca sin sobrecosto relevante
- **contraste_con_calculadoras**: EBITDA $850M × 13x = EV $11B, más caja neta terminal de +$0.3B ≈ equity $11.3B vs $6.04B hoy: MOIC ~1.9x en 5 años con menos acciones. Exige expansión sostenida de margen por 5 años (tasa base margin_expand_5y ~20%). Le asigno P(bull)=0.25, cercano a la tasa base.
- **evidencia**: []

### bear
- **tesis**: ENS es un fabricante de baterías de plomo maduro con un pico cíclico de márgenes inflado por un subsidio. El 45X (política pública) se reduce o lo restringen. El respaldo de data centers migra a litio y BBU integrados donde ENS no es líder. Los integradores de UPS (Vertiv/Eaton/Schneider) capturan el valor del cuello. Motive (autoelevadores) e industrial siguen débiles. Las ventas ya crecen apenas ~4–5% aunque las órdenes de data center suban 80%: la porción data center es demasiado chica para mover la aguja.
- **supuestos**:
  - El 45X baja o desaparece hacia el final de la década y el EBITDA normalizado cae a ~$420M
  - Los márgenes brutos récord revierten hacia el promedio histórico (~25–27%)
  - Crecimiento de ventas de 0–3% anual
  - El múltiplo se comprime a 8x, típico de fabricantes de baterías de plomo/industriales de bajo crecimiento
- **contraste_con_calculadoras**: EBITDA $420M × 8x = EV $3.4B, más caja neta de +$0.3B ≈ $3.7B vs $6.04B: −39%. No hay riesgo de financiación (genera caja y el apalancamiento es de 0.8x), así que el downside es de múltiplo y margen, no de dilución.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q2 FY27: crecimiento de N&I, conversión de órdenes de data center en ventas, margen bruto ex-45X
  - **fecha_esperada**: 2026-11-11
  - **tipo**: earnings
- [1]:
  - **descripcion**: 10-K FY27 y guía FY28: crecimiento de ventas vs órdenes de data center, cuantificación del 45X
  - **fecha_esperada**: 2027-05-31
  - **tipo**: earnings
- [2]:
  - **descripcion**: Avance y arranque de la planta de litio en EE.UU. con subvención de $150M
  - **fecha_esperada**: 2027-12-31
  - **tipo**: capacidad
- [3]:
  - **descripcion**: Cambios regulatorios al crédito 45X (reducción gradual / reglas de entidad extranjera)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: dependencia_subsidio
  - **severidad**: alta
  - **cita**:
    - **claim**: La guía de EPS ajustado sin 45X (~$1.95–2.05) es muy inferior al EPS ajustado reportado con 45X ($3.66 en Q1): una porción grande de las ganancias depende de un crédito fiscal federal.
    - **source_url**: https://www.aol.com/articles/enersys-ens-q1-2027-earnings-234407000.html
    - **source_date**: 2026-08-19
    - **verification**: company_statement
- [1]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar la trayectoria de precio de los últimos 6 meses (búsquedas agotadas). La suba en el día de resultados de Q1 (+9%) sugiere un re-rating relevante, pero no puedo confirmar ni explicar un movimiento >30%.
    - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-enersys-beats-q1-2026-forecasts-as-stock-jumps-9-93CH-4858432
    - **source_date**: 2026-08-12
    - **verification**: media_report
- [2]:
  - **tipo**: captura_de_valor
  - **severidad**: media
  - **cita**:
    - **claim**: Órdenes de data center +80% pero ventas totales apenas +4.8%: el data center es una porción minoritaria y ENS es proveedor de componentes de los integradores de UPS.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000162828026056208/ens-20260705.htm
    - **source_date**: 2026-08-12
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: calidad_de_ganancias
  - **severidad**: baja
  - **cita**:
    - **claim**: La ganancia neta FY26 cayó a $293.6M desde $363.7M en FY25 aunque las ventas subieron 3.7%.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001289308/000119312526294525/d29774dars.pdf
    - **source_date**: 2026-06-01
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: ENS captura el ciclo de energía para data centers: las ventas de su segmento Network & Infrastructure crecen a un ritmo comparable al de los integradores de UPS.
- **fecha_limite**: 2027-06-30
- **que_lo_mataria**: Que el 10-K FY27 (ejercicio cerrado en mar-2027) muestre ventas de N&I creciendo <5% a/a mientras Vertiv reporta crecimiento orgánico de ventas >15% en su año 2026. Significaría que el cuello lo capturan los integradores o el litio, no ENS.
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento a/a de ventas del segmento N&I de ENS vs crecimiento orgánico de ventas de Vertiv
  - **umbral**: N&I <5% a/a con Vertiv >15% orgánico
  - **comparador**: Vertiv Holdings (VRT), líder en infraestructura eléctrica/UPS de data center
  - **fuente_medicion**: 10-K FY27 de EnerSys (segment reporting) y 10-K 2026 de Vertiv, ambos en sec.gov
  - **accion_si_dispara**: Reclasificar ENS como industrial cíclico sin exposición capturable al cuello. Sacarla del cluster dc_power y valuarla con múltiplo de baterías de plomo (~8x EBITDA).
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: None
- **operador**: None
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: REVISION

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Conversión de las órdenes de data center (+80%) en crecimiento de ventas de N&I de dos dígitos con margen bruto ex-45X sostenido, visible en los resultados de Q2–Q4 FY27 y el 10-K FY27
- **months_to_inflection**: 7
- **fundamental_impact_if_successful**: Demostraría crecimiento orgánico de EBITDA independiente del 45X, y justificaría un múltiplo de 11–13x en lugar de 8x
- **independent_evidence**: La demanda de infraestructura eléctrica para data centers es observable en los integradores (Vertiv, Eaton). Pero no hay evidencia independiente de la cuota de ENS: las órdenes +80% son declaración de la empresa.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Total: genera ~$470M/año de owner FCF, tiene $531M de caja y apalancamiento neto de 0.8x. Se autofinancia y recompra acciones.
- **stress_funding_gap**: Sin brecha aun sin 45X: el FCF sigue positivo. El riesgo es de valuación, no de liquidez.
- **subsequent_capital_need**: Bajo: capex de mantenimiento/crecimiento de ~$80–150M/año más la planta de litio parcialmente subvencionada
- **dilution_exposure**: Negativa: recompras netas, −2.3% de acciones en 12 meses
- **price_implied_requirements**: Con ~12.6x EV/EBITDA (incluyendo 45X), exige ~7–9% CAGR de EBITDA por 5 años y que no se revierta el margen. La expansión de margen sostenida 5 años la logra ~20% de las empresas (margin_expand_5y).
- **dependencia_politica_publica**: Alta: el 45X (IRA/OBBBA, bajo ley vigente pero con reducción gradual y reglas de entidad extranjera) explica una porción grande de las ganancias. La subvención de $150M para la planta de litio también es de origen público. Ambos son reversibles con un cambio de política.
- **critical_unverified_assumption**: Que el plomo-TPPL de ENS retenga cuota en el respaldo de UPS de data centers frente a litio/BBU, y que el margen ex-45X se sostenga
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el costo es moderado: la empresa genera caja, recompra acciones y paga dividendo, así que el inversor cobra ~6–7% de FCF yield mientras espera. El riesgo es que la demora coincida con la reducción gradual del 45X y comprima el múltiplo. Retorno anual plano a bajo, no pérdida de capital por dilución.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 850000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 17.0
  - **anios**: 5
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 620000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.5
  - **margen_terminal_pct**: 14.0
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 420000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 11.0
  - **anios**: 5
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 0.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None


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
  - **motivo**: XBRL: coincide (3.751e+09 ≈ 3.751e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.356e+08 ≈ 9.356e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.476e+08 ≈ 5.476e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.607e+07 ≈ 3.607e+07)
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
  - **motivo**: procedencia trazable (company_statement)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.265e+08 ≈ 4.265e+08)

### Flags de supervivencia


### Motivos / notas
- central C8: fuente NO primaria (media_o_busqueda) — no es un hecho verificado
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea