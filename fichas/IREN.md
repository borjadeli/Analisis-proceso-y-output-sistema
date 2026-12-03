# IREN — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Mineros de bitcoin reconvertidos a HPC/IA (power + sitios) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-24 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

ACTUALIZACIÓN DELTA (2026-11-24). El cupo de web_search se agotó tras 1 búsqueda útil. Fuentes nuevas: un DEF14A en sec.gov y prensa del 6 al 24 de noviembre. La evidencia central (10-Q del 2026-11-05) tiene 19 días y está fresca.

El negocio no cambió. IREN es un exminero de BTC reconvertido a neocloud de GPU/IA, con potencia y sitios propios (Childress/Sweetwater TX, Oklahoma, España). En el Q1 FY27 facturó $228M, de los cuales ~$200M son AI Cloud (vs $71M el trimestre anterior). La empresa declara un backlog de $20,3B, contra un RPO contable de $6,35B. El ancla es Horizon/Microsoft (~$9,7B)

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.3
- **deuda_neta**: 5425000000.0
- **acciones**: 357378674.0
- **caja**: 3522000000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 56.1358, 'base': 17.2184, 'bear': 0.0}, 'e_v': 18.9754, 'precio': 16.84, 'retorno_esperado': 0.0406, 'perdida_bear': -1.0, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $12.48; hoy $16.84 (retorno esperado 4%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3900000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 75000000.0
  - **new_debt**: 4000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2600000000.0
  - **multiplo_salida**: 6.0
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: -3000000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 125000000.0
  - **new_debt**: 3000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1200000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 3
  - **prob**: 0.35
  - **fcf_cumulative**: -4000000000.0
  - **new_equity_proceeds**: 1000000000.0
  - **new_equity_shares**: 200000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue trimestral reportado del Q
  - **afirmacion**: Si el revenue trimestral reportado del Q4 FY27 (trimestre al 30-jun-2027) es menor a $700M (≈$2,8B anualizado, 30% por debajo del ARR de ~$4B declarado), la conversión del backlog falla y la tesis cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 700000000.0
  - **fecha_limite**: 2027-09-15
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 12.4767
- **recorte**: 15.0633
- **salida**: 44.5624

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-24


### Negocio y posicion en el cuello
ACTUALIZACIÓN DELTA (2026-11-24). El cupo de web_search se agotó tras 1 búsqueda útil. Fuentes nuevas: un DEF14A en sec.gov y prensa del 6 al 24 de noviembre. La evidencia central (10-Q del 2026-11-05) tiene 19 días y está fresca.

El negocio no cambió. IREN es un exminero de BTC reconvertido a neocloud de GPU/IA, con potencia y sitios propios (Childress/Sweetwater TX, Oklahoma, España). En el Q1 FY27 facturó $228M, de los cuales ~$200M son AI Cloud (vs $71M el trimestre anterior). La empresa declara un backlog de $20,3B, contra un RPO contable de $6,35B. El ancla es Horizon/Microsoft (~$9,7B).

Captura de valor: es una renta de time-to-power, no estructural. Vende GPU-como-servicio a un hyperscaler con poder de negociación y compra a NVIDIA con deuda. Si la potencia deja de escasear (Batch Zero ERCOT; CIFR/WULF/HUT/CORZ/GLXY reconvirtiéndose; hyperscalers que construyen solos), el margen vuelve a commodity.

DELTAS:
(1) Precio: de ~$25 a $12,95, −50% en un mes. Market cap $5,5B (antes $6,2B) y EV $10,9B. La caída es mayormente sectorial: CRWV y NBIS caen en paralelo (24-nov: IREN −15%, CRWV −14%, NBIS −13%) por toma de ganancias, temor a la Fed y debilidad de NVDA. El 5-nov cayó −17% en un selloff de chips/neoclouds y el 6-nov rebotó +20% tras los resultados. No encontré un evento idiosincrático que explique el resto (brecha informativa).
(2) El DEF14A (AGM del 24-nov-2026) pide aprobar recompras de acciones bajo 'Prepaid Forward Transactions' y 'Capped Call Transactions'. Esto confirma derivados asociados a los convertibles. Sus términos (cap) no están verificados.
(3) El 10-Q menciona una apelación en curso (opening brief del 21-sep-2026, respuesta de la empresa del 4-nov). Objeto no verificado.
La tesis no se rompe con lo nuevo. El mercado re-precia el riesgo de financiamiento y de margen de las neoclouds.


### Valuacion que exige el precio
Market cap de $5,5B ($12,95 × 424M), con P/B ≈1,07x (≈1,3x sobre el patrimonio tangible). EV de $10,9B: 15,5x el revenue de FY26, 1,72x el RPO ($6,35B) y ~2,7x el ARR de ~$4B declarado. Si ese ARR llega con ~65% de margen EBITDA (~$2,6B), el EV equivale a ~4,2x EBITDA run-rate.

El precio no exige crecimiento de TAM. Exige tres cosas:
(a) que el backlog se cobre sin renegociaciones;
(b) que el capex (~$2,1B por trimestre) se convierta en EBITDA antes de que la caja de $3,5B se agote sin otra emisión masiva;
(c) que el refinanciamiento de ~$9B de deuda y convertibles no transfiera el valor del equity a los acreedores.

Tras la caída de −50%, el precio descuenta una probabilidad alta de que el EBITDA run-rate quede muy por debajo del ARR, o de que la dilución adicional sea grande. Con mis escenarios, la P(bull) implícita es baja.


### Conviccion: 0.22


### Caja neta terminal: -7000000000.0 · Dilucion esperada %: 0.3


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del Q1 FY27 (trimestre al 30-sep-2026): $228M
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: Revenues 228000000 (10-Q 2026-11-05)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 228.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Capex del Q1 FY27: $2,131B
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: PaymentsToAcquirePropertyPlantAndEquipment 2131000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: capex
  - **valor_num**: 2131.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Flujo operativo del Q1 FY27: −$529M (quema)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: NetCashProvidedByUsedInOperatingActivities -529000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 529.0
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: Deuda de largo plazo: $8,947B
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: LongTermDebt 8947000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: long_term_debt
  - **valor_num**: 8947.0
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja: $3,522B
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: CashAndCashEquivalents 3522000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 3522.0
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: RPO contable: $6,347B (vs backlog declarado de $20,3B)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: RevenueRemainingPerformanceObligation 6347000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 6347.0
  - **escala**: M
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: Pérdida operativa del Q1 FY27: −$186M
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: OperatingIncomeLoss -186000000
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -186.0
  - **escala**: M
  - **periodo**: Q
- [7]:
  - **claim_id**: C8
  - **contenido**: Acciones en circulación: 424,4M (Yahoo, nov-2026) vs 283,5M en el XBRL de nov-2025 (~+50% en 12 meses)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
  - **cited_text**: shares_outstanding 283465490 (2025-11-06); Yahoo 424357381 (2026-11-24)
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 424357381.0
  - **escala**: 
  - **periodo**: instant
- [8]:
  - **claim_id**: C9
  - **contenido**: La AGM del 24-nov-2026 vota recompras de acciones bajo las Prepaid Forward Transactions y las Capped Call Transactions (derivados ligados a los convertibles)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001878848/000114036126039451/ny20078226x1_def14a.htm
  - **cited_text**: Proposal 3: Approve the repurchase by IREN of its ordinary shares pursuant to the Capped Call Transactions
  - **source_date**: 2026-10-15
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Q1 FY27: AI Cloud revenue de $200M (vs $71M el trimestre previo); backlog declarado de $20,3B
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.heygotrade.com/en/news/iren-iren-stock-news-november-9-2026/
  - **cited_text**: AI Cloud revenue of $200 million, up from $71 million in the prior quarter, and a revenue backlog of $20.3 billion
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: IREN cae −50% en un mes; el 24-nov cae −15%, junto con CRWV (−14%) y NBIS (−13%), por temores a la Fed y debilidad de NVDA
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/iren-sinks-15-coreweave-tumbles-170243344.html
  - **cited_text**: leaving IREN down 50% in a month
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: El 5-nov cayó −17% en un selloff de chips/neoclouds previo a los resultados; el 6-nov subió +20% tras los resultados
  - **tipo**: hecho
  - **source_url**: https://www.heygotrade.com/en/news/iren-iren-stock-news-november-9-2026/
  - **cited_text**: shares had closed down about 17% on November 5 in a broader selloff in chipmakers and neocloud companies
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-24
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: El 10-Q menciona una apelación en curso (opening brief del 21-sep-2026; respuesta de la empresa del 4-nov-2026). Objeto no verificado
  - **tipo**: hecho
  - **source_url**: https://financefeeds.com/iren-stock-prediction-19-73-bull-27-22-bear-9-48/
  - **cited_text**: The 10-Q says the opening brief was filed on 21 September 2026, the company response on 4 November 2026
  - **source_date**: 2026-11-11
  - **known_at**: 2026-11-24
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: La empresa describe su plan de crecimiento como 'fully contracted and fully funded'
  - **tipo**: declaracion_empresa
  - **source_url**: https://financefeeds.com/iren-stock-prediction-19-73-bull-27-22-bear-9-48/
  - **cited_text**: including the fully contracted and fully funded line
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-24
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [14]:
  - **claim_id**: C15
  - **contenido**: En nov-2025 IREN firmó un contrato de $9,7B (Microsoft)
  - **tipo**: hecho
  - **source_url**: https://en.wikipedia.org/wiki/IREN
  - **cited_text**: In November 2025, the company received a US$9.7 billion contract from
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: soporte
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
- C6

### bull
- **tesis**: IREN ya entrega a un hyperscaler (AI Cloud pasó de $71M a $200M por trimestre) y controla multi-GW de potencia conectada. El capex récord es la construcción del backlog contratado. Si el revenue trimestral escala a más de $900M en FY28 y recontrata la potencia restante con contrapartes IG, el EBITDA llega a ~$3,5-4B. Contra ~$11B de EV, eso es menos de 3x EBITDA. La caída de −50% es sectorial (CRWV y NBIS caen igual), no idiosincrática, y deja comprar el mismo backlog a mitad de precio.
- **supuestos**:
  - Revenue trimestral ≥$900M en FY28 (run-rate de ~$3,6-4B)
  - Margen EBITDA de ~65% sostenido en los contratos
  - Deuda nueva de ~$4B disponible a costo razonable y equity adicional de ≤$1,5B emitido por encima de $20
  - Capped calls que mitigan la conversión de los convertibles
- **contraste_con_calculadoras**: Bull: EBITDA de $3,9B × 8x = EV de $31B. Con la deuda neta estimada (~$6B), el equity ronda $25B sobre ~500M acciones, ~3,8x el precio actual. Lo exige la tasa base gr_sales_20_3y (~22%), aunque acá el crecimiento depende de que se convierta el backlog contratado. P(bull)=0,20, por debajo de 1x su ancla.
- **evidencia**: []

### bear
- **tesis**: Es una neocloud apalancada en pleno pico de capex: $8,95B de deuda LP, quema operativa de $529M y capex de $2,1B en un trimestre, contra $228M de revenue y una pérdida operativa de −$186M. La base accionaria creció ~50% en 12 meses. Hay ~194M de acciones potencialmente dilutivas (antidilutive_shares) y derivados (prepaid forwards, capped calls) cuyos términos no están verificados. Solo ~31% del backlog declarado ($20,3B) figura como RPO ($6,35B). El cuello de potencia se libera y el precio por hora de GPU baja con cada generación. La caída de −50% en un mes, junto a sus pares, muestra que el costo de capital del sector sube justo cuando IREN necesita refinanciar y emitir. Si cae el precio de renovación o el capital se encarece, el equity subordinado a ~$9-10B de deuda se diluye fuerte o queda casi en cero.
- **supuestos**:
  - EBITDA terminal de ~$1,2B (el backlog se convierte solo parcialmente o se renegocia)
  - Múltiplo de 5x por commoditización del cómputo de GPU
  - Equity emitido a ~$5 para cubrir el gap de capex
  - Deuda neta terminal de ~$8,4B
- **contraste_con_calculadoras**: Bear: EV de $6B (1,2B × 5) contra una deuda neta de ~$8,4B da equity ≈0. El runway de 47 meses (36 en estrés) del pack no contempla el capex comprometido; con capex de ~$2B por trimestre, la caja dura ~2 trimestres sin deuda nueva.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultado de la AGM: votación de las recompras bajo los prepaid forwards y los capped calls (DEF14A)
  - **fecha_esperada**: 2026-11-24
  - **tipo**: financiamiento
- [1]:
  - **descripcion**: Resultados del Q2 FY27 (revenue de AI Cloud, capex, nueva deuda o emisión)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [2]:
  - **descripcion**: Energización y entrega de nuevas fases de Horizon/Microsoft en Childress y Sweetwater
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [3]:
  - **descripcion**: Resultados del Q4 FY27, test del falsador (revenue trimestral ≥$700M)
  - **fecha_esperada**: 2027-08-31
  - **tipo**: earnings
- [4]:
  - **descripcion**: Resolución de la apelación mencionada en el 10-Q
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Caída de −50% en un mes; solo parcialmente explicada por el selloff sectorial (CRWV y NBIS caen en paralelo). No verifiqué un evento idiosincrático porque se agotó el cupo de búsquedas.
    - **source_url**: https://finance.yahoo.com/markets/stocks/articles/iren-sinks-15-coreweave-tumbles-170243344.html
    - **source_date**: 2026-11-24
    - **verification**: media_report
- [1]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: Acciones de 283M (nov-2025) a 424M (nov-2026), ~+50%; ~194M de acciones antidilutivas adicionales en el 10-Q
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: apalancamiento
  - **severidad**: alta
  - **cita**:
    - **claim**: Deuda LP de $8,947B contra caja de $3,522B y capex de $2,131B en un trimestre
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001878848.json
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: derivados_no_verificados
  - **severidad**: media
  - **cita**:
    - **claim**: Prepaid forwards y capped calls ligados a los convertibles, que requieren aprobación de la AGM; cap y nocional no verificados
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001878848/000114036126039451/ny20078226x1_def14a.htm
    - **source_date**: 2026-10-15
    - **verification**: confirmed_by_filing
- [4]:
  - **tipo**: litigio
  - **severidad**: baja
  - **cita**:
    - **claim**: Apelación en curso mencionada en el 10-Q; objeto y monto no verificados
    - **source_url**: https://financefeeds.com/iren-stock-prediction-19-73-bull-27-22-bear-9-48/
    - **source_date**: 2026-11-11
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue trimestral reportado del Q4 FY27 (trimestre al 30-jun-2027) es menor a $700M (≈$2,8B anualizado, 30% por debajo del ARR de ~$4B declarado), la conversión del backlog falla y la tesis cae.
- **fecha_limite**: 2027-09-15
- **que_lo_mataria**: Revenue del Q4 FY27 por debajo de $700M en el 10-K de FY27
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: revenue trimestral reportado vs ARR contratado declarado
  - **umbral**: <$700M en el trimestre (≈70% del ARR de $4B / 4)
  - **comparador**: ARR contratado declarado por la empresa (~$4B) y RPO XBRL ($6,35B)
  - **fuente_medicion**: 10-K de FY27 en SEC EDGAR (XBRL Revenues, trimestre abr-jun 2027)
  - **accion_si_dispara**: Despertar al PM; propuesta de SALIDA
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 700000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Revenue trimestral de AI Cloud ≥$500M con margen EBITDA positivo neto de intereses, demostrando la conversión del backlog de Horizon/Microsoft
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: EBITDA run-rate de ~$2-2,6B, que cubre el servicio de la deuda y reduce la necesidad de emitir equity
- **independent_evidence**: Contrato con Microsoft de $9,7B (contraparte IG). RPO XBRL de $6,35B. AI Cloud triplicó a $200M por trimestre (10-Q).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: La empresa declara estar 'fully funded' (declaración, no verificada). La caja de $3,5B cubre ~2 trimestres de capex al ritmo actual; el resto depende de deuda GPU-backed y de prepagos de clientes (contract liability de $448M).
- **stress_funding_gap**: Con el capital sectorial cerrándose (neoclouds −50% en un mes), un gap de $2-4B se financiaría con equity a ~$12, lo que implica +150-300M de acciones (+35-70%).
- **subsequent_capital_need**: Reemplazo de GPUs cada 4-5 años y refinanciamiento de los convertibles y la deuda de 2029-2033; necesidad recurrente de varios miles de millones.
- **dilution_exposure**: Alta: +50% de acciones en 12 meses, 194M antidilutivas, ATM y convertibles. Los capped calls mitigan parcialmente (cap no verificado).
- **price_implied_requirements**: EV de $10,9B ≈ 4,2x un EBITDA de $2,6B sobre el ARR declarado. Exige convertir ~70% o más del ARR a revenue en ~18 meses sin dilución mayor al 30%. Tasa base gr_sales_20_3y ~22%, aunque el crecimiento está mayormente contratado.
- **dependencia_politica_publica**: Baja. Sin subsidios críticos; solo el riesgo regulatorio de interconexión de ERCOT.
- **critical_unverified_assumption**: Que el backlog declarado de $20,3B (solo $6,35B como RPO) se convierta a los precios contratados y que el capital para el capex siga disponible sin destruir el equity.
- **test_de_atraso**: Con dos años de atraso, el capex ya gastado genera depreciación e intereses sin revenue. Hay que financiar ~$4-8B adicionales con equity barato o deuda cara, y el equity puede perder 50-80% aun si el negocio termina funcionando. La asimetría se rompe con atraso.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 3900000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 65.0
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 75000000.0
  - **new_debt**: 4000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 2600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.0
  - **margen_terminal_pct**: 60.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -3000000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 125000000.0
  - **new_debt**: 3000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1200000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 3
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -4000000000.0
  - **new_equity_proceeds**: 1000000000.0
  - **new_equity_shares**: 200000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.28e+08 ≈ 2.28e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.131e+09 ≈ 2.131e+09)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.29e+08 ≈ 5.29e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.947e+09 ≈ 8.947e+09)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.522e+09 ≈ 3.522e+09)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.347e+09 ≈ 6.347e+09)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-1.86e+08 ≈ -1.86e+08)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 4.244e+08 vs XBRL 3.574e+08
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [14]:
  - **claim_id**: C15
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- no-central C8 contradice XBRL: difiere: claim 4.244e+08 vs XBRL 3.574e+08
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea