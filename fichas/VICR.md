# VICR — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-10-26 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Vicor diseña y fabrica módulos de potencia de alta densidad (arquitectura 'factorized power', conversión 48V→punto de carga y Vertical Power Delivery, VPD) en su propia fab de Andover, y monetiza además su cartera de patentes vía licencias/royalties. Cuello: la entrega de potencia a aceleradores de IA de >1-2 kW por paquete, donde la densidad de corriente y las pérdidas en el último centímetro limitan el diseño. Captura de valor: Vicor captura por DOS vías — producto (backlog de un año de ~$406M) y royalties de licencias de PI (Q3-26 royalty $66,6M, piso Q4 ≥$43M según la empresa), lo que le p

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: -513137000.0
- **acciones**: 34430882.0
- **caja**: 513137000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 490.1999, 'base': 251.3305, 'bear': 54.7598}, 'e_v': 221.0236, 'precio': 155.68, 'retorno_esperado': 0.0916, 'perdida_bear': -0.6483, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $126.37; hoy $155.68 (retorno esperado 9%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 720000000.0
  - **multiplo_salida**: 22.0
  - **anios**: 4
  - **prob**: 0.12
  - **fcf_cumulative**: 1200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.04
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 385000000.0
  - **multiplo_salida**: 20.0
  - **anios**: 4
  - **prob**: 0.58
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 90000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.3
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue FY2027 reportado en el 10-
  - **afirmacion**: Si el revenue FY2027 reportado en el 10-K es menor a $650M (≈ run-rate de Q3-2026 anualizado menos el catch-up), la tesis de que la nueva base de royalty+VPD es recurrente cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 650000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 126.371
- **recorte**: 162.459
- **salida**: 360.3116

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **cadena_semis**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Vicor diseña y fabrica módulos de potencia de alta densidad (arquitectura 'factorized power', conversión 48V→punto de carga y Vertical Power Delivery, VPD) en su propia fab de Andover, y monetiza además su cartera de patentes vía licencias/royalties. Cuello: la entrega de potencia a aceleradores de IA de >1-2 kW por paquete, donde la densidad de corriente y las pérdidas en el último centímetro limitan el diseño. Captura de valor: Vicor captura por DOS vías — producto (backlog de un año de ~$406M) y royalties de licencias de PI (Q3-26 royalty $66,6M, piso Q4 ≥$43M según la empresa), lo que le permite cobrar incluso cuando un competidor (MPWR, Infineon, Renesas con VRM multifase) gana el socket. El riesgo estructural es justamente ése: en 2023-24 MPWR desplazó a Vicor en el principal cliente de GPUs con multifase lateral, demostrando que el cuello puede resolverse por otro camino; la tesis de captura hoy depende de que VPD de 2ª generación gane sockets y de que las licencias sean recurrentes y no acuerdos únicos de litigio. El crecimiento del capex de IA no es automáticamente capturable por Vicor.


### Valuacion que exige el precio
EV $6,66B (14,7x revenue FY25; ~9,6x run-rate normalizado ~$690M con royalty en el piso de $43M/trim). FCF yield del pack 1,66% (sobre FY25). Con EBIT normalizado ~$220M (~$175M después de impuestos) el precio exige ~15% CAGR de owner-earnings por ~8-10 años, o equivalente: revenue ~ $1,1B en 2030 con margen EBITDA ~35% y salida 20x EBITDA sólo da ~5%/año. El precio ya descuenta que el royalty Q3 no fue un pico de catch-up y que VPD gen-2 gana sockets. Tasa base: sostener ≥20% CAGR 5 años ~12%.


### Conviccion: 0.45


### Caja neta terminal: 1200000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos netos Q3-2026 de $197,1M, +37,5% secuencial vs $143,4M en Q2-2026.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: Total net revenues increased 37.5% to $197,114,000 for the third quarter of 2026, from $143,352,000 for the second quarter of 2026.
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 197114000.0
  - **escala**: 
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Margen bruto Q3-2026 $134,7M (68,3%) vs $63,5M (57,5%) en Q3-2025.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: Gross margin for the third quarter of 2026 increased $71,167,000, or 112.1%, to $134,680,000, from $63,513,000 for the third quarter of 2025.
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: gross_profit
  - **valor_num**: 134680000.0
  - **escala**: 
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: El salto de Advanced Products (+112% a $138,9M) se explica principalmente por royalties de un NUEVO acuerdo de licencia firmado en Q3-2026, además de volumen.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: higher royalty revenue due to a new license agreement entered into during the quarter ended September 30, 2026 and volume increases due to improved market demand
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Brick Products Q3-2026 $58,3M, +29,7% interanual.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: Brick Products | | 58,253 | | 44,917 | | 13,336 | | 29.7%
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 58253000.0
  - **escala**: 
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: Resultado operativo Q3-2026 de $72,1M (XBRL del 10-Q).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: OperatingIncomeLoss Q3 2026: 72,148 (thousands) — XBRL companyfacts del 10-Q
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 72148000.0
  - **escala**: 
  - **periodo**: Q
- [5]:
  - **claim_id**: C6
  - **contenido**: Caja $513,1M al 30-09-2026, sin deuda financiera relevante; inversiones LP cero.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: CashAndCashEquivalents 513,137 (thousands) — XBRL companyfacts del 10-Q 30-09-2026
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 513137000.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: FY2025: revenue $452,7M (+26,1% vs $359,1M), resultado operativo $81,8M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/751978/000119312526059563/d240534dex991.htm
  - **cited_text**: Vicor Corporation Reports Results for the Fourth Quarter and Year Ended December 31, 2025
  - **source_date**: 2026-02-19
  - **known_at**: 2026-03-02
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 452701000.0
  - **escala**: 
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: En Q2-2025 Vicor cobró un acuerdo de litigio de patentes por $45M (ingreso no recurrente que infla la base 2025).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526322462/vicr-20260630.htm
  - **cited_text**: During the second quarter of 2025, the Company received a patent litigation settlement payment of $45,000,000
  - **source_date**: 2026-07-2x
  - **known_at**: 2026-07-30
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 45000000.0
  - **escala**: 
  - **periodo**: Q
- [8]:
  - **claim_id**: C9
  - **contenido**: Royalty Q3-2026 $66,6M (+119% secuencial); la empresa guía un mínimo de $43M de royalty en Q4 sin nuevas licencias.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/10/20/vicor-vicr-q3-2026-earnings-call-transcript/
  - **cited_text**: Fourth Quarter Royalty Guidance -- Minimum of $43 million, assuming no additional licensing agreements are closed during the period.
  - **source_date**: 2026-10-20
  - **known_at**: 2026-10-20
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 43000000.0
  - **escala**: 
  - **periodo**: Q
- [9]:
  - **claim_id**: C10
  - **contenido**: Backlog a un año ~$406M (+7% QoQ), luego 'más cerca de $400M'; book-to-bill Q3 >1.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.benzinga.com/news/26/10/62466314/vicor-q3-2026-earnings-call-transcript
  - **cited_text**: 7% increase in backlog to $406 million by the end of Q3
  - **source_date**: 2026-10-20
  - **known_at**: 2026-10-20
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 406000000.0
  - **escala**: 
  - **periodo**: instant
- [10]:
  - **claim_id**: C11
  - **contenido**: ~$100M de bookings en las primeras dos semanas de Q4, impulsados por módulos VPD de 2ª generación.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/10/20/vicor-vicr-q3-2026-earnings-call-transcript/
  - **cited_text**: $100 million recorded in the first two weeks of the fourth quarter, driven by second-generation VPD module orders.
  - **source_date**: 2026-10-20
  - **known_at**: 2026-10-20
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 100000000.0
  - **escala**: 
  - **periodo**: Q
- [11]:
  - **claim_id**: C12
  - **contenido**: SG&A Q3-2026 $38,6M, +69,5% interanual (costos crecientes, parte legal/licencias).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: Selling, general and administrative expenses were $38,563,000 for the third quarter of 2026, an increase of $15,816,000, or 69.5%
  - **source_date**: 2026-10-26
  - **known_at**: 2026-10-26
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 38563000.0
  - **escala**: 
  - **periodo**: Q
- [12]:
  - **claim_id**: C13
  - **contenido**: La empresa no dio guía de revenue Q4 por incertidumbre en el timing de licencias; el royalty seguirá siendo irregular.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.gurufocus.com/news/9133120/vicor-corp-vicr-q3-2026-earnings-call-highlights-record-revenue-683-gross-margin-and-a-406-million-backlog-fuel-aidriven-growth
  - **cited_text**: The company did not provide specific Q4 revenue guidance due to uncertainty around the timing of new licensing deals
  - **source_date**: 2026-10-21
  - **known_at**: 2026-10-21
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: Run-rate normalizado inferido: ~$130M/trim producto + ~$43M/trim royalty ≈ $690M anual; EV $6,66B ≈ 9,6x ese run-rate y ~30x EBIT normalizado estimado (~$220M).
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
  - **cited_text**: Advanced Products including Royalty Revenue | $138,861
  - **source_date**: 2026-10-26
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C3
- C5
- C6

### bull
- **tesis**: Vicor se convierte en la plataforma de referencia de entrega de potencia vertical para aceleradores IA de >2kW: VPD gen-2 llena la Fab 1 (y justifica Fab 2) y la cartera de patentes se transforma en una anualidad de royalties de alto margen pagada incluso por quienes usan arquitecturas competidoras. Producto + royalty llevan revenue a ~$1,8B en 2030 con margen EBITDA ~40%.
- **supuestos**:
  - Revenue 2030 ~$1,8B (~30% CAGR desde ~$625M 2026E)
  - Royalty recurrente ≥$200M/año con 2-3 licenciatarios adicionales
  - Margen EBITDA 40% (royalty ~100% margen)
  - Múltiplo salida 22x EBITDA
  - FCF acumulado 2027-30 ~$1,2B sin emisión
- **contraste_con_calculadoras**: EV terminal ~$15,8B + caja ~$1,7B ≈ $17,5B / ~47M acciones ≈ 2,4x el precio en 4 años. Exige ~30% CAGR 4-5 años: tasa base gr_sales_30_5y ~6%; P(bull)=0,12 (2x la tasa base, justificado por la palanca de royalty de margen ~100% y backlog/bookings visibles).
- **evidencia**: []

### bear
- **tesis**: El Q3-2026 fue un pico: el royalty incluyó catch-up de una licencia nueva y los ingresos por licencias son litigio monetizado, no anualidad; los hyperscalers/diseñadores de GPU siguen con VRM multifase lateral de MPWR/Infineon (que ya desplazaron a Vicor en 2023-24), VPD queda nicho y la Fab sigue subutilizada. Vicor vuelve a ser un fabricante cíclico de módulos de ~$500M con margen operativo de ~15-20%, que no justifica 30x EBIT.
- **supuestos**:
  - Revenue 2030 ~$500M (royalty cae a ~$20-30M/año al vencer patentes/acuerdos)
  - Margen EBITDA ~18% → EBITDA ~$90M
  - Múltiplo 14x EBITDA (fabricante de componentes de potencia cíclico)
  - FCF acumulado ~$150M; sin dilución ni deuda (balance sólido)
- **contraste_con_calculadoras**: EV ~$1,26B + caja ~$0,66B ≈ $1,9B / ~47M ≈ $40/acción (≈ -74%). No hay riesgo de quiebra: el piso es el negocio de bricks + caja, pero la pérdida es por compresión de múltiplo, permanente si la captura no se materializa.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4-2026/FY2026: royalty Q4 vs piso guiado de $43M y revenue de producto con VPD gen-2
  - **fecha_esperada**: 2027-02 (fines)
  - **tipo**: earnings
- [1]:
  - **descripcion**: Nuevos acuerdos de licencia de PI (stage 2/3) anunciados por la empresa
  - **fecha_esperada**: 2027-H1
  - **tipo**: contrato
- [2]:
  - **descripcion**: Q1-2027: conversión de bookings de octubre (~$100M) a revenue y utilización de Fab 1
  - **fecha_esperada**: 2027-04
  - **tipo**: earnings
- [3]:
  - **descripcion**: Decisión sobre expansión de capacidad (Fab 2) y capex asociado
  - **fecha_esperada**: 2027
  - **tipo**: capacidad

### red_flags
- [0]:
  - **tipo**: calidad_de_ingresos
  - **severidad**: alta
  - **cita**:
    - **claim**: El salto de Q3-2026 se debe principalmente a royalty de una licencia nueva firmada en el trimestre (posible catch-up); la empresa sólo garantiza ≥$43M en Q4 vs $66,6M en Q3.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526431231/vicr-20260930.htm
    - **source_date**: 2026-10-26
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar con fuente la trayectoria de precio de 6 meses (límite de búsquedas); el movimiento probable >30% se atribuye por inferencia al Q2/Q3-2026 (revenue +78,5% YoY, nueva licencia) sin confirmación de prensa.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526425697/d153882dex991.htm
    - **source_date**: 2026-10-20
    - **verification**: hypothesis
- [2]:
  - **tipo**: concentracion_competitiva
  - **severidad**: media
  - **cita**:
    - **claim**: Historial de pérdida de sockets de IA frente a VRM multifase de competidores (MPWR) en 2023-24; recuperación depende de VPD gen-2.
    - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/10/20/vicor-vicr-q3-2026-earnings-call-transcript/
    - **source_date**: 2026-10-20
    - **verification**: analyst_prior
- [3]:
  - **tipo**: guia_ausente
  - **severidad**: media
  - **cita**:
    - **claim**: Sin guía de revenue Q4 por incertidumbre en el timing de licencias.
    - **source_url**: https://www.gurufocus.com/news/9133120/vicor-corp-vicr-q3-2026-earnings-call-highlights-record-revenue-683-gross-margin-and-a-406-million-backlog-fuel-aidriven-growth
    - **source_date**: 2026-10-21
    - **verification**: media_report
- [4]:
  - **tipo**: datos_inconsistentes
  - **severidad**: baja
  - **cita**:
    - **claim**: El pack marca flag_market_cap_no_reconcilia: Yahoo reporta 34,4M acciones pero el market cap implica ~46M (estructura Common + Class B). Uso ~46-47M acciones totales.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526322462/vicr-20260630.htm
    - **source_date**: 2026-07-30
    - **verification**: analyst_prior
- [5]:
  - **tipo**: gobierno_dual_class
  - **severidad**: baja
  - **cita**:
    - **claim**: Estructura de doble clase (Class B) con control del fundador/CEO; management con historial de narrativa promocional sobre adopción de VPD.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000751978/000119312526322462/vicr-20260630.htm
    - **source_date**: 2026-07-30
    - **verification**: analyst_prior

### falsador
- **afirmacion**: Si el revenue FY2027 reportado en el 10-K es menor a $650M (≈ run-rate de Q3-2026 anualizado menos el catch-up), la tesis de que la nueva base de royalty+VPD es recurrente cae.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Royalty trimestral volviendo debajo de ~$35M y producto sin crecer: Q3-2026 habría sido un pico de catch-up y el múltiplo de compounder no se sostiene.
- **id**: F-VICR-REV-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Royalty revenue trimestral reportado (MD&A 10-Q/8-K)
  - **umbral**: < $35M en cualquier trimestre de 2027
  - **comparador**: Piso de $43M/trim guiado por la propia empresa para Q4-2026 y crecimiento del segmento data center de MPWR (mejor comparable) en el mismo período
  - **fuente_medicion**: 10-Q/10-K de Vicor en sec.gov (línea de royalty en Advanced Products) y 10-Q de MPWR
  - **accion_si_dispara**: Despertar al PM; recorte 50% y revisión del arquetipo a cíclica
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 650000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Royalty recurrente ≥$43M/trim sostenido en Q4-2026 y Q1-2027 + conversión de los bookings VPD gen-2 en revenue de producto (Q1-2027 ≥ ~$140M producto).
- **months_to_inflection**: 5
- **fundamental_impact_if_successful**: Base anual de ~$690M+ con ~$170M de royalty de margen ~100% → EBIT normalizado >$220M y validación del modelo IP+producto.
- **independent_evidence**: Nueva licencia firmada en Q3-2026 confirmada en el 10-Q (contraparte no revelada); acuerdo de litigio de $45M cobrado en 2025; demanda de capex IA. No hay confirmación de terceros (cliente) sobre adopción VPD gen-2.
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Total: $513M de caja, sin deuda, flujo operativo positivo; el hito no requiere financiamiento.
- **stress_funding_gap**: Ninguno: aun con revenue de $450M el negocio es rentable y la caja cubre capex de Fab 2.
- **subsequent_capital_need**: Capex de capacidad (Fab 2) financiable con caja propia; no se espera emisión.
- **dilution_exposure**: Baja: sólo SBC/opciones de empleados (~1%/año); sin convertibles ni warrants.
- **price_implied_requirements**: ~15% CAGR de owner-earnings ~8-10 años, o revenue ~$1,1B en 2030 con 35% EBITDA para apenas ~5%/año; tasa base de sostener ≥20% CAGR 5 años ~12%.
- **dependencia_politica_publica**: Baja; indirecta por aranceles/controles de exportación (36% de ventas export en Q3-26).
- **critical_unverified_assumption**: Que los ingresos de licencias sean una anualidad recurrente y creciente, no pagos únicos de litigio/catch-up.
- **test_de_atraso**: Si todo sale bien pero dos años tarde, el negocio sigue rentable y con caja (sin dilución), pero al múltiplo actual el retorno a 4 años cae a ~0-3%/año: se pierde costo de oportunidad, no capital, salvo compresión de múltiplo.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 720000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 22.0
  - **margen_terminal_pct**: 40.0
  - **anios**: 4
  - **prob**: 0.12
  - **ancla_tasa_base**: gr_sales_30_5y
  - **fcf_cumulative**: 1200000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.04
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 385000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 20.0
  - **margen_terminal_pct**: 35.0
  - **anios**: 4
  - **prob**: 0.58
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 90000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: 18.0
  - **anios**: 4
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 150000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.02

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: cadena_semis
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: g_sostenible_owner_earnings (CAGR revenue/owner-FCF 5 años)
- **metrica_obligatoria_bajo**: 0.08
- **metrica_obligatoria_alto**: 0.2
- **banda_inputs**:
  - **g_exigido**: 0.15
  - **g_sost_bajo**: 0.08
  - **g_sost_alto**: 0.2
- **precio_referencia**: 155.54
- **financing_gap**: 0.0
- **permanent_loss_mechanism**: Que el royalty resulte un catch-up no recurrente y VPD pierda los sockets de IA ante VRM multifase de competidores, comprimiendo el múltiplo de ~30x EBIT a uno de fabricante cíclico (~14x EBITDA) sobre una base de ~$500M.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.971e+08 ≈ 1.971e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.347e+08 ≈ 1.347e+08)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.215e+07 ≈ 7.215e+07)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.131e+08 ≈ 5.131e+08)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.527e+08 ≈ 4.527e+08)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_30_5y' no verificada contra la fuente — informa, no gatea