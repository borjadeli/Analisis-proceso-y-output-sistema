# LEU — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Enriquecimiento (SWU) · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Centrus Energy (LEU) tiene dos patas. (1) Segmento LEU: revende SWU y uranio enriquecido, en buena parte comprado a TENEX (Rusia) y a Orano. Es el ingreso de hoy (FY2025: $448.7M), pero con margen volátil y riesgo de sanciones. (2) Technical Solutions / expansión: opera la única cascada de HALEU con licencia de la NRC en EE.UU. (Piketon, 16 centrífugas) y está empezando una expansión comercial de enriquecimiento LEU+HALEU con centrífugas AC100M, que son tecnología de propiedad estadounidense. Ya empezó a enviar las primeras máquinas desde Oak Ridge (Q3-2026). Cuello: la capacidad de SWU occide

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.25
- **deuda_neta**: -1057300000.0
- **acciones**: 19899250.0
- **caja**: 2236100000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 270.9009, 'base': 71.1795, 'bear': 0.0}, 'e_v': 76.2249, 'precio': 89.78, 'retorno_esperado': -0.0322, 'perdida_bear': -1.0, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $37.90; hoy $89.78 (retorno esperado -3%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 420000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 5
  - **prob**: 0.15
  - **fcf_cumulative**: -600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 5
  - **prob**: 0.5
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 5000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 30000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 5
  - **prob**: 0.35
  - **fcf_cumulative**: -1800000000.0
  - **new_equity_proceeds**: 400000000.0
  - **new_equity_shares**: 10000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06

### Falsadores (ficha)
- [0]:
  - **id**: Si al 2027-12-31 el RPO firme (XBRL) sig
  - **afirmacion**: Si al 2027-12-31 el RPO firme (XBRL) sigue por debajo de $800M, el backlog contingente no se está convirtiendo en contratos vinculantes y la tesis de captura comercial de la expansión cae.
  - **metrica**: rpo
  - **operador**: <
  - **umbral**: 800000000.0
  - **fecha_limite**: 2027-12-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 37.8972
- **recorte**: 51.8774
- **salida**: 184.3706

### Factores de carga
- **demanda_nuclear**: 1.0
- **politica_industrial_us**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
Centrus Energy (LEU) tiene dos patas. (1) Segmento LEU: revende SWU y uranio enriquecido, en buena parte comprado a TENEX (Rusia) y a Orano. Es el ingreso de hoy (FY2025: $448.7M), pero con margen volátil y riesgo de sanciones. (2) Technical Solutions / expansión: opera la única cascada de HALEU con licencia de la NRC en EE.UU. (Piketon, 16 centrífugas) y está empezando una expansión comercial de enriquecimiento LEU+HALEU con centrífugas AC100M, que son tecnología de propiedad estadounidense. Ya empezó a enviar las primeras máquinas desde Oak Ridge (Q3-2026). Cuello: la capacidad de SWU occidental, sin Rusia, es escasa, y para HALEU casi no existe. ¿Por qué Centrus capturaría valor? Porque es la única tecnología de enriquecimiento de origen 100% estadounidense, cosa que pesa en usos de defensa/DOE y en la preferencia de política industrial, y porque ya tiene un contrato DOE de HALEU por $900M y un backlog contingente de $5.4B. ¿Por qué podría no capturarlo? Urenco USA (Eunice) y Orano (Oak Ridge) suman capacidad LEU con escala y costo probados, y GLE (láser, Paducah) y General Matter apuntan a lo mismo. En LEU comercial Centrus llega tarde y sub-escala: si el SWU se normaliza, el valor se lo quedan los incumbentes de bajo costo. Su ventaja real está en HALEU y en el nicho de origen estadounidense, un mercado que depende del despliegue de SMR/advanced reactors (todavía es una 'promesa'). No hay que confundir la escasez de SWU del sector con margen capturable por un entrante que construye a costo FOAK.


### Valuacion que exige el precio
A $88.78 el market cap es $1.83B y el EV ~$0.77B (caja $2.24B − deuda convertible $1.18B). Con 1.72x revenue y ~0.97x el RPO firme ($800M), el precio NO exige que la expansión sea un éxito pleno. Sí exige: (a) que la caja no se queme en una planta FOAK con sobrecostos y (b) que el segmento LEU de reventa siga existiendo. Leído así, el mercado le da al negocio operativo + la opción de expansión un valor parecido a ~1-1.5 años de revenue. Para que eso sea barato alcanza con convertir una fracción del backlog contingente de $5.4B en contratos firmes y con que la planta entregue SWU a costo competitivo hacia 2029-2031. Ojo: con el ritmo de capex que viene, la caja neta de hoy es caja comprometida, no un piso.


### Conviccion: 0.35


### Caja neta terminal: 360000000.0 · Dilucion esperada %: 0.25


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue Q3-2026 de $55.5M vs $74.9M en Q3-2025
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: Revenue of $55.5 million, compared to revenue of $74.9 million in Q3 2025
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 55.5
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Ganancia neta GAAP Q3-2026 de $31.6M, pero pérdida neta ajustada non-GAAP de $9.4M (la ganancia GAAP la explican partidas no operativas)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: Non-GAAP adjusted net loss (1) of $9.4 million
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: El backlog contingente de enriquecimiento LEU+HALEU creció a $5.4B (era $3.0B en Q2-2026). Es contingente: depende de que la expansión se construya
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: Grew contingent Low-Enriched Uranium (LEU) and High-Assay Low-Enriched Uranium (HALEU) enrichment backlog to $5.4 billion
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 5400000000.0
  - **escala**: 
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Terminó de fabricar y empezó a enviar centrífugas desde Oak Ridge antes de la meta de fin de año; cerró los contratos de supply-chain crítica y el primer paquete certificado para construcción
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: Completed manufacturing and began shipping centrifuges from Oak Ridge, Tennessee, ahead of year-end target
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Firmó con el DOE un contrato de enriquecimiento de HALEU por $900M (Q2-2026)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026053433/ex991-10q2026_08x05.htm
  - **cited_text**: Signed $900 million High-Assay, Low-Enriched Uranium (HALEU) Enrichment award contract with U.S. Department of Energy
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 900000000.0
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Firmó un primer acuerdo comercial de suministro de HALEU a gran escala que 'potencialmente' incluye prepagos
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026053433/ex991-10q2026_08x05.htm
  - **cited_text**: Signed first-of-a-kind, large-scale commercial HALEU supply agreement that potentially includes prepayments
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Caja de $2,236.1M al 30-09-2026 (XBRL del 10-Q)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: cash = 2236100000 (SEC XBRL companyfacts, 10-Q Q3-2026)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 2236.1
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Deuda de largo plazo de $1,178.8M (principalmente notas convertibles) al 30-09-2026
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: long_term_debt = 1178800000 (SEC XBRL companyfacts, 10-Q Q3-2026)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 1178.8
  - **escala**: M
  - **periodo**: instant
- [8]:
  - **claim_id**: C9
  - **contenido**: Ganancia bruta Q3-2026 negativa, de -$10.6M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: gross_profit_q = -10600000 (SEC XBRL companyfacts)
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: -10.6
  - **escala**: M
  - **periodo**: Q
- [9]:
  - **claim_id**: C10
  - **contenido**: Revenue Q2-2026 de $176.1M: el ingreso del segmento LEU es muy lumpy según el timing de entregas
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026053433/ex991-10q2026_08x05.htm
  - **cited_text**: Revenue of $176.1 million, compared to revenue of $154.5 million in Q2 2025
  - **source_date**: 2026-08-05
  - **known_at**: 2026-08-05
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 176.1
  - **escala**: M
  - **periodo**: Q
- [10]:
  - **claim_id**: C11
  - **contenido**: La caja neta (~$1.06B) equivale a ~58% del market cap ($1.83B); EV de ~$0.77B, apenas 1.72x el revenue FY2025
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
  - **cited_text**: Derivado del data pack: cash 2236.1M - LTD 1178.8M; EV 773.2M
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C3
- C4
- C5
- C7
- C8

### bull
- **tesis**: Centrus es el único enriquecedor de tecnología estadounidense con licencia NRC para HALEU, en un mercado occidental de SWU estructuralmente corto tras la prohibición del uranio ruso. Con $2.2B de caja, el contrato DOE de $900M y un backlog contingente de $5.4B, la expansión de Piketon (centrífugas ya en envío) entra en producción hacia 2029-2031 con contratos a precios de SWU altos. Eso lleva el revenue a ~$1.4B con margen EBITDA ~30%. La caja ya está levantada, así que la dilución adicional es baja.
- **supuestos**:
  - Las primeras cascadas comerciales operan hacia 2029-2030 sin sobrecosto mayor al 30%
  - El SWU de largo plazo se mantiene >$150/SWU en términos reales
  - ≥50% del backlog contingente se vuelve firme antes de 2028
  - El segmento LEU de reventa sobrevive vía waivers u otros proveedores hasta que la planta propia produzca
  - Revenue 2031 ~$1.4B, EBITDA 30%, múltiplo 14x EBITDA (utility-like contratada con crecimiento)
- **contraste_con_calculadoras**: El bull exige ~25% de CAGR del revenue por 5 años y una planta en fecha y presupuesto. Tasa base: megaproyecto on-time/on-budget ~8%, de ahí P(bull)=0.15. Con un EV de $0.77B, el precio paga muy poco de este escenario: es asimétrico solo si la ejecución sale.
- **evidencia**: []

### bear
- **tesis**: Centrus es un revendedor de SWU ruso con una planta FOAK que compite contra incumbentes de escala (Urenco USA, Orano Oak Ridge) y entrantes láser (GLE). El backlog de $5.4B es contingente, no firme. El margen bruto ya es negativo (Q3-2026: -$10.6M) y el revenue cae interanual. Si se cortan los suministros de TENEX o el costo de la expansión se dispara (lo típico en nuclear FOAK), la caja de $2.2B se consume en capex mientras la deuda convertible de $1.18B queda senior. Para terminar la planta haría falta emitir acciones a precios bajos. Cuando el SWU se normalice con la nueva capacidad occidental, Centrus quedaría como productor de alto costo, y el HALEU dependería de reactores avanzados que llegan tarde.
- **supuestos**:
  - Cortes o fin de waivers para el suministro TENEX golpean el segmento LEU entre 2027 y 2028
  - Sobrecosto de la expansión >50% y atraso de ≥2 años (tasa base nuclear/megaproyecto)
  - El SWU spot cae hacia ~$120 cuando entran Urenco, Orano y GLE
  - El backlog contingente no se convierte: los clientes optan por los incumbentes
  - Revenue terminal ~$300M con EBITDA ~$30M, múltiplo 8x; emisión de ~$400M a ~$40/acción
- **contraste_con_calculadoras**: En el bear el valor terminal es ≈ negocio de reventa residual + caja remanente − convertibles. Con el FCF acumulado en -$1.8B la caja neta se vuelve negativa y el equity vale una fracción del precio actual. No hay piso de caja porque la caja se gasta en la planta.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados FY2026 (10-K): conversión de backlog contingente a firme y guidance de capex de la expansión
  - **fecha_esperada**: 2027-02-15
  - **tipo**: earnings
- [1]:
  - **descripcion**: Instalación y arranque de las primeras centrífugas nuevas en Piketon
  - **fecha_esperada**: 2027-H2
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Definición de los prepagos del acuerdo comercial de HALEU y de nuevos contratos firmes de LEU con utilities
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [3]:
  - **descripcion**: Estado de los waivers de importación de uranio ruso (TENEX) y de la oferta para 2028
  - **fecha_esperada**: 2027-12-31
  - **tipo**: regulatorio
- [4]:
  - **descripcion**: Órdenes de tarea bajo el contrato DOE de HALEU por $900M
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: Con un precio de $88.78 y market cap de $1.83B por debajo de la caja bruta, es muy probable que la acción haya caído >30% en 6 meses. No pude verificar la causa (se agotó la búsqueda). Además hay divergencia de acciones (flag_shares_divergentes=1)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: calidad_de_ganancias
  - **severidad**: media
  - **cita**:
    - **claim**: GAAP net income de $31.6M vs pérdida ajustada de $9.4M en Q3-2026; ganancia bruta negativa
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: backlog_contingente
  - **severidad**: media
  - **cita**:
    - **claim**: El backlog de $5.4B es 'contingent' (depende de construir la expansión), no RPO firme (RPO XBRL = $800M)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: dependencia_proveedor_sancionado
  - **severidad**: alta
  - **cita**:
    - **claim**: El segmento LEU depende en buena parte de SWU de TENEX (Rusia), sujeto a la prohibición de importación y a waivers
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001065059/000162828026070229/ex991-10q2026_11x04.htm
    - **source_date**: 2026-11-04
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si al 2027-12-31 el RPO firme (XBRL) sigue por debajo de $800M, el backlog contingente no se está convirtiendo en contratos vinculantes y la tesis de captura comercial de la expansión cae.
- **fecha_limite**: 2027-12-31
- **que_lo_mataria**: RPO < $800M en el 10-K FY2027, o SWU de largo plazo (UxC/TradeTech) < $130/SWU, que dejaría a la planta FOAK sin economía frente a Urenco y Orano
- **id**: F-LEU-RPO-2027
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Indicador de precio SWU de largo plazo (USD/SWU)
  - **umbral**: < 130 USD/SWU
  - **comparador**: Costo marginal de la nueva capacidad occidental (Urenco USA / Orano Project IKE) y precio que sostiene la expansión de Centrus
  - **fuente_medicion**: UxC y TradeTech, publicación mensual del indicador de SWU de largo plazo
  - **accion_si_dispara**: Despertar al PM; recortar 50% y revisar si el backlog contingente sigue siendo económico
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: rpo
- **operador**: <
- **umbral**: 800000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Primeras centrífugas nuevas instaladas y operando en Piketon + conversión de backlog contingente en contratos firmes (RPO > $1.5B)
- **months_to_inflection**: 18
- **fundamental_impact_if_successful**: Valida producción propia de SWU/HALEU de origen estadounidense y reduce la dependencia de TENEX; abre el camino a ~$1B+ de revenue contratado de largo plazo
- **independent_evidence**: Contrato DOE de HALEU por $900M (contraparte gubernamental vinculante); prohibición legal de importaciones rusas que deja corto al mercado occidental; centrífugas fabricadas y en envío (8-K del Q3-2026)
- **traccion_0_4**: 2
- **milestone_funding_coverage**: La caja de $2.24B (levantada sobre todo vía convertibles y equity) más el contrato DOE parece cubrir la primera fase hasta la inflexión. El costo total de la expansión no está verificado en este dossier
- **stress_funding_gap**: Con sobrecosto del 50% y caída del segmento LEU, la caja neta (~$1.06B) podría agotarse antes de completar la escala comercial; probable gap de $0.5-1B hacia 2029
- **subsequent_capital_need**: Fases posteriores de cascadas (multi-$B) para alcanzar escala competitiva en LEU; financiables con prepagos de clientes y DOE, o con dilución
- **dilution_exposure**: Convertibles de ~$1.2B (hoy out of the money a $88.78) + probable emisión futura. Dilución esperada ~25% a 5 años
- **price_implied_requirements**: EV de $0.77B ≈ 1.7x revenue: el precio exige poco del bull, pero sí que la caja no se destruya. El bull requiere ~25% de CAGR a 5 años (tasa base ~12% para ≥20%) y un megaproyecto on-time (~8%)
- **dependencia_politica_publica**: Alta. El contrato DOE de $900M es obligado; la prohibición de uranio ruso es ley; la preferencia por tecnología de origen estadounidense y la demanda de HALEU dependen de programas de DOE y DoD que una nueva administración puede repriorizar
- **critical_unverified_assumption**: Que las centrífugas AC100M produzcan SWU a costo competitivo con Urenco a escala comercial y que los clientes firmen contratos vinculantes a precios que paguen la planta
- **test_de_atraso**: Si todo sale bien pero dos años tarde (planta en 2031-2033), el capex extra y la quema de caja se comen buena parte de la caja neta. Probablemente habría que emitir equity, el SWU podría haberse normalizado con la capacidad de Urenco, Orano y GLE, y el retorno se acerca a cero o negativo para el común aunque la tecnología funcione
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 420000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 30.0
  - **anios**: 5
  - **prob**: 0.15
  - **ancla_tasa_base**: mega_ontime_onbudget
  - **fcf_cumulative**: -600000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 150000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 17.0
  - **anios**: 5
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 5000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 30000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 10.0
  - **anios**: 5
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1800000000.0
  - **new_equity_proceeds**: 400000000.0
  - **new_equity_shares**: 10000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: demanda_nuclear
  - **intensidad**: 1.0
- [1]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: infra
- **arquetipo_confirmado**: infra
- **override_razon**: None
- **metrica_obligatoria_nombre**: cobertura del EV por revenue contratado (valor_contratado_ajustado/EV a RPO/EV)
- **metrica_obligatoria_bajo**: 0.27
- **metrica_obligatoria_alto**: 1.03
- **banda_inputs**:
  - **cobertura_ig_bajo**: 0.27
- **precio_referencia**: 88.78
- **financing_gap**: None
- **permanent_loss_mechanism**: La planta FOAK consume la caja con sobrecostos mientras se cae la reventa de SWU ruso y el SWU se normaliza; las convertibles senior ($1.18B) y la emisión a precios bajos dejan al común con poco valor.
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
  - **motivo**: XBRL: coincide (5.55e+07 ≈ 5.55e+07)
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
  - **motivo**: XBRL: coincide (2.236e+09 ≈ 2.236e+09)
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
  - **motivo**: XBRL: coincide (-1.06e+07 ≈ -1.06e+07)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 1.761e+08 vs XBRL 5.55e+07
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
- central C4: fuente NO primaria (company_statement) — no es un hecho verificado
- central C5: fuente NO primaria (company_statement) — no es un hecho verificado
- central C8: fuente NO primaria (company_statement) — no es un hecho verificado
- no-central C10 contradice XBRL: difiere: claim 1.761e+08 vs XBRL 5.55e+07
- calibración bull (D3): ancla 'mega_ontime_onbudget' no verificada contra la fuente — informa, no gatea