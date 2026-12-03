# FN — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Manufactura óptica por contrato (EMS de precisión) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-26 · **Conocido hasta:** 2026-11-03 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Fabrinet (FN) es el mayor fabricante por contrato de óptica de precisión del mundo (Tailandia, Chonburi/Pinehurst): ensambla transceptores ópticos de 800G/1.6T, láseres y componentes para Nvidia, Cisco, Ciena, AWS y otros. Su posición en el cuello: el escalado de clusters de IA pide óptica de alta velocidad en volumen, con rendimientos (yields) que dependen del know-how de empaquetado óptico; FN junta escala, rendimiento y una huella de bajo costo que pocos tienen. Cuánto valor captura es discutible: es un EMS (margen bruto ~11,8% en Q1 FY27 según el XBRL), y los dueños del diseño (Nvidia, Cis

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.015
- **deuda_neta**: -692225000.0
- **acciones**: 35717516.0
- **caja**: 755753000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 464.0611, 'base': 260.8675, 'bear': 99.0522}, 'e_v': 271.2121, 'precio': 368.09, 'retorno_esperado': -0.0968, 'perdida_bear': -0.7309, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $178.33; hoy $368.09 (retorno esperado -10%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1100000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 750000000.0
  - **multiplo_salida**: 11.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 550000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 550000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 320000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 100000000.0
  - **buyback_shares**: 500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.015

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue trimestral reportado para 
  - **afirmacion**: Si el revenue trimestral reportado para Q3 FY27 (trimestre de mar-2027) cae por debajo de $1.25B, la tesis de captura sostenida de la ola óptica de IA se rompe (pérdida de share o pico de ciclo).
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1250000000.0
  - **fecha_limite**: 2027-05-20
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 178.3263
- **recorte**: 215.2969
- **salida**: 368.3867

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-26


### Negocio y posicion en el cuello
Fabrinet (FN) es el mayor fabricante por contrato de óptica de precisión del mundo (Tailandia, Chonburi/Pinehurst): ensambla transceptores ópticos de 800G/1.6T, láseres y componentes para Nvidia, Cisco, Ciena, AWS y otros. Su posición en el cuello: el escalado de clusters de IA pide óptica de alta velocidad en volumen, con rendimientos (yields) que dependen del know-how de empaquetado óptico; FN junta escala, rendimiento y una huella de bajo costo que pocos tienen. Cuánto valor captura es discutible: es un EMS (margen bruto ~11,8% en Q1 FY27 según el XBRL), y los dueños del diseño (Nvidia, Cisco, los hyperscalers) se quedan con la renta del producto. FN captura rentas de capacidad calificada y costos de cambiar de proveedor (switching costs), no rentas de diseño. Hay dos riesgos estructurales: (a) la concentración en Nvidia, que puede dividir volumen con Jabil, que tiene el mismo cuello, o con fabricantes chinos; (b) la óptica co-empaquetada (CPO), que puede mover valor hacia el empaquetado de silicio (TSMC/OSAT). El crecimiento del sector no se traduce 1:1 en crecimiento capturable por FN.


### Valuacion que exige el precio
Market cap $10.35B, EV ~$9.66B. EV/revenue de los últimos 12 meses ≈ 2.08x (pack), ~1.6x sobre el run-rate anualizado de Q1 ($5.9B). Resultado operativo anualizado de Q1 ≈ $584M → EV/EBIT ≈ 16.5x; EPS non-GAAP anualizado ~$17 → P/E ~17x. FCF yield ≈ 0 (fcf_yield 0.04%) por capex y capital de trabajo. A este precio no hace falta un crecimiento heroico: alcanza con que el revenue llegue a ~$7.5B en 3 años (~17% CAGR sobre FY26), con margen operativo ~10% y múltiplo EBITDA ~11x, para justificar el precio con retorno moderado. Lo que el precio sí exige es que el capex de hoy se convierta en FCF y que FN no pierda share en Nvidia ni la ola 1.6T/CPO.


### Conviccion: 0.5


### Caja neta terminal: 1100000000.0 · Dilucion esperada %: 0.015


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue del trimestre Q1 FY2027 (cerrado en sept-2026): $1.474B, +51% interanual
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: revenue_q = 1474459000 USD (SEC XBRL companyfacts, 10-Q known_at 2026-11-03)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1474.459
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Revenue FY2026: $4.641B vs $3.419B en FY2025 (+35,7%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-K
  - **cited_text**: revenue = 4641097000 USD (SEC XBRL, 10-K known_at 2026-08-18)
  - **source_date**: 2026-08-18
  - **known_at**: 2026-08-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 4641.097
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: c3
  - **contenido**: Resultado operativo FY2026: $462.9M (margen operativo ~10%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-K
  - **cited_text**: operating_income_loss = 462887000 USD (SEC XBRL)
  - **source_date**: 2026-08-18
  - **known_at**: 2026-08-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 462.887
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: c4
  - **contenido**: Resultado operativo Q1 FY27: $146.0M (margen ~9,9%); margen bruto ~11,8%
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: operating_income_loss_q = 146005000; gross_profit_q = 173798000 (SEC XBRL)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 146.005
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: c5
  - **contenido**: Conversión de caja débil: en FY26 el flujo operativo fue $256.7M y el capex $252.5M (FCF ~0). En Q1 FY27 el flujo operativo fue $21.3M y el capex $158.7M (FCF ≈ −$137M)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: cash_used_ops_q = 21287000; capex_q = 158698000 (SEC XBRL)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 21.287
  - **escala**: M
  - **periodo**: Q
- [5]:
  - **claim_id**: c6
  - **contenido**: Inventarios de $1.193B a sept-2026, ~0,9x el costo de ventas trimestral: hay acumulación de capital de trabajo
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: inventarios = 1193094000 USD (SEC XBRL)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: c7
  - **contenido**: Balance: caja $392.3M + inversiones de corto plazo $363.4M, contra deuda de largo plazo de $63.5M. Caja neta ≈ $692M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: cash = 392326000; short_term_investments = 363427000; long_term_debt = 63528000 (SEC XBRL)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 392.326
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: c8
  - **contenido**: Acciones en circulación: 35.72M, contra 35.83M un año antes (−0,31%): sin dilución, con recompras netas modestas
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
  - **cited_text**: shares_outstanding = 35717516 (SEC XBRL, 2026-11-03)
  - **source_date**: 2026-11-03
  - **known_at**: 2026-11-03
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 35.717516
  - **escala**: M
  - **periodo**: instant
- [8]:
  - **claim_id**: c9
  - **contenido**: Según la prensa, el segmento de productos para data center creció 78% interanual en Q1 FY27 y el EPS non-GAAP récord fue $4.34
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9163889/fabrinet-fn-reports-strong-q1-fiscal-2027-results-amid-modest-undervaluation
  - **cited_text**: The company's data center product segment surged 78% year-over-year
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: Nvidia es el cliente principal (históricamente >30% del revenue). La concentración es el riesgo dominante (dato no re-verificado en esta corrida)
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-K
  - **cited_text**: Analyst prior basado en 10-K previos (concentración de clientes); no re-verificado por límite de búsqueda
  - **source_date**: 2026-08-18
  - **known_at**: 2026-08-18
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3
- c5

### bull
- **tesis**: El gasto en óptica para IA (800G→1.6T→3.2T y el scale-across entre data centers) mantiene a FN creciendo >20% por 3 años. Building 10 y la nueva capacidad se llenan, el inventario se convierte en caja y FN suma clientes hyperscaler directos (AWS, con warrant alineado) que diluyen la dependencia de Nvidia. Con ~10% de margen operativo y FCF positivo, el mercado re-rate a 14x EBITDA.
- **supuestos**:
  - Revenue FY2029 ≈ $10B (~29% CAGR desde FY26; sobre el run-rate de $5.9B implica ~19%)
  - Margen EBITDA ~11% → EBITDA ≈ $1.1B
  - Múltiplo de salida 14x EBITDA (EMS de alto crecimiento; JBL cotiza bastante por debajo)
  - FCF acumulado de 3 años ≈ $700M después de capex
- **contraste_con_calculadoras**: El bull exige sostener >20% CAGR por 3 años: tasa base gr_sales_20_3y ~22%. Con el Q1 a +51% es plausible, pero la base es alta. Asigno P=0,25, cerca de la tasa base. El precio de hoy (EV/EBIT ~16,5x run-rate) no descuenta el bull completo.
- **evidencia**: []

### bear
- **tesis**: FN es un EMS de bajo margen en un pico cíclico de capex de IA. Nvidia diversifica proveedores (Jabil, fabricantes chinos) o mueve la óptica a CPO integrada en el empaquetado de silicio, donde el valor lo capturan TSMC/OSAT. El inventario de $1.19B y el capex se convierten en sobrecapacidad, y la conversión de caja ya negativa (FCF Q1 ≈ −$137M) se vuelve write-downs. Revenue vuelve a ~$4B, el margen cae y el múltiplo se comprime a nivel EMS commodity.
- **supuestos**:
  - Revenue FY2029 ≈ $4.0B (caída desde el run-rate de $5.9B)
  - Margen EBITDA ~8% → EBITDA ≈ $320M
  - Múltiplo de salida 8x EBITDA (EMS sin crecimiento)
  - FCF acumulado ~$400M por liberación de capital de trabajo
- **contraste_con_calculadoras**: El bear no requiere quiebra: FN tiene caja neta ≈ $692M y no quema estructuralmente. Su piso es el negocio actual a múltiplo EMS: EV ~$2.6B + caja ~$1.1B → ~$3.7B, −64% contra el market cap de $10.35B. El downside lo pone el múltiplo, no la solvencia.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q2 FY27 (trimestre de dic-2026): revenue vs guía, conversión de inventario y capex
  - **fecha_esperada**: 2027-02-02
  - **tipo**: earnings
- [1]:
  - **descripcion**: Ramp de transceptores 1.6T y producción en la nueva capacidad de Chonburi (Building 10)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Avance del warrant de AWS / volumen con hyperscalers directos
  - **fecha_esperada**: 2027-08-31
  - **tipo**: contrato
- [3]:
  - **descripcion**: 10-K FY2027: % de revenue de Nvidia (concentración)
  - **fecha_esperada**: 2027-08-20
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar el movimiento de precio de los últimos 6 meses ni la reacción a los resultados de nov-2026 (límite de búsquedas). Si hubo un movimiento >30%, queda sin explicar.
    - **source_url**: https://www.gurufocus.com/news/9163889/fabrinet-fn-reports-strong-q1-fiscal-2027-results-amid-modest-undervaluation
    - **source_date**: 2026-11-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: conversion_de_caja
  - **severidad**: media
  - **cita**:
    - **claim**: Q1 FY27: flujo operativo $21.3M contra capex $158.7M, con inventarios de $1.19B
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-Q
    - **source_date**: 2026-11-03
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: concentracion_cliente
  - **severidad**: alta
  - **cita**:
    - **claim**: Dependencia histórica de Nvidia (>30% del revenue) y de pocos clientes ópticos
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001408710&type=10-K
    - **source_date**: 2026-08-18
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si el revenue trimestral reportado para Q3 FY27 (trimestre de mar-2027) cae por debajo de $1.25B, la tesis de captura sostenida de la ola óptica de IA se rompe (pérdida de share o pico de ciclo).
- **fecha_limite**: 2027-05-20
- **que_lo_mataria**: revenue_q < $1.25B en el 10-Q de Q3 FY27, sobre todo si a la vez Nvidia reporta crecimiento de networking (señal de pérdida de share y no de ciclo)
- **id**: None
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual del revenue de data center de FN vs crecimiento interanual del revenue de Networking de Nvidia
  - **umbral**: Revenue de data center de FN crece más de 20 pp por debajo de Networking de Nvidia en el mismo trimestre calendario
  - **comparador**: Revenue de Networking de Nvidia (10-Q de NVDA) y, secundariamente, segmento de óptica/Intelligent Infrastructure de Jabil
  - **fuente_medicion**: 10-Q de FN y 10-Q de NVDA en sec.gov; segmentación de revenue de FN
  - **accion_si_dispara**: Recortar 50% y revisar la tesis de concentración y share
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1250000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Conversión del capex y el inventario actuales en FCF positivo sostenido mientras sube el volumen de 1.6T (2-3 trimestres)
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: FCF del orden de $400-600M/año sobre un revenue >$6B, lo que valida un múltiplo de crecedor y no de EMS
- **independent_evidence**: Q1 FY27 a +51% interanual, con data center a +78% (prensa); el capex de IA de los hyperscalers y el networking de Nvidia siguen creciendo (no re-verificado en esta corrida)
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Totalmente cubierto: caja + inversiones de corto plazo de $756M, deuda de $63.5M y negocio rentable, sin necesidad de capital externo
- **stress_funding_gap**: Ninguno relevante: aun con FCF negativo ~$150M/trimestre durante 4 trimestres, la liquidez cubre
- **subsequent_capital_need**: Bajo; la expansión se financia con caja propia
- **dilution_exposure**: Mínima: las acciones bajaron −0,31% interanual. Hay un warrant de AWS de tamaño chico (~108.9K en XBRL)
- **price_implied_requirements**: ~17% CAGR de revenue por 3 años con margen operativo ~10% para justificar el precio actual (EV/EBIT ~16,5x run-rate). Está por debajo del umbral gr_sales_20_3y (~22% de las empresas lo logran), aunque viene de una base ya inflada por el ciclo
- **dependencia_politica_publica**: Indirecta: aranceles de EE.UU. sobre Tailandia y controles de exportación de chips de IA. No depende de subsidios
- **critical_unverified_assumption**: Que Nvidia y los hyperscalers no trasladen volumen material a Jabil/proveedores chinos ni a CPO integrada en silicio en los próximos 2-3 años
- **test_de_atraso**: Si la ola 1.6T/CPO se demora 2 años, FN sigue siendo rentable y con caja neta, pero el múltiplo se comprime a nivel EMS. Pérdida probable de 30-50% en precio sin riesgo de solvencia: el atraso duele por múltiplo, no por dilución
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 11.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 500000.0
  - **dilucion_sbc**: 0.015
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 750000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 11.0
  - **margen_terminal_pct**: 10.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 550000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 550000.0
  - **dilucion_sbc**: 0.015
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 320000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 8.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 100000000.0
  - **buyback_shares**: 500000.0
  - **dilucion_sbc**: 0.015

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5


---
## VERIFICADOR

**Veredicto:** review


### Checks
- [0]:
  - **claim_id**: c1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.474e+09 ≈ 1.474e+09)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.641e+09 ≈ 4.641e+09)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.629e+08 ≈ 4.629e+08)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.46e+08 ≈ 1.46e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.129e+07 ≈ 2.129e+07)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.923e+08 ≈ 3.923e+08)
- [7]:
  - **claim_id**: c8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.572e+07 ≈ 3.572e+07)
- [8]:
  - **claim_id**: c9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central c6 sin procedencia
- no-central c10 sin procedencia
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea