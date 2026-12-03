# WULF — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Mineros de bitcoin reconvertidos a HPC/IA (power + sitios) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-17 · **Conocido hasta:** 2026-11-06 · **Visto hasta:** None


## Tesis (resumen de la ficha)

TeraWulf (WULF) era minero de bitcoin y se está pasando a arrendar infraestructura HPC/IA: energía interconectada y naves en Lake Mariner (NY) más el campus Muskie (1 GW contratado según IR). Lo nuevo es que la transición ya se ve en los números. En el 3T-2026 facturó $76,2M y, según la empresa, $63,0M (~83%) son renta HPC; el revenue del trimestre se confirma en el XBRL. Además vendió su 50,1% del JV de Abernathy: cobró $250M y espera más pagos, el próximo de $150M antes del 31-dic-2026. Es reciclaje de capital: Abernathy deja de ser parte del upside propio y pasa a ser caja. CAPTURA DE VALOR

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.25
- **deuda_neta**: 2947873000.0
- **acciones**: 501521605.0
- **caja**: 1602127000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 28.3596, 'base': 9.1272, 'bear': 0.0}, 'e_v': 7.9668, 'precio': 13.2, 'retorno_esperado': -0.1186, 'perdida_bear': -1.0, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $4.56; hoy $13.20 (retorno esperado -12%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1800000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.12
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 800000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 250000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 4
  - **prob**: 0.38
  - **fcf_cumulative**: -500000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.1

### Falsadores (ficha)
- [0]:
  - **id**: Al 2027-12-31 WULF tiene la renta HPC de
  - **afirmacion**: Al 2027-12-31 WULF tiene la renta HPC de Lake Mariner facturando según el cronograma (≥$300M anualizados) y Muskie firmó al menos 200 MW críticos con un inquilino IG o con backstop de un hyperscaler
  - **metrica**: Al 2027-12-31 WULF tiene la renta HPC de Lake Mariner factur
  - **operador**: None
  - **umbral**: None
  - **fecha_limite**: 2027-12-31
  - **tipo**: BLANDO
  - **consecuencia**: REVISION
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 4.555
- **recorte**: 5.8558
- **salida**: 20.8452

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-17


### Negocio y posicion en el cuello
TeraWulf (WULF) era minero de bitcoin y se está pasando a arrendar infraestructura HPC/IA: energía interconectada y naves en Lake Mariner (NY) más el campus Muskie (1 GW contratado según IR). Lo nuevo es que la transición ya se ve en los números. En el 3T-2026 facturó $76,2M y, según la empresa, $63,0M (~83%) son renta HPC; el revenue del trimestre se confirma en el XBRL. Además vendió su 50,1% del JV de Abernathy: cobró $250M y espera más pagos, el próximo de $150M antes del 31-dic-2026. Es reciclaje de capital: Abernathy deja de ser parte del upside propio y pasa a ser caja. CAPTURA DE VALOR (sin cambios): lo escaso es la energía interconectada lista en 12-24 meses. WULF cobra una renta de infraestructura parecida a la de un REIT apalancado; el margen de cómputo queda en el inquilino, Fluidstack, y en Google como backstop (dato previo, sin re-verificar). Ese valor se pierde si la interconexión deja de ser escasa (BTM, IREN/CIFR/HUT/CORZ/GLXY o hyperscalers que construyen solos) o si un inquilino concentrado y sin grado de inversión renegocia. Lo capturable sigue siendo MW entregados × renta/MW, financiado con deuda. Que el sector crezca no garantiza nada para WULF.


### Valuacion que exige el precio
Market cap de $5,91B. El EV del pack es $7,37B, pero usa una deuda de $3,06B de may-2026 (dato viejo, probablemente subestimado) y caja no restringida de $1,60B. El revenue del 3T ($76,2M) anualizado da ~$305M y la renta HPC anualizada ~$252M, así que el EV/ventas run-rate es ~24x (43,8x contra ventas FY25). Con el EBITDA ajustado todavía negativo (-$12,8M), el precio sigue exigiendo ~$550-650M de EBITDA estabilizado a 12-14x. Equivale a ~300+ MW críticos facturando a ~$1,8-2M de EBITDA/MW/año hacia 2028-29. Eso es el backlog contratado entregado a tiempo más una parte de Muskie con inquilino. Dos cambios respecto del dossier previo: la venta de Abernathy saca ese upside y lo convierte en caja (~$400M+), y la dilución interanual fue 19,8%. La suba de +34% reciente no está explicada con evidencia: puede deberse al 8-K del 4-nov (ítem 1.01), cuyo contenido no pude leer. FRESCURA: el revenue y el balance del 10-Q del 6-nov son frescos (11 días). El contenido del 8-K y el inventario de converts no están re-verificados.


### Conviccion: 0.25


### Caja neta terminal: -3000000000.0 · Dilucion esperada %: 0.25


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del 3T-2026 de $76,2M
  - **tipo**: hecho
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: Generated third-quarter revenue of $76.2 million
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: revenue
  - **valor_num**: 76.23
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: La renta HPC del 3T-2026 fue $63,0M, ~83% del revenue
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: HPC lease revenue reaches $63.0 million, representing ~83% of third-quarter revenue
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Vendió su 50,1% del JV Abernathy: cobró $250M en el trimestre y espera $150M más antes del 31-dic-2026, más otros pagos
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: Completed the sale of the Company's 50.1% interest in the Abernathy Joint Venture, receiving $250 million of cash consideration
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Caja, equivalentes y caja restringida de ~$2,4B al cierre del 3T. La caja no restringida según XBRL es $1,60B
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: Ended the quarter with approximately $2.4 billion of cash, cash equivalents and restricted cash.
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja (XBRL) de $1.602M al cierre del 3T-2026
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
  - **cited_text**: cash = 1602127000 USD (10-Q 2026-11-06)
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 1602.127
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Pérdida operativa del 3T-2026 de -$88,2M: la renta HPC todavía no cubre la estructura de costos y depreciación
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
  - **cited_text**: operating_income_loss_q = -88225000 USD
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -88.225
  - **escala**: M
  - **periodo**: Q
- [6]:
  - **claim_id**: C7
  - **contenido**: Patrimonio neto de $870,7M (vs $147M previo), inflado por la ganancia no monetaria por valor razonable de warrants
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
  - **cited_text**: stockholders_equity = 870682000 USD
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: stockholders_equity
  - **valor_num**: 870.682
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Ganancia neta de ~$709,9M en el 3T por cambio no monetario en el valor razonable de warrants; EBITDA ajustado de ~-$12,8M
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: Non-GAAP Adjusted EBITDA was approximately $(12.8) million.
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: WULF Compute avanza dentro de la guía de costo de $8-10M por MW crítico de IT
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
  - **cited_text**: previously disclosed cost guidance of $8 million to $10 million per critical IT MW
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: 501,5M de acciones en circulación (+19,8% interanual)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
  - **cited_text**: shares_outstanding = 501521605 (2026-11-06) vs 418681881 (2025-11-10)
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 501.521605
  - **escala**: M
  - **periodo**: instant
- [10]:
  - **claim_id**: C11
  - **contenido**: 8-K del 2026-11-04 con ítems 1.01 (acuerdo material), 7.01, 8.01 y 9.01; contenido NO verificado (falló el buscador)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001083301&type=8-K
  - **cited_text**: 8-K/1.01,7.01,8.01,9.01 2026-11-04
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-17
  - **materiality**: central
  - **verification**: search_summary
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: El inquilino HPC principal es Fluidstack, con backstop parcial de Google a cambio de warrants (dato previo, no re-verificado)
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001083301&type=8-K
  - **cited_text**: (conocimiento previo del analista; sin cita en esta sesión)
  - **source_date**: 2025-08-14
  - **known_at**: 2026-11-17
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: 77,7M de warrants en circulación (XBRL)
  - **tipo**: hecho
  - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
  - **cited_text**: warrants_outstanding = 77704450 shares
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C5
- C6
- C10

### bull
- **tesis**: La transición ya está en los números: la renta HPC es ~83% del revenue y es recurrente, con construcción dentro de la guía de $8-10M/MW. La energía interconectada sigue siendo el cuello en 2026-2029. Lake Mariner se termina de entregar, Muskie (1 GW) firma un segundo inquilino de calidad y la venta de Abernathy aporta caja para financiar el equity sin una emisión grande. El negocio se revaloriza a 14x+ EBITDA de infraestructura contratada.
- **supuestos**:
  - ~$1,8B de EBITDA a 2030 (≈900+ MW críticos facturando)
  - Muskie con inquilino IG o con backstop antes de fin de 2027
  - Construcción dentro de $8-10M/MW y sin atrasos mayores
  - Deuda nueva disponible a costo razonable (~$2,5B)
- **contraste_con_calculadoras**: El bull exige multiplicar el EBITDA por ~7-10x en 4 años, un CAGR de revenue >50%. Se ancla en gr_sales_30_5y (~6%) porque parte está contratada. P(bull)=0,12, apenas 2x el ancla: está justificado por el backlog firmado, pero no más.
- **evidencia**: []

### bear
- **tesis**: WULF es un desarrollador apalancado con un solo inquilino de facto, una startup neocloud. Aun con $63M trimestrales de renta HPC, el EBITDA ajustado es negativo y la pérdida operativa fue de -$88M en el trimestre. La utilidad neta de $710M es contable (valor razonable de warrants) y no caja. Vender Abernathy para hacer caja indica que el balance no alcanza para todo. Si Fluidstack renegocia o la demanda de GPU se normaliza, el backstop de Google cubre solo una parte de las rentas y no protege al equity. Encima, IREN/CIFR/HUT/CORZ/GLXY ofrecen la misma energía y Muskie se queda sin inquilino. La deuda devenga intereses, la dilución corre a ~20% anual y converts y warrants pesan sobre el equity.
- **supuestos**:
  - Muskie sin inquilino a fines de 2027
  - EBITDA terminal de ~$250M (solo Lake Mariner, con renta parcial)
  - Múltiplo de 8x por riesgo de contraparte
  - Emisión de ~$300M a ~$5/acción
- **contraste_con_calculadoras**: Con EV 8×$250M = $2,0B y una deuda neta terminal de ~-$1,7B, el equity residual es ~$0,3B sobre ~560M de acciones, <$1/acción. El downside no está acotado por la caja: la deuda es senior.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Leer el 8-K del 2026-11-04 (ítem 1.01): ¿lease nuevo (Muskie), financiamiento o modificación con Fluidstack/Google?
  - **fecha_esperada**: 2026-11-30
  - **tipo**: contrato
- [1]:
  - **descripcion**: Cobro de $150M de la venta de Abernathy
  - **fecha_esperada**: 2026-12-31
  - **tipo**: financiamiento
- [2]:
  - **descripcion**: Resultados del 4T-2026 / 10-K: run-rate de renta HPC y EBITDA ajustado positivo
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [3]:
  - **descripcion**: Firma de inquilino para Muskie
  - **fecha_esperada**: 2027-12-31
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: Suba de +34% y 8-K con ítem 1.01 del 2026-11-04 cuyo contenido no pude verificar (falló el buscador)
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001083301&type=8-K
    - **source_date**: 2026-11-04
    - **verification**: search_summary
- [1]:
  - **tipo**: calidad_de_ganancias
  - **severidad**: media
  - **cita**:
    - **claim**: Ganancia neta de $709,9M por cambio no monetario en el valor razonable de warrants, con EBITDA ajustado de -$12,8M
    - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
    - **source_date**: 2026-11-06
    - **verification**: company_statement
- [2]:
  - **tipo**: dilucion
  - **severidad**: media
  - **cita**:
    - **claim**: Acciones en circulación +19,8% interanual (501,5M vs 418,7M)
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
    - **source_date**: 2026-11-06
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: concentracion_contraparte
  - **severidad**: alta
  - **cita**:
    - **claim**: La renta HPC (~83% del revenue) depende esencialmente de Fluidstack, un neocloud sin grado de inversión
    - **source_url**: https://investors.terawulf.com/news-events/press-releases/detail/149/terawulf-reports-third-quarter-2026-results
    - **source_date**: 2026-11-06
    - **verification**: analyst_prior
- [4]:
  - **tipo**: dato_desactualizado
  - **severidad**: media
  - **cita**:
    - **claim**: La deuda de largo plazo del pack ($3,06B) es de may-2026; el inventario de converts no está re-verificado
    - **source_url**: https://data.sec.gov/api/xbrl/companyfacts/CIK0001083301.json
    - **source_date**: 2026-05-08
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Al 2027-12-31 WULF tiene la renta HPC de Lake Mariner facturando según el cronograma (≥$300M anualizados) y Muskie firmó al menos 200 MW críticos con un inquilino IG o con backstop de un hyperscaler
- **fecha_limite**: 2027-12-31
- **que_lo_mataria**: Que no haya lease vinculante en Muskie al 2027-12-31, o que Fluidstack renegocie/atrase rentas, o que la renta HPC trimestral caiga por debajo de $63M
- **id**: None
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: MW críticos con lease vinculante en Muskie con contraparte IG/backstop de hyperscaler; renta HPC trimestral
  - **umbral**: ≥200 MW firmados y renta HPC ≥$75M/trimestre
  - **comparador**: Leases HPC firmados por pares (IREN, CIFR, HUT, CORZ, GLXY) con hyperscalers en el mismo período
  - **fuente_medicion**: 8-K ítem 1.01 y 10-Q/10-K de WULF en EDGAR; 8-K de los pares
  - **accion_si_dispara**: Bajar a watchlist y recortar la posición; la tesis de segunda ola cae
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: None
- **operador**: None
- **umbral**: None
- **tipo**: BLANDO
- **consecuencia**: REVISION

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: EBITDA ajustado positivo y renta HPC ≥$75M/trimestre con Lake Mariner entregado, más un lease vinculante en Muskie
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Pasa de EBITDA negativo a run-rate de ~$400-600M, con flujo contratado que permite refinanciar a menor costo
- **independent_evidence**: $63M/trimestre de renta HPC ya facturada (10-Q 3T-2026, revenue confirmado por XBRL); pares como IREN y CIFR firmaron leases con hyperscalers
- **traccion_0_4**: 4
- **milestone_funding_coverage**: $1,6B de caja no restringida (~$2,4B incluyendo restringida) más $150M+ pendientes de Abernathy, para terminar la fase actual a $8-10M/MW. Muskie NO está financiado
- **stress_funding_gap**: Runway en estrés de 12,5 meses. Si Fluidstack se atrasa, el gap se cubre con ATM/deuda y diluye
- **subsequent_capital_need**: Muskie a escala de cientos de MW requiere varios miles de millones de dólares en deuda de proyecto
- **dilution_exposure**: ~20% anual reciente, más 77,7M de warrants y convertibles con overhang
- **price_implied_requirements**: ~$550-650M de EBITDA estabilizado a 12-14x, ≈300+ MW facturando hacia 2028-29. Implica un CAGR de revenue >30% por 5 años, que lograron ~6% de las empresas (gr_sales_30_5y), aunque parte está contratado
- **dependencia_politica_publica**: Baja: no depende de subsidios. Sí depende de permisos e interconexión en NY (NYISO/PSC)
- **critical_unverified_assumption**: Que el backstop de Google sobre las rentas de Fluidstack siga vigente y alcance para proteger el servicio de la deuda; tampoco verifiqué qué firmó el 8-K del 4-nov
- **test_de_atraso**: Si todo sale bien pero dos años tarde, la deuda devenga y la caja de $1,6B se consume. Haría falta emitir ~$1B+ a precio bajo o deuda cara, y la dilución acumulada (>40%) lleva el retorno por acción a ~0 o negativo. El equity sobrevive gracias al flujo de Lake Mariner, pero sin upside
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.12
  - **ancla_tasa_base**: gr_sales_30_5y
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 2500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 250000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.38
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -500000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 60000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.1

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
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.623e+07 ≈ 7.623e+07)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.602e+09 ≈ 1.602e+09)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-8.822e+07 ≈ -8.822e+07)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.707e+08 ≈ 8.707e+08)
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
  - **motivo**: procedencia trazable (company_statement)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.015e+08 ≈ 5.015e+08)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [12]:
  - **claim_id**: C13
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas

- no-central C11 sin procedencia
- no-central C12 sin procedencia
- no-central C13 sin procedencia
- calibración bull (D3): ancla 'gr_sales_30_5y' no verificada contra la fuente — informa, no gatea