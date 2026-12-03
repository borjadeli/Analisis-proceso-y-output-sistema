# GLXY — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Mineros de bitcoin reconvertidos a HPC/IA (power + sitios) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-25 · **Conocido hasta:** 2026-11-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Galaxy Digital (GLXY) tiene dos motores. (1) La franquicia de activos digitales: trading, gestión de activos, staking y tesorería con inversiones en cripto. Es muy cíclica y tiene beta alta a BTC/ETH. (2) Data Centers: el campus Helios, en el oeste de Texas, que es un ex sitio minero reconvertido a HPC/IA. Está alquilado a un solo inquilino, CoreWeave: 526 MW de carga IT crítica en tres fases y un valor potencial de contrato de más de US$30B. La fase I (133 MW) ya se entregó y cobra renta desde el 2T26. La fase II (260 MW) arranca en el 2T27 y ya está financiada con notas senior secured por US

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.08
- **deuda_neta**: -1431476000.0
- **acciones**: 189140238.0
- **caja**: 6331476000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 101.4096, 'base': 54.0254, 'bear': 13.3631}, 'e_v': 51.3035, 'precio': 12.0, 'retorno_esperado': 0.623, 'perdida_bear': 0.1136, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $33.73; hoy $12.00 (retorno esperado 62%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1600000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: -3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 4000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 950000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1700000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 550000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: -2800000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 800000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08

### Falsadores (ficha)
- [0]:
  - **id**: La renta de la fase II de Helios (260 MW
  - **afirmacion**: La renta de la fase II de Helios (260 MW de carga IT crítica para CoreWeave) empieza a facturarse a más tardar el 30/09/2027, y CoreWeave sigue al día con el lease.
  - **metrica**: fase2_rent_commencement
  - **operador**: <=
  - **umbral**: None
  - **fecha_limite**: 2027-09-30
  - **tipo**: BLANDO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 33.7329
- **recorte**: 40.7264
- **salida**: 80.5022

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-25


### Negocio y posicion en el cuello
Galaxy Digital (GLXY) tiene dos motores. (1) La franquicia de activos digitales: trading, gestión de activos, staking y tesorería con inversiones en cripto. Es muy cíclica y tiene beta alta a BTC/ETH. (2) Data Centers: el campus Helios, en el oeste de Texas, que es un ex sitio minero reconvertido a HPC/IA. Está alquilado a un solo inquilino, CoreWeave: 526 MW de carga IT crítica en tres fases y un valor potencial de contrato de más de US$30B. La fase I (133 MW) ya se entregó y cobra renta desde el 2T26. La fase II (260 MW) arranca en el 2T27 y ya está financiada con notas senior secured por US$3.5B. La fase III (~133 MW) es para 2028 y todavía no tiene financiamiento visible. Además existe Helios II, con 830 MW de potencia aprobada y sin inquilino; la gerencia se retiró de una negociación avanzada durante el verano. Por qué esta empresa captura valor: el cuello es potencia interconectada más sitio listo en ERCOT, y Galaxy lo tiene. Pero ya fijó buena parte del valor en un contrato de 15 años con CoreWeave. Desde ahí, el upside depende de alquilar Helios II, y el poder de negociación sobre esos 830 MW es la verdadera pregunta abierta. Hay tres riesgos de que el valor lo capture otro: (a) CoreWeave es el cliente, está muy apalancado y es la contraparte de casi todo el flujo; (b) los costos de construcción y de deuda (notas a 5 años) se llevan parte del spread; (c) competidores con potencia equivalente (IREN, CIFR, WULF, HUT, CORZ) compiten por los mismos hyperscalers. Advertencia de datos: el revenue del pack (US$60B) es ingreso bruto de trading de cripto, sin margen, por eso aparece flag_revenue_sospechoso=1. El EV del pack (US$0.4B) ignora los ~US$5B de deuda de proyecto y no sirve. El market cap del pack (US$6.75B) implica ~584M de acciones, contra 189M de clase A (las clase B son canjeables). No lo pude reconciliar.


### Valuacion que exige el precio
Market cap ~US$6.75B según el pack (no reconciliado con 189M de acciones clase A × US$11.55 = US$2.2B; la diferencia probablemente sean las clase B canjeables). La deuda de proyecto supera los US$5B (US$3.5B en notas 2031, más la facility de US$1.4B de 2025, más exchangeables no verificadas). Los US$4.9B de caja están mayormente comprometidos en el capex de la fase II. Como suma de partes, el precio exige aproximadamente: (i) que Helios fases I–III (~US$0.9–1.0B de EBITDA a régimen en 2028–29) valga ~11–12x EBITDA, neto de ~US$6–6.5B de deuda una vez financiada la fase III; y (ii) que la franquicia cripto más las inversiones netas (US$1.7B) valgan alrededor de su valor en libros. El precio no exige alquilar Helios II, pero sí la entrega en fecha de la fase II (2T27) y que CoreWeave pague 15 años. Ojo: el EV del pack (US$0.4B) y EV/revenue de 0.01x son artefactos; no usarlos.


### Conviccion: 0.35


### Caja neta terminal: -3500000000.0 · Dilucion esperada %: 0.08


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: CoreWeave alquiló 526 MW de carga IT crítica en Helios. La empresa anticipa un ingreso anual promedio de más de US$1B para las tres fases, con márgenes de EBITDA a nivel lease superiores al 90%, durante 15 años. El valor potencial total del contrato es de más de US$30B.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/exhibit992-glxyq32026ove.htm
  - **cited_text**: CoreWeave has leased 526 MW of critical IT capacity, generating anticipated average annual revenue of over $1B for the combined three phases
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [1]:
  - **claim_id**: c2
  - **contenido**: Galaxy entregó a CoreWeave, en fecha, 133 MW de carga IT crítica bajo la fase I del lease, que ya genera revenue.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/exhibit992-glxyq32026ove.htm
  - **cited_text**: Galaxy successfully delivered 133 MW of critical IT to CoreWeave on schedule under the Phase I lease agreement
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: 3T26: ingreso neto de US$323M y EBITDA ajustado de US$455M. La mayor parte vino de Treasury & Corporate (US$419M de adjusted gross profit) por apreciación de inversiones. No es recurrente.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/glxy-20260930xpressrelease.htm
  - **cited_text**: Q3 2026 net income of $323 million and diluted and adjusted EPS of $0.66 and $0.83
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 323000000.0
  - **escala**: 
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Al 30/09/2026: caja, stablecoins y Treasuries por US$4.9B (US$2.5B al 2T26). El aumento se explica por los fondos de la emisión de US$3.5B destinados a construir la fase II; no es caja libre. Contraste: cash_and_sti del pack = US$4.893B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/glxy-20260930xpressrelease.htm
  - **cited_text**: Total equity of $3.0 billion and cash, stablecoins, and U.S.
  - **source_date**: 2026-10-27
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 1324759000.0
  - **escala**: 
  - **periodo**: instant
- [4]:
  - **claim_id**: c5
  - **contenido**: En julio de 2026 Galaxy colocó US$3.5B en notas senior secured a 5 años (vencen en 2031), estructuradas al 85% loan-to-cost, para financiar la fase II de Helios.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/galaxy-digital-glxy-q2-2026-164553650.html
  - **cited_text**: we completed a private 144A offering of $3.5 billion of 5-year senior secured notes structured at an 85% loan to cost
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 3500000000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: El capex de la fase I/II fue de ~US$757M en el 3T26 (US$448M en el 2T26). Gran parte del capex restante de la fase II se concentra en el 1S27.
  - **tipo**: hecho
  - **source_url**: https://www.benzinga.com/news/26/10/62620565/galaxy-digital-q3-2026-earnings-call-transcript
  - **cited_text**: Phase 1 capital expenditures were approximately $757 million during the quarter, compared with $448 million in Q2.
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 757000000.0
  - **escala**: 
  - **periodo**: Q
- [6]:
  - **claim_id**: c7
  - **contenido**: Al cierre del 3T26, el segmento Data Centers tenía ~US$6.8B de activos y ~US$5.3B de pasivos. Es un activo apalancado.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.benzinga.com/news/26/10/62620565/galaxy-digital-q3-2026-earnings-call-transcript
  - **cited_text**: the Data Centers segment had approximately $6.8 billion in total assets and approximately $5.3 billion in total liabilities
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 5300000000.0
  - **escala**: 
  - **periodo**: instant
- [7]:
  - **claim_id**: c8
  - **contenido**: La acción cayó ~67% en seis meses y tocó un mínimo de 52 semanas (~US$11.77) el 20/11/2026. Coincide con una venta generalizada en cripto y acciones de IA. El CEO dice que está comprando acciones.
  - **tipo**: hecho
  - **source_url**: https://panews.io/articles/01a1ff3c-1b40-71e4-8c8c-4d78742d80a6
  - **cited_text**: fell 8% on Friday, with its weekly decline now exceeding 20%, amid a broader selloff in crypto and AI stocks
  - **source_date**: 2026-11-21
  - **known_at**: 2026-11-21
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: c9
  - **contenido**: Helios II (830 MW de potencia aprobada) no tiene inquilino. Galaxy se retiró de una negociación avanzada de lease en el verano de 2026.
  - **tipo**: estimacion
  - **source_url**: https://x.com/m0xt_/status/2115409013617934643
  - **cited_text**: Right next door sits Helios II: 830 MW of approved power with no tenant yet. Over the summer Galaxy was in advanced talks on a lease and walked away.
  - **source_date**: 2026-10-28
  - **known_at**: 2026-10-28
  - **materiality**: soporte
  - **verification**: search_summary
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: El segmento Digital Assets tuvo un EBITDA ajustado de −US$9M en el 3T26 (−US$11M en el 2T26). La franquicia cripto pierde plata a nivel EBITDA.
  - **tipo**: hecho
  - **source_url**: https://www.morningstar.com/news/pr-newswire/20261027to81841/galaxy-announces-third-quarter-2026-financial-results
  - **cited_text**: Digital Assets Adjusted EBITDA1 · ($9M) · ($11M)
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: -9000000.0
  - **escala**: 
  - **periodo**: Q

### tesis_claims_soporte
- c1
- c2
- c4

### bull
- **tesis**: El mercado vende GLXY como si fuera un proxy de cripto, pero tiene ~US$1B anual de renta contratada a 15 años con márgenes superiores al 90%. La fase II ya está financiada y se entrega en el 2T27. Cuando la renta de la fase II aparezca en resultados (US$675M/año), el EBITDA recurrente se multiplica por cerca de 4. Helios II (830 MW) es una opción gratis en un mercado donde la potencia lista escasea y el financiamiento de nuevos data centers se está restringiendo. La caída del 67% se explica por la beta a cripto e IA, no por el deterioro del contrato.
- **supuestos**:
  - Fase II entregada entre el 2T y el 3T27 sin sobrecosto material
  - CoreWeave cumple el lease
  - Helios II se alquila al menos parcialmente (≥300 MW de carga IT crítica) antes de 2028 a un inquilino grado de inversión o hyperscaler
  - Fase III financiada con deuda de proyecto, sin emitir acciones
  - Cripto vuelve a un EBITDA ≥ US$150M/año
- **contraste_con_calculadoras**: EBITDA terminal en 2029 de US$1.6B a 14x da un EV de US$22.4B. Con caja neta de −US$4B, el equity queda en ~US$18B, contra US$6.75B de market cap (~2.7x). Requiere el lease de Helios II, que hoy tiene tracción 0. Anclado a gr_sales_20_3y (~22%); le asigno P = 0.20.
- **evidencia**: []

### bear
- **tesis**: Galaxy es un developer apalancado con un solo inquilino de crédito débil (CoreWeave, sobreendeudado) y un negocio cripto que pierde plata a nivel EBITDA. Las notas de US$3.5B vencen en 2031, antes que el lease de 15 años: hay riesgo de refinanciación en un mercado de crédito para IA que se cierra. Si el ciclo de capex de IA se frena, CoreWeave renegocia o incumple. Helios II queda varado y el colateral (edificios especializados) vale mucho menos que el costo. El 3T26 'fuerte' fue apreciación de inversiones, no flujo.
- **supuestos**:
  - CoreWeave renegocia la renta a la baja o entra en distress entre 2027 y 2028
  - La fase II se atrasa o tiene sobrecostos que absorben la caja corporativa
  - Helios II sin inquilino hasta 2029
  - Cripto en bear market: el segmento sigue en pérdida y las inversiones se deprecian
  - Hace falta equity o deuda cara para la fase III o para refinanciar
- **contraste_con_calculadoras**: EBITDA de US$0.55B a 8x da un EV de US$4.4B. Con caja neta de −US$3.5B, el equity queda en ~US$0.9B (−85% contra el market cap), antes de emitir acciones. El downside no está acotado por la caja: los US$4.9B están comprometidos en capex y la deuda es senior.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del 4T26 y FY26 (10-K): avance del capex de la fase II y guidance de la fase III
  - **fecha_esperada**: 2027-02
  - **tipo**: earnings
- [1]:
  - **descripcion**: Primeras entregas de data halls de la fase II a CoreWeave (260 MW) y comienzo de la renta
  - **fecha_esperada**: 2027-Q2
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Contrato de lease vinculante para Helios II (830 MW)
  - **fecha_esperada**: 2027
  - **tipo**: contrato
- [3]:
  - **descripcion**: Financiamiento de la fase III (~133 MW de carga IT crítica)
  - **fecha_esperada**: 2027-H2
  - **tipo**: financiamiento

### red_flags
- [0]:
  - **tipo**: concentracion_contraparte
  - **severidad**: alta
  - **cita**:
    - **claim**: Los 526 MW contratados y >US$30B de valor de contrato dependen de un único inquilino, CoreWeave
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/exhibit992-glxyq32026ove.htm
    - **source_date**: 2026-10-27
    - **verification**: company_statement
- [1]:
  - **tipo**: apalancamiento_proyecto
  - **severidad**: alta
  - **cita**:
    - **claim**: US$3.5B en notas senior secured a 5 años al 85% LTC; el segmento Data Centers tiene US$5.3B de pasivos contra US$6.8B de activos
    - **source_url**: https://www.benzinga.com/news/26/10/62620565/galaxy-digital-q3-2026-earnings-call-transcript
    - **source_date**: 2026-10-27
    - **verification**: media_report
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar en el 10-Q del 3T26 el inventario completo de notas exchangeables (principal, precio de canje, capped call) ni reconciliar el conteo de acciones A+B (el pack implica ~584M contra 189M de clase A; 53.6M de acciones antidilutivas). flag_instrumentos_dilutivos=1.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001859392/000185939226000108/glxy-20260930xpressrelease.htm
    - **source_date**: 2026-10-27
    - **verification**: hypothesis
- [3]:
  - **tipo**: calidad_de_ganancias
  - **severidad**: media
  - **cita**:
    - **claim**: El EBITDA del 3T26 lo dominó la apreciación de inversiones (Treasury & Corporate, US$419M); Digital Assets tuvo EBITDA de −US$9M
    - **source_url**: https://www.morningstar.com/news/pr-newswire/20261027to81841/galaxy-announces-third-quarter-2026-financial-results
    - **source_date**: 2026-10-27
    - **verification**: media_report
- [4]:
  - **tipo**: movimiento_precio
  - **severidad**: media
  - **cita**:
    - **claim**: −67% en 6 meses, atribuido a la venta generalizada en cripto e IA (y al hackeo reportado de Binance). Lo explica la beta, no un evento específico de la empresa: hay que vigilar si hay información no pública sobre CoreWeave o Helios II.
    - **source_url**: https://panews.io/articles/01a1ff3c-1b40-71e4-8c8c-4d78742d80a6
    - **source_date**: 2026-11-21
    - **verification**: media_report

### falsador
- **afirmacion**: La renta de la fase II de Helios (260 MW de carga IT crítica para CoreWeave) empieza a facturarse a más tardar el 30/09/2027, y CoreWeave sigue al día con el lease.
- **fecha_limite**: 2027-09-30
- **que_lo_mataria**: Que al 30/09/2027 no haya entregas de data halls de la fase II con renta en curso, o que CoreWeave reporte renegociación o impago del lease de Helios. El EBITDA recurrente se quedaría en ~US$0.3B con US$5B+ de deuda que paga intereses.
- **id**: None
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: Comienzo de la renta de la fase II de Helios por parte de CoreWeave (contraparte)
  - **umbral**: ≥1 data hall de la fase II con renta en curso
  - **comparador**: Cronograma contractual del lease de la fase II (2T27) firmado con CoreWeave
  - **fuente_medicion**: 10-Q del 3T27 de Galaxy (leasing revenue del segmento Data Centers) y 10-Q de CoreWeave (compromisos de lease y comienzo de leases)
  - **accion_si_dispara**: Despertar al PM: recortar 50% y revisar la tesis de crédito de CoreWeave
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: fase2_rent_commencement
- **operador**: <=
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Entrega de la fase II (260 MW) a CoreWeave y comienzo de ~US$675M/año de renta
- **months_to_inflection**: 7
- **fundamental_impact_if_successful**: El EBITDA recurrente de data centers pasa de ~US$0.3B a ~US$0.9B anualizado y cubre con holgura los intereses de las notas de US$3.5B
- **independent_evidence**: La fase I se entregó en fecha y CoreWeave paga desde el 2T26 (leasing revenue reportado en el 3T26). El lease de la fase II está firmado y figura en filings de 2025. Lo que no tengo verificado: avance físico independiente de la fase II.
- **traccion_0_4**: 3
- **milestone_funding_coverage**: La fase II está 100% financiada (US$3.5B de notas más equity ya aportado; la caja de US$4.9B incluye esos fondos)
- **stress_funding_gap**: Si hay sobrecosto de 15–20% en la fase II (~US$0.6–0.8B) o caen las inversiones cripto, la caja corporativa se achica. Hay liquidez para cubrirlo, pero compite con la fase III.
- **subsequent_capital_need**: Fase III (~133 MW de carga IT crítica): probablemente US$1.5–2B adicionales de deuda de proyecto. Para Helios II (830 MW) harían falta >US$8B, financiables solo con un inquilino firmado.
- **dilution_exposure**: Moderada: SBC, canje de clase B a A (neutral si el market cap ya cuenta A+B) y notas exchangeables no inventariadas. Hay riesgo de emisión de acciones si se cierra el crédito para IA.
- **price_implied_requirements**: El precio exige ~11–12x sobre ~US$0.9–1.0B de EBITDA contratado de Helios a régimen, neto de ~US$6B de deuda; no exige Helios II. No requiere un CAGR heroico, sino ejecución y crédito del inquilino. La tasa base relevante es ejecución de megaproyectos (mega_ontime_onbudget ~8%); la fase I fue en fecha.
- **dependencia_politica_publica**: Baja. No depende de subsidios; sí de la interconexión en ERCOT y de la regulación de cripto en EE. UU. para el segmento de activos digitales.
- **critical_unverified_assumption**: Que CoreWeave, muy apalancado, cumpla 15 años de renta en Helios aun si se frena el capex de IA
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (fase II en 2029): la deuda de US$3.5B devenga intereses (~US$0.3B/año) sin renta que la cubra, la caja se consume y las notas vencen en 2031 con poco track record. Con alta probabilidad aparecen emisión de acciones o refinanciación cara. El retorno se destruye aunque el activo termine funcionando.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: -3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 4000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 950000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1700000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 550000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -2800000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 800000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5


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
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.325e+09 ≈ 1.325e+09)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [9]:
  - **claim_id**: c10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea