# VST — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Utilities e IPPs (PPAs con datacenters) · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Vistra (VST) es un IPP integrado: unos 41 GW propios, más ~5,5 GW de gas de Cogentrix (cerrada en oct-2026 según el dossier previo; no lo re-verifiqué en este delta). Opera en ERCOT y PJM con nuclear (Comanche Peak + flota Energy Harbor), gas, carbón en retiro y el minorista TXU, que cubre parte de la generación. Está en el cuello "generación firme para datacenters" junto a CEG, TLN y NRG. Captura valor porque es dueña de MW firmes existentes, ya interconectados y en mercados merchant. Ese activo es escaso hasta ~2029-30, por la cola de turbinas y de interconexión. Riesgos de captura: (a) BTM 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 13395000000.0
- **acciones**: 339394683.0
- **caja**: 7751000000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 331.1241, 'base': 201.5276, 'bear': 85.5409}, 'e_v': 192.6509, 'precio': 135.27, 'retorno_esperado': 0.0924, 'perdida_bear': -0.3676, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $122.43; hoy $135.27 (retorno esperado 9%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 10500000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 4
  - **prob**: 0.2
  - **fcf_cumulative**: 19000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 5000000000.0
  - **distributions**: 12000000000.0
  - **buyback_shares**: 45000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8300000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 16000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 4000000000.0
  - **distributions**: 10000000000.0
  - **buyback_shares**: 50000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 5500000000.0
  - **multiplo_salida**: 6.5
  - **anios**: 4
  - **prob**: 0.3
  - **fcf_cumulative**: 10000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 3000000000.0
  - **distributions**: 5000000000.0
  - **buyback_shares**: 23000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None

### Falsadores (ficha)
- [0]:
  - **id**: Si el CFO (cash from operations) GAAP de
  - **afirmacion**: Si el CFO (cash from operations) GAAP de FY2027 es menor a $3.000M, la tesis cae: el owner-FCF de mitad de ciclo que justifica el precio ($3,5-4,5B) no existe ni siquiera en el año pico guiado
  - **metrica**: cash_used_ops
  - **operador**: <
  - **umbral**: 3000000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 122.4331
- **recorte**: 141.6042
- **salida**: 243.3861

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **precio_commodity**: 0.5
- **demanda_nuclear**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
Vistra (VST) es un IPP integrado: unos 41 GW propios, más ~5,5 GW de gas de Cogentrix (cerrada en oct-2026 según el dossier previo; no lo re-verifiqué en este delta). Opera en ERCOT y PJM con nuclear (Comanche Peak + flota Energy Harbor), gas, carbón en retiro y el minorista TXU, que cubre parte de la generación. Está en el cuello "generación firme para datacenters" junto a CEG, TLN y NRG. Captura valor porque es dueña de MW firmes existentes, ya interconectados y en mercados merchant. Ese activo es escaso hasta ~2029-30, por la cola de turbinas y de interconexión. Riesgos de captura: (a) BTM o gas propio de los hyperscalers, y la regulación de co-location (FERC/PUCT, SB6) que puede limitar la prima; (b) el valor contratado (RPO de $7,8B) es chico frente a un EV de ~$59-61B (cobertura de 0,44x según el pack). DELTA: el 10-Q del 3T26 (presentado el 2026-11-09) muestra un trimestre fuerte, con operating income de $1,71B y revenue de $6,35B en el trimestre. La deuda LP es de $21,1B al 30-sep, sin la deuda de Cogentrix, que cerró después. El conteo de acciones está plano a 12 meses (+0,17%): las recompras ya no achican la base. El precio casi no cambió frente al dossier previo ($134,14 vs $133,64). No hubo evento que rompa la tesis. Limitación de este delta: el límite de búsquedas impidió verificar guía, contratos y noticias de los últimos 90 días, así que lo cualitativo se conserva como analyst_prior.


### Valuacion que exige el precio
A $134,14 (market cap de $45,5B; EV del pack de $58,9B, que sube a ~$61B con la deuda de Cogentrix y a ~$63,5B con las preferidas), el precio exige ~7,8x el EBITDA del punto medio de la guía 2027 ($8,1B) sostenido sin crecimiento. Equivalente: un FCF normalizado para el común de ~$3,5-4B (vs. una guía FCFbG de $4,3-5,1B) capitalizado a ~11-13x. El precio descuenta una normalización parcial del ciclo hacia 2029-30 (EBITDA de ~$6,5-7B), pero no un regreso al nivel 2024 (~$5,5B). No exige crecimiento. El FCF yield del pack (2,9%) es conservador porque mezcla capex de crecimiento y colaterales. El 3T26 (operating income de $1,71B en un trimestre) es consistente con la guía 2026-27.


### Conviccion: 0.4


### Caja neta terminal: -14400000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Operating income GAAP del 3T26 de $1.706M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: XBRL companyfacts OperatingIncomeLoss, trimestre cerrado 2026-09-30: 1,706,000,000
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 1706.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue del 3T26 de $6.347M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: XBRL companyfacts Revenues, trimestre cerrado 2026-09-30: 6,347,000,000
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 6347.0
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Caja de $2.743M al 30-sep-2026
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: XBRL CashAndCashEquivalents 2026-09-30: 2,743,000,000
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 2743.0
  - **escala**: M
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Deuda de largo plazo de $21.146M al 30-sep-2026 (antes de consolidar la deuda de Cogentrix)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: XBRL LongTermDebt 2026-09-30: 21,146,000,000
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: long_term_debt
  - **valor_num**: 21146.0
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: Acciones en circulación: 339,39M, vs. 338,83M un año antes (+0,17%); las recompras ya no reducen la base
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: dei EntityCommonStockSharesOutstanding: 339,394,683 (2026-11) vs 338,825,490 (2025-11)
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 339.394683
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: FY2025: CFO de $4.070M, capex de $2.752M, operating income de $1.906M (ruido por mark-to-market de coberturas) y revenue de $17.738M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-K
  - **cited_text**: XBRL FY2025: NetCashProvidedByOperatingActivities 4,070,000,000; OperatingIncomeLoss 1,906,000,000
  - **source_date**: 2026-02-27
  - **known_at**: 2026-02-27
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 4070.0
  - **escala**: M
  - **periodo**: FY
- [6]:
  - **claim_id**: C7
  - **contenido**: Obligaciones de desempeño remanentes (RPO) de $7.847M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: XBRL RevenueRemainingPerformanceObligation 2026-09-30: 7,847,000,000
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 7847.0
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Guía 2027 de Ongoing Ops Adjusted EBITDA de $7,7-8,5B y FCFbG de $4,3-5,1B (del dossier previo, no re-verificada en este delta)
  - **tipo**: declaracion_empresa
  - **source_url**: https://investor.vistracorp.com
  - **cited_text**: guía 2027 Ongoing Ops Adj. EBITDA $7.7-8.5B (según dossier previo)
  - **source_date**: 2026-11-07
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Adquisición de ~5,5 GW de gas de Cogentrix cerrada en oct-2026 (dossier previo; su deuda no está en el balance al 30-sep)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=8-K
  - **cited_text**: cierre de Cogentrix oct-2026 (según dossier previo)
  - **source_date**: 2026-10-31
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: A $134,14 (market cap de $45,5B), con deuda neta de ~$20,4B incluida Cogentrix y preferidas por ~$2,5B, el EV ronda $66B ≈ 8,1x el punto medio de la guía de EBITDA 2027
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
  - **cited_text**: market_cap 45,526,405,120; LongTermDebt 21,146,000,000; cash 2,743,000,000
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C4
- C6
- C3

### bull
- **tesis**: La demanda de carga (datacenters + electrificación) en ERCOT/PJM mantiene escasos los MW firmes existentes hasta 2030. Vistra contrata parte de su nuclear y su gas a 15-20 años con hyperscalers/IG a precios premium, y Cogentrix más el nuevo gas suman EBITDA. El EBITDA llega a ~$10,5B en 2030. El FCF va a recompras y desapalancamiento, y la empresa se re-ratea hacia ~10x por la mezcla contratada.
- **supuestos**:
  - EBITDA 2030 de $10,5B
  - Múltiplo de salida de 10x EV/EBITDA (comparable con CEG contratada)
  - FCF acumulado 2027-30 de $19B, $9,5B en recompras a ~$210 promedio (~45M acciones)
  - Al menos 1 contrato de ≥1 GW con un hyperscaler IG antes de 2028
- **contraste_con_calculadoras**: Exige expansión de margen sostenida (tasa base margin_expand_5y ~20%). P(bull)=0,2 queda dentro de 1x de la tasa base. Con el pack: EV de $58,9B / EBITDA bull de $10,5B = 5,6x de entrada; el bull necesita re-rating y crecimiento a la vez.
- **evidencia**: []

### bear
- **tesis**: El EBITDA de 2025-27 es un pico cíclico, no una renta estructural. Nueva oferta en ERCOT (gas, baterías, solar), el collar del mercado de capacidad de PJM, la eficiencia de los datacenters, el BTM propio de los hyperscalers y los límites regulatorios a la co-location comprimen los spreads. Los contratos con datacenters salen chicos o los captura la red regulada. El EBITDA vuelve a ~$5,5B mientras la deuda sube a ~$23B con Cogentrix, más ~$2,5B de preferidas senior. Las recompras se frenaron (conteo plano a 12m) porque la caja va a M&A y deuda: el equity queda apalancado a un commodity.
- **supuestos**:
  - EBITDA 2030 de $5,5B (nivel 2024)
  - Múltiplo de salida de 6,5x (IPP merchant mid-cycle)
  - FCF acumulado de $10B, mayormente a dividendos y amortización
  - Deuda neta terminal de ~$16B más $2,5B de preferidas
- **contraste_con_calculadoras**: Equity terminal ≈ 35,75 − 16 − 2,5 = $17B ≈ $55 por acción (−59%). El FCF yield del pack de 2,9% (GAAP) muestra que, sin el ciclo, el rendimiento de caja para el común es bajo frente a una deuda de $21B.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 4T26/FY26 y reafirmación de la guía 2027 (EBITDA $7,7-8,5B) con Cogentrix consolidada
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [1]:
  - **descripcion**: Anuncio de un contrato de largo plazo con un hyperscaler (nuclear Comanche Peak o gas) de ≥1 GW
  - **fecha_esperada**: 2027-12-31
  - **tipo**: contrato
- [2]:
  - **descripcion**: Subasta de capacidad PJM (BRA) 2028/29 y definición post-collar
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio
- [3]:
  - **descripcion**: Reglas de PUCT bajo SB6 sobre grandes cargas/co-location en ERCOT
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: El límite de búsquedas no dejó verificar noticias, la guía ni los movimientos de precio de los últimos 6 meses. El dossier previo aludía a una caída de la acción en 2026 que en este delta no puedo explicar ni dimensionar
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: asignacion_de_capital
  - **severidad**: media
  - **cita**:
    - **claim**: El conteo de acciones está plano a 12 meses (339,39M vs 338,83M): las recompras ya no achican la base mientras la deuda LP es de $21,1B antes de Cogentrix
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: apalancamiento
  - **severidad**: media
  - **cita**:
    - **claim**: Deuda LP de $21.146M vs patrimonio de $6.306M y caja de $2.743M al 30-sep-2026
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-Q
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: calidad_de_ganancias
  - **severidad**: baja
  - **cita**:
    - **claim**: El operating income GAAP FY2025 ($1,9B) está muy por debajo del EBITDA ajustado por el mark-to-market de coberturas; la métrica ajustada es de la empresa
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001692819&type=10-K
    - **source_date**: 2026-02-27
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el CFO (cash from operations) GAAP de FY2027 es menor a $3.000M, la tesis cae: el owner-FCF de mitad de ciclo que justifica el precio ($3,5-4,5B) no existe ni siquiera en el año pico guiado
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Un CFO FY2027 < $3,0B (FY2025 fue $4,07B), o un forward de ERCOT North Hub cal-2029 por debajo de $45/MWh, implicaría que el ciclo ya normalizó y que el valor de mitad de ciclo está por debajo del precio
- **id**: F-VST-CFO-2027
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Precio forward ERCOT North Hub ATC, calendario 2029 ($/MWh)
  - **umbral**: < 45
  - **comparador**: Precio de energía mayorista que sostiene los spreads de generación firme; por debajo, el EBITDA tiende al nivel 2024 (~$5,5B)
  - **fuente_medicion**: Settlements ICE/CME de futuros ERCOT North Hub, reportados por EIA/prensa especializada (S&P Global, Platts)
  - **accion_si_dispara**: Despertar al PM: revisar el valor de mitad de ciclo; si se confirma, salida
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: cash_used_ops
- **operador**: <
- **umbral**: 3000000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Contrato de largo plazo (≥1 GW, ≥10 años) con un hyperscaler IG sobre nuclear o gas existente, que convierta MW merchant en renta contratada
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Sube la cobertura contratada (hoy RPO de $7,8B ≈ 0,44x backlog según el pack) y justifica un re-rating de 6,5-8x a 9-10x en la porción contratada
- **independent_evidence**: Comparables firmaron contratos nucleares con hyperscalers (CEG-Microsoft/Meta, TLN-Amazon), lo que muestra demanda de MW firmes existentes; VST tiene acuerdos más chicos según el dossier previo. No re-verificado en este delta
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Totalmente financiado: liquidez de $7,75B (pack) y FCF operativo positivo; el hito no requiere capital
- **stress_funding_gap**: Ninguno operativo. Bajo estrés, el riesgo son colaterales de margen por coberturas y el refinanciamiento de ~$21B de deuda; no hay gap de equity
- **subsequent_capital_need**: Bajo: el capex de nuevo gas/uprates se financia con FCF; Cogentrix agregó deuda
- **dilution_exposure**: Baja: dilución a 12m de 0,17%, sin convertibles; las preferidas no convierten
- **price_implied_requirements**: ~7,8x el EBITDA 2027 guiado sostenido, o ~$3,5-4B de owner-FCF normalizado perpetuo. No exige crecimiento; sí exige que el ciclo no vuelva por completo al nivel 2024. Tasa base: la expansión de margen sostenida domina la reversión (~20%)
- **dependencia_politica_publica**: Media: el PTC nuclear (45U, bajo ley) da un piso a la flota nuclear; las reglas de FERC/PJM (collar de capacidad, co-location) y de PUCT (SB6) pueden reducir la prima
- **critical_unverified_assumption**: Que el EBITDA de mitad de ciclo post-2028 sea ≥$6,5-7B (no ~$5,5B), sostenido por contratos con datacenters y por la escasez de MW firmes
- **test_de_atraso**: Si los contratos con hyperscalers llegan 2 años tarde (2029-30), el negocio igual genera ~$3-4B/año de FCF bajo coberturas y retail. La inversión rinde vía dividendo/recompra pero sin re-rating, y queda expuesta a que la nueva oferta de gas (turbinas 2029-30) llegue antes que los contratos y achique la ventana de escasez. Retorno ~flat a moderado, sin pérdida permanente salvo normalización plena
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 10500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.2
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 19000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 5000000000.0
  - **distributions**: 12000000000.0
  - **buyback_shares**: 45000000.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 8300000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 16000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 4000000000.0
  - **distributions**: 10000000000.0
  - **buyback_shares**: 50000000.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 5500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.5
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 10000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2000000000.0
  - **debt_repaid**: 3000000000.0
  - **distributions**: 5000000000.0
  - **buyback_shares**: 23000000.0
  - **dilucion_sbc**: None

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: precio_commodity
  - **intensidad**: 0.5
- [2]:
  - **factor**: demanda_nuclear
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: owner_fcf_normalizado_comun_usd (FCFbG mid-cycle menos dividendos preferidos)
- **metrica_obligatoria_bajo**: 3300000000.0
- **metrica_obligatoria_alto**: 4300000000.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 97.0
  - **valor_mitad_ciclo_alto**: 152.0
- **precio_referencia**: 134.14
- **financing_gap**: None
- **permanent_loss_mechanism**: Normalización estructural de los spreads ERCOT/PJM hacia el nivel 2024 mientras la deuda (~$23B con Cogentrix) y las preferidas senior absorben el valor, obligando a vender activos o diluir en el fondo del ciclo.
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
  - **motivo**: XBRL: coincide (1.706e+09 ≈ 1.706e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.347e+09 ≈ 6.347e+09)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.743e+09 ≈ 2.743e+09)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.115e+10 ≈ 2.115e+10)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.394e+08 ≈ 3.394e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.07e+09 ≈ 4.07e+09)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tasa alta de gaps no-centrales (4/6) — el dossier cita de memoria
- tracción declarada 3/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C7 sin procedencia
- no-central C8 sin procedencia
- no-central C9 sin procedencia
- no-central C10 sin procedencia
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea