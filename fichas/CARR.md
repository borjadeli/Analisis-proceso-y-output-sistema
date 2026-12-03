# CARR — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Chillers, torres de enfriamiento, HVAC industrial · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-03 · **Conocido hasta:** 2026-10-29 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Carrier Global (CARR) es un gran fabricante de HVAC con unos $45B de market cap, así que queda fuera del universo small/mid de BORJA y se analiza por el cuello dc_thermal. Su exposición a data centers viene por los chillers y por la solución de enfriamiento QuantumLeap. Data centers es un segmento creciente pero minoritario: la meta de ventas 2026 es ~$2B, contra ventas totales de casi $24B (≈8-9%). ¿Por qué Carrier y no otro captura el valor? Hay tres razones parciales. (1) Acuerdos de largo plazo (LTAs) con volúmenes mínimos que se suman al backlog. (2) Base instalada más aftermarket, que da

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.0
- **deuda_neta**: 8638000000.0
- **acciones**: 818160206.0
- **caja**: 1354000000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 136.1127, 'base': 81.6002, 'bear': 39.5546}, 'e_v': 84.7169, 'precio': 56.105, 'retorno_esperado': 0.0859, 'perdida_bear': -0.295, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $42.12; hoy $56.10 (retorno esperado 9%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **multiplo_salida**: 16.0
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
  - **metrica_terminal**: 5800000000.0
  - **multiplo_salida**: 13.0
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
  - **metrica_terminal**: 4100000000.0
  - **multiplo_salida**: 10.0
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
  - **id**: La tesis del motor DC cae si Carrier rep
  - **afirmacion**: La tesis del motor DC cae si Carrier reporta para FY2027 un crecimiento de ventas de data centers inferior en más de 15 pp al crecimiento orgánico de Vertiv, o ventas DC 2027 por debajo de $2.5B (≤25% sobre los $2B de 2026). Eso indicaría pérdida de cuota o un pico de pedidos, no captura del cuello.
  - **metrica**: La tesis del motor DC cae si Carrier reporta para FY2027 un 
  - **operador**: None
  - **umbral**: None
  - **fecha_limite**: 2028-02-28
  - **tipo**: BLANDO
  - **consecuencia**: REVISION
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 42.1193
- **recorte**: 57.6569
- **salida**: 92.636

### Factores de carga



---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-03


### Negocio y posicion en el cuello
Carrier Global (CARR) es un gran fabricante de HVAC con unos $45B de market cap, así que queda fuera del universo small/mid de BORJA y se analiza por el cuello dc_thermal. Su exposición a data centers viene por los chillers y por la solución de enfriamiento QuantumLeap. Data centers es un segmento creciente pero minoritario: la meta de ventas 2026 es ~$2B, contra ventas totales de casi $24B (≈8-9%). ¿Por qué Carrier y no otro captura el valor? Hay tres razones parciales. (1) Acuerdos de largo plazo (LTAs) con volúmenes mínimos que se suman al backlog. (2) Base instalada más aftermarket, que dan anualidad de servicio. (3) Escala de manufactura de chillers. El cuello NO es exclusivo: Trane, Vertiv, JCI y Daikin, y en menor escala MOD/AAON/SPXC, compiten por el mismo capex de hyperscalers, que tienen poder de compra. Encima, el pasaje a enfriamiento líquido directo al chip puede reducir la necesidad de chillers mecánicos (más free-cooling), así que el cuello puede aflojarse por otro camino. No hay que confundir el boom de capex de DC con valor capturable: para CARR, data centers mueve la aguja en el crecimiento incremental de pedidos (+300% en Q3), no en la base de ingresos. El resto del negocio (residencial/RLC, Europa con impairment de $3.1B, Transport) sigue pesando la mayor parte.


### Valuacion que exige el precio
Market cap $45.3B + deuda LP $10.0B − caja $1.35B ≈ EV $54B. Ventas: ~$24B según el outlook de la empresa (no verificado contra filing). El profit operativo ajustado anualizado de Q3 da ~$4.4B; con D&A, el EBITDA ajustado ronda $4.5-5B, es decir ~11-12x EV/EBITDA y ~2.2x EV/ventas. Ese múltiplo es de industrial maduro, no de jugada pura de IA (Vertiv cotiza bastante más alto). El precio exige mantener crecimiento de alto dígito simple con un margen ajustado de ~17% sostenible. No exige que data centers explote. Sí exige que la recuperación residencial/RLC y Europa no sigan erosionando, y que el pico de pedidos DC no revierta en 2027-28.


### Conviccion: 0.5


### Caja neta terminal: -8000000000.0 · Dilucion esperada %: 0.0


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Ventas netas Q3 2026 de $6.263B, +12% interanual; orgánico +15%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Net sales up 12%; organic sales up 15%
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 6263.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Pérdida operativa GAAP Q3 2026 de $(2,273)M por un impairment de goodwill no-caja de $3.1B en Climate Solutions Europe; el profit operativo ajustado fue $1,091M (+33%), con margen ajustado de 17.4%.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Operating profit (loss) | -2,273 | 539 ... Adjusted operating profit | 1,091 | 823 | 33 %
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -2273.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: c3
  - **contenido**: Pedidos totales ~+35%, Commercial HVAC ~+60%, data centers ~+300% en Q3 2026; backlog récord >$8.5B (+60% interanual).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Total company orders up ~35%; Commercial HVAC up ~60%; data centers up ~300% • Record >$8.5B backlog
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: c4
  - **contenido**: Carrier firmó LTAs valuados en 'múltiples miles de millones' con compromisos de volumen mínimo; los mínimos se suman al backlog. No se revelan contraparte ni monto exacto.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Signed LTAs valued at multiple billions of dollars with minimum volume commitments
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: c5
  - **contenido**: Flujo operativo Q3 2026 de $813M y FCF de $674M; ~$600M devueltos al accionista (dividendos + recompras).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Net cash flows from operating activities of $813 million and free cash flow of $674 million
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 813.0
  - **escala**: M
  - **periodo**: Q
- [5]:
  - **claim_id**: c6
  - **contenido**: Flujo operativo Q1 2026 de $79M, con FCF de $(15)M: la generación de caja es estacional.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000023/a99-q12026earningsexhibit.htm
  - **cited_text**: Net cash flows from operating activities of $79 million and free cash flow of ($15) million
  - **source_date**: 2026-04-30
  - **known_at**: 2026-04-30
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 79.0
  - **escala**: M
  - **periodo**: Q
- [6]:
  - **claim_id**: c7
  - **contenido**: Ventas de data centers >$550M en Q3; la empresa dice que la meta anual de $2B está 'on track' y que los pedidos DC del año superan $3B (dicho en la llamada de resultados).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.benzinga.com/news/26/10/62693290/carrier-global-q3-2026-earnings-call-transcript
  - **cited_text**: year to date data center orders have exceeded $3 billion, an increase of nearly 350%. We delivered more than $550 million
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Outlook: ventas de casi $24B con crecimiento orgánico de ~10%.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.carrier.com/us/en/news/corporate/2026/carrierreports-third-quarter-2026-results/
  - **cited_text**: Carrier now expects sales of nearly $24 billion, with organic growth of approximately 10%.
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 24000.0
  - **escala**: M
  - **periodo**: FY
- [8]:
  - **claim_id**: c9
  - **contenido**: Ventas FY2025 de $21.747B (base pre-aceleración).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
  - **cited_text**: Net sales (FY2025, XBRL companyfacts) 21,747
  - **source_date**: 2026-02-05
  - **known_at**: 2026-02-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 21747.0
  - **escala**: M
  - **periodo**: FY
- [9]:
  - **claim_id**: c10
  - **contenido**: Las acciones cayeron 7.4% en el premarket del 29-oct-2026 tras el impairment y la revisión del EPS GAAP.
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9151329/carrier-carr-shares-drop-after-31b-goodwill-impairment-dividend-outlook-remains-key-focus
  - **cited_text**: shares declined 7.4% in premarket trading following the announcement of a $3.1 billion goodwill impairment charge
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: El segmento Climate Solutions Americas creció 24% en ventas (orgánico 25%) en Q3, con margen de segmento de 22.2% (+250 pb).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.carrier.com/us/en/news/corporate/2026/carrierreports-third-quarter-2026-results/
  - **cited_text**: Net sales · $ 3,354 · $ 2,711 · 24 % ... Segment operating margin · 22.2 % · 19.7 % · 250 bps
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3
- c5
- c9

### bull
- **tesis**: Los LTAs con volúmenes mínimos y el backlog de $8.5B (+60%) convierten a data centers en un motor de 2027-2028: ventas DC de $2B (2026) a $4-5B. El mix mejora margen, y la anualidad de aftermarket sobre una base instalada creciente justifica un re-rating hacia los pares de thermal management. A esto se suma un FCF de ~$3B/año usado en recompras (−2.9% de acciones en 12 meses).
- **supuestos**:
  - Ventas 2031 ~$36B (~9% CAGR desde ~$24B)
  - Margen EBITDA terminal 21%, o sea EBITDA ~$7.5B
  - Múltiplo de salida 16x EBITDA, alineado con industriales de calidad con exposición a DC
  - Data centers >15% de ventas en 2031; los chillers siguen siendo necesarios con enfriamiento líquido
- **contraste_con_calculadoras**: Con EV hoy ~$54B, el bull lleva el EV a ~$120B en 5 años (MOIC ~2.2x antes de recompras). Exige un CAGR de ~9%, que está lejos de la fila gr_sales_20, pero también margen expandiéndose 5 años: la tasa base margin_expand_5y es ~20%.
- **evidencia**: []

### bear
- **tesis**: El pedido de data centers es un pico cíclico concentrado en pocos hyperscalers con poder de compra. El enfriamiento líquido directo y el free-cooling reducen la intensidad de chillers por MW, y Trane, Vertiv y los asiáticos comprimen precios. Mientras tanto, el núcleo (residencial, Europa con impairment de $3.1B que revela una adquisición Viessmann sobrepagada, Transport en caída) no crece. Con $10B de deuda y recompras, el apalancamiento sube si cae el EBITDA.
- **supuestos**:
  - Ventas 2031 ~$24B (planas desde el outlook)
  - Margen EBITDA 17%, o sea EBITDA ~$4.1B
  - Múltiplo 10x, el de HVAC ex-crecimiento
  - Los LTAs se renegocian o los mínimos resultan bajos respecto del monto anunciado
- **contraste_con_calculadoras**: EV terminal ~$41B contra ~$54B hoy: alrededor de −25% en EV. El equity cae algo más por la deuda neta, compensado en parte por dividendos/recompras. El downside está acotado por un FCF positivo, sin riesgo de caja.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4/FY2026 y guía 2027: confirmar ventas DC de ~$2B y guía de crecimiento orgánico 2027
  - **fecha_esperada**: 2027-02
  - **tipo**: earnings
- [1]:
  - **descripcion**: Revelación de contrapartes/montos de los LTAs con mínimos (10-K 2026, RPO)
  - **fecha_esperada**: 2027-02
  - **tipo**: contrato
- [2]:
  - **descripcion**: Q1 2027: conversión del backlog de $8.5B y nivel de pedidos DC contra una base comparativa exigente
  - **fecha_esperada**: 2027-04
  - **tipo**: earnings
- [3]:
  - **descripcion**: Ampliación de capacidad de chillers en EE.UU. para data centers
  - **fecha_esperada**: 2027
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: impairment_adquisicion
  - **severidad**: media
  - **cita**:
    - **claim**: Impairment de goodwill no-caja de $3.1B en Climate Solutions Europe (Viessmann); quedan $12.2B de goodwill en el balance
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
    - **source_date**: 2026-10-29
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: opacidad_contratos
  - **severidad**: media
  - **cita**:
    - **claim**: LTAs 'valued at multiple billions' sin contraparte ni monto de mínimos revelado
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
    - **source_date**: 2026-10-29
    - **verification**: company_statement
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: baja
  - **cita**:
    - **claim**: No pude verificar el recorrido del precio en 6 meses (se agotó el presupuesto de búsqueda). Solo está documentada la caída de −7.4% premarket del 29-oct. Si hubo un movimiento >30%, no queda explicado acá.
    - **source_url**: https://www.gurufocus.com/news/9151329/carrier-carr-shares-drop-after-31b-goodwill-impairment-dividend-outlook-remains-key-focus
    - **source_date**: 2026-10-29
    - **verification**: media_report
- [3]:
  - **tipo**: fuera_de_mandato
  - **severidad**: baja
  - **cita**:
    - **claim**: Market cap ~$45B: large cap; la exposición a DC es <10% de las ventas
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001783180/000178318026000035/a99-q32026earningsexhibit.htm
    - **source_date**: 2026-10-29
    - **verification**: analyst_prior

### falsador
- **afirmacion**: La tesis del motor DC cae si Carrier reporta para FY2027 un crecimiento de ventas de data centers inferior en más de 15 pp al crecimiento orgánico de Vertiv, o ventas DC 2027 por debajo de $2.5B (≤25% sobre los $2B de 2026). Eso indicaría pérdida de cuota o un pico de pedidos, no captura del cuello.
- **fecha_limite**: 2028-02-28
- **que_lo_mataria**: Ventas DC FY2027 < $2.5B, o pedidos DC negativos interanuales dos trimestres seguidos en 2027 mientras los pares crecen
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual de ventas data center de CARR vs crecimiento orgánico de ventas de Vertiv (VRT) FY2027
  - **umbral**: Brecha > −15 pp, o ventas DC CARR < $2.5B
  - **comparador**: Vertiv (líder de thermal management para DC); como secundario, los bookings de Commercial HVAC Americas de Trane
  - **fuente_medicion**: Comunicados 8-K/10-K FY2027 de CARR y VRT (feb-2028), más la transcripción de la llamada de CARR
  - **accion_si_dispara**: Reclasificar a watchlist y sacar a CARR del cluster dc_thermal; valuar como HVAC maduro (10x EBITDA)
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: None
- **operador**: None
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: REVISION

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: FY2026/guía 2027 (feb-2027): ventas DC ≥$2B confirmadas, y LTAs con mínimos visibles en el RPO del 10-K
- **months_to_inflection**: 4
- **fundamental_impact_if_successful**: Visibilidad de crecimiento orgánico de alto dígito simple a dígito doble en 2027-28 y expansión de margen ajustado por mix; podría sostener un re-rating de ~12x a ~14-16x EBITDA
- **independent_evidence**: El capex de hyperscalers y el crecimiento de pares (Vertiv, Trane) confirman la demanda del sector. Para CARR en particular solo hay datos de la empresa (pedidos, backlog en el 8-K); las contrapartes de los LTAs no están verificadas.
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Totalmente financiado: FCF positivo ($674M en Q3, $810M en Q2) y caja de $1.35B; no necesita capital externo
- **stress_funding_gap**: Ninguno relevante. Bajo estrés, el FCF baja pero sigue positivo; el riesgo es de apalancamiento ($10B de deuda LP), no de liquidez
- **subsequent_capital_need**: Solo capex de capacidad de chillers, financiable con FCF
- **dilution_exposure**: Negativa: recompras redujeron las acciones 2.9% en 12 meses
- **price_implied_requirements**: A ~11-12x EBITDA, el precio exige CAGR de ventas de ~5-7% con margen ajustado de ~17% sostenido por 5 años. Es alcanzable para un industrial (no exige estar en la cohorte de ≥20% CAGR, que logra ~22% a 3 años). El riesgo es la reversión del margen (margin_expand_5y ~20%).
- **dependencia_politica_publica**: Baja. Los reembolsos de aranceles IEEPA (~$0.10 de EPS) y la política de aranceles/eficiencia energética afectan, pero ningún subsidio está en el camino crítico
- **critical_unverified_assumption**: Que los LTAs de 'múltiples miles de millones' tengan mínimos firmes con hyperscalers de grado de inversión y que los chillers mantengan contenido por MW pese al enfriamiento líquido
- **test_de_atraso**: Si el ramp de DC se atrasa dos años, el núcleo HVAC con FCF de ~$2.5-3B y recompras sostiene un retorno modesto (dividendo + recompras ~4-5%/año). La pérdida es de costo de oportunidad, no de capital: el atraso es tolerable.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: 21.0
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
  - **metrica_terminal**: 5800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 19.0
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
  - **metrica_terminal**: 4100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 17.0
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

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.263e+09 ≈ 6.263e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-2.273e+09 ≈ -2.273e+09)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.9e+07 ≈ 7.9e+07)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.175e+10 ≈ 2.175e+10)
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea