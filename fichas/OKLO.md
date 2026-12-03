# OKLO — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** especulativa · **Cuello:** SMRs y reactores avanzados · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-06 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Oklo desarrolla el reactor rápido Aurora (sodio, ~75 MWe) y quiere ser su dueño y operador: vende electricidad y calor por PPA, no reactores, y suma servicios de combustible/reciclaje e isótopos. Está en el cuello de SMR/reactores avanzados, que sigue en estado de promesa, frente a NuScale, NNE, Rolls-Royce SMR, GE-Hitachi BWRX-300 y privadas como TerraPower, Kairos y X-energy. Captura de valor: si el modelo dueño-operador funciona, Oklo se queda con el margen de generación. Hay tres amenazas a esa captura: (1) los hyperscalers tienen poder de negociación y alternativas más rápidas (uprates de

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.38
- **deuda_neta**: -3130085000.0
- **acciones**: 195289593.0
- **caja**: 3130785000.0
- **bajo_caja**: True
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 44.9579, 'base': 13.8228, 'bear': 5.8939}, 'e_v': 12.5754, 'precio': 23.08, 'retorno_esperado': -0.0963, 'perdida_bear': -0.7446, 'horizonte': 6, 'exige_el_precio': 'rendir 20% a 6a pide ≤ $4.21; hoy $23.08 (retorno esperado -10%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 600000000.0
  - **multiplo_salida**: 16.0
  - **anios**: 6
  - **prob**: 0.1
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 50000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 120000000.0
  - **multiplo_salida**: 15.0
  - **anios**: 6
  - **prob**: 0.35
  - **fcf_cumulative**: -2200000000.0
  - **new_equity_proceeds**: 600000000.0
  - **new_equity_shares**: 30000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 30000000.0
  - **multiplo_salida**: 3.0
  - **anios**: 6
  - **prob**: 0.55
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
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
  - **id**: Al 2028-06-30 la liquidez de Oklo (caja 
  - **afirmacion**: Al 2028-06-30 la liquidez de Oklo (caja + inversiones) está por debajo de $1,8B sin que Aurora-INL haya alcanzado criticidad confirmada por DOE/NRC ni exista un PPA vinculante con depósito de una contraparte IG.
  - **metrica**: liquidez
  - **operador**: <
  - **umbral**: 1800000000.0
  - **fecha_limite**: 2028-06-30
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 4.2115
- **recorte**: 7.9246
- **salida**: 28.3311

### Factores de carga
- **demanda_nuclear**: 1.0
- **ai_datacenter_capex**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
Oklo desarrolla el reactor rápido Aurora (sodio, ~75 MWe) y quiere ser su dueño y operador: vende electricidad y calor por PPA, no reactores, y suma servicios de combustible/reciclaje e isótopos. Está en el cuello de SMR/reactores avanzados, que sigue en estado de promesa, frente a NuScale, NNE, Rolls-Royce SMR, GE-Hitachi BWRX-300 y privadas como TerraPower, Kairos y X-energy. Captura de valor: si el modelo dueño-operador funciona, Oklo se queda con el margen de generación. Hay tres amenazas a esa captura: (1) los hyperscalers tienen poder de negociación y alternativas más rápidas (uprates de nuclear existente, gas, SMR de agua liviana); (2) el HALEU es un cuello aguas arriba que capturan otros (DOE, Centrus); (3) como dueño-operador, Oklo carga con el capex y el sobrecosto FOAK. La demanda eléctrica de la IA es crecimiento del sector, no algo capturado por Oklo. DELTA (10-Q del 3T26, 2026-11-06, leído en sec.gov): (a) el revenue de $1,86M viene de las adquisiciones de ARMEC y CEI de junio 2026 (ingeniería, consultoría y fabricación), no de generación, así que no valida la tesis; (b) la pérdida operativa del trimestre se duplicó interanual a -$71,0M, con suba de R&D y G&A por ~240 personas más de headcount y por SBC; la pérdida neta fue de -$41,7M gracias a ~$29M de ingresos financieros sobre la caja; (c) la liquidez es de $3,13B más $81,9M restringidos, financiada con venta de acciones (195,3M acciones, +25% en 12 meses); (d) antes del reporte la acción tuvo una caída fuerte durante un mes (~$19,2 el 6-nov) por riesgos de licenciamiento y de suministro de combustible, y hoy está en $22,68. Market cap $4,43B, EV ≈$1,30B (antes $1,64B). No pude verificar el estado regulatorio de Aurora-INL (DOE/NRC) ni nuevos PPAs: la búsqueda quedó limitada.


### Valuacion que exige el precio
El market cap es de $4,43B y la liquidez de $3,13B, así que el EV es ≈$1,30B (-20% frente al dossier previo, coherente con la caída por riesgos de licenciamiento y combustible). La caja no es un piso. La pérdida operativa corre a ~$285M/año y crece (el 3T26 duplicó al 3T25), y el capex de plantas propias se acelera. Hasta 2032 estimo ~$2,2B de quema acumulada y otra ronda de equity, lo que deja una dilución total ~35-40%. Justificar el precio exige un valor terminal de ≈$7-8B: unos $450-600M de EBITDA a ~15x, es decir varias Aurora operando con PPAs. El revenue tendría que pasar de ~$7M/año (servicios adquiridos) a >$1B en 6 años, un CAGR >100%; la tasa base de ≥50% CAGR por 5 años es ~2%. Además requiere FOAK nuclear sin atraso mayor (tasa base ~5%). Con mis probabilidades el valor esperado sin descontar es ≈$3B, por debajo del market cap. El precio implica una P(bull) de ~25-35% contra el 10% que asigno.


### Conviccion: 0.22


### Caja neta terminal: 1100000000.0 · Dilucion esperada %: 0.38


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue del 3T26 de $1,861M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: Revenue during the three months ended September 30, 2026 primarily resulted from the June 2026 acquisitions of ARMEC and CEI
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1.861
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: El revenue proviene de las adquisiciones de ARMEC y CEI (servicios de ingeniería y fabricación), no de venta de energía: no valida la tesis de generación
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: primarily resulted from the June 2026 acquisitions of ARMEC and CEI
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: c3
  - **contenido**: Pérdida operativa del 3T26 de -$71,0M (vs -$36,3M en 3T25)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: R&D expenses increased by $26.7 million from 2025 to 2026
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -71.017
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: c4
  - **contenido**: Caja y equivalentes de $1.550M al 30-sep-2026; liquidez total con inversiones ≈$3.131M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: Cash, cash equivalents, and marketable debt securities totaled $3,130.8 million at quarter end
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 1550.061
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: c5
  - **contenido**: Acciones en circulación: 195,3M (vs 156,2M un año antes, +25%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: shares outstanding 195,289,593
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 195.289593
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: c6
  - **contenido**: Pasivo contractual (depósitos de clientes) de solo $2 mil: no hay backlog pago de PPAs
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: contract liability 2
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 2000.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: c7
  - **contenido**: El aumento de R&D se explica por ~155 personas más de headcount promedio y $4,1M más de SBC; G&A creció $20,2M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: increase in average headcount of approximately 155 employees compared with the prior year period
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: c8
  - **contenido**: Pérdida neta del 3T26 de $41,7M (amortiguada por ingresos financieros sobre la caja)
  - **tipo**: hecho
  - **source_url**: https://www.securities.io/oklo-q3-loss-widens-to-41-7-million-as-development-costs-rise/
  - **cited_text**: net loss of $41.7 million for the three months ended September 30, 2026
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: -41.7
  - **escala**: M
  - **periodo**: Q
- [8]:
  - **claim_id**: c9
  - **contenido**: Antes del reporte, la acción tuvo una caída de un mes (~$19,2) asociada a riesgos de licenciamiento y suministro de combustible
  - **tipo**: hecho
  - **source_url**: https://www.chartmill.com/news/OKLO/Chartmill-58222-Oklo-NYSEOKLO-Revenue-Beat-and-Wider-Loss-Fuel-Relief-Rally-After-Steep-Selloff
  - **cited_text**: shares rise premarket after steep selloff amid licensing and fuel-supply risks
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: c10
  - **contenido**: La emisión de acciones amplió la liquidez mientras se aceleraba el gasto de construcción
  - **tipo**: hecho
  - **source_url**: https://www.securities.io/oklo-q3-loss-widens-to-41-7-million-as-development-costs-rise/
  - **cited_text**: equity issuance expanded liquidity as construction spending accelerated
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: c11
  - **contenido**: EV ≈ $1,30B = market cap de $4,43B menos liquidez de $3,13B: el mercado paga ~$1,3B por la opción Aurora
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
  - **cited_text**: Cash, cash equivalents, and marketable debt securities totaled $3,130.8 million
  - **source_date**: 2026-11-06
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- c1
- c2
- c3
- c4
- c5
- c6

### bull
- **tesis**: Oklo es el desarrollador de reactores avanzados cotizado mejor financiado: tiene $3,13B de liquidez, no tiene deuda y los ingresos financieros cubren ~40% de la pérdida operativa. Con esa caja financia el Aurora-INL hasta la criticidad por la vía DOE sin depender de un mercado de capitales abierto. Las adquisiciones de ARMEC y CEI le dan capacidad propia de ingeniería y fabricación, lo que reduce la dependencia de proveedores en el FOAK. Si Aurora opera hacia 2028, el pipeline de hyperscalers se convierte en PPAs de 20+ años y Oklo captura el margen de generación como dueño, no una venta única de equipos. El reciclaje de combustible mitiga el cuello del HALEU. La caída de octubre-noviembre bajó el EV a ~$1,3B, el más bajo en relación con la caja desde el dossier inicial.
- **supuestos**:
  - Aurora-INL llega a criticidad/operación en 2027-28 por la vía DOE, sin rediseño mayor
  - Al menos 2-3 PPAs vinculantes con hyperscalers/utilities IG antes de 2029
  - HALEU disponible (DOE + reciclaje) para las primeras unidades
  - LCOE competitivo (<$100/MWh) en las unidades de serie
  - Dilución adicional ≤35% hasta 2032
- **contraste_con_calculadoras**: El bull ($600M de EBITDA × 16x ≈ $9,6B de EV terminal más caja neta) apenas da ~2x sobre $4,43B de market cap después de dilución. Exige un CAGR de revenue >100% por 6 años (la tasa base de ≥50% por 5 años es ~2%) y un FOAK sin atraso (~5%). El precio implica una P(bull) cercana al 30%, el triple de la que asigno.
- **evidencia**: []

### bear
- **tesis**: El reactor rápido de sodio con modelo dueño-operador es la variante más intensiva en capital y en riesgo del cuello SMR, y el 3T26 lo confirma. El costo crece (la pérdida operativa se duplicó a -$71M/trimestre, con +240 personas de headcount) y no hay revenue de la tesis: los $1,86M son servicios de empresas adquiridas. Tampoco hay depósitos de clientes (pasivo contractual de $2 mil). La caja se financia con dilución: +25% de acciones en 12 meses. El mercado ya castigó en octubre los riesgos de licenciamiento y de combustible HALEU. Los hyperscalers consiguen energía firme antes y más barata con uprates, gas o BWRX-300 de contraparte IG. Si el FOAK se atrasa o el LCOE supera $120/MWh, la liquidez se va en headcount y capex, y el residual vale la caja que quede menos la dilución.
- **supuestos**:
  - El FOAK se atrasa ≥2 años o requiere un rediseño regulatorio
  - No hay PPAs vinculantes con depósitos antes de 2029
  - La quema operativa más el capex consume ≥$2B hasta 2032
  - El HALEU sigue escaso y lo capturan otros (DOE/Centrus)
- **contraste_con_calculadoras**: El bear (servicios de ~$30M × 3x, más la caja neta remanente de ~$1B después de la quema) vale ~$1,1B contra $4,43B de market cap: -75%. El runway de 325 meses del pack es engañoso porque mide la quema operativa actual, no el capex de plantas propias ni el crecimiento de headcount.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Criticidad/operación de Aurora-INL en el programa piloto de reactores del DOE, o un hito de autorización de la NRC
  - **fecha_esperada**: 2027-2028
  - **tipo**: regulatorio
- [1]:
  - **descripcion**: Conversión de LOIs/pipeline de data centers en PPA vinculante con depósito
  - **fecha_esperada**: 2027
  - **tipo**: contrato
- [2]:
  - **descripcion**: Resultados del 4T26/10-K FY26: capex guidance y quema
  - **fecha_esperada**: 2027-03
  - **tipo**: earnings
- [3]:
  - **descripcion**: Asignación de HALEU del DOE o acuerdo de suministro de combustible
  - **fecha_esperada**: 2027
  - **tipo**: capacidad
- [4]:
  - **descripcion**: Nuevas emisiones de equity/ATM
  - **fecha_esperada**: 2027
  - **tipo**: financiamiento

### red_flags
- [0]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: Acciones +25% en 12 meses (156,2M → 195,3M); la liquidez se financia con emisión de equity
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
    - **source_date**: 2026-11-06
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: costos_crecientes
  - **severidad**: media
  - **cita**:
    - **claim**: Pérdida operativa del 3T26 de -$71,0M vs -$36,3M en 3T25; headcount de R&D +155 y de G&A +85
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
    - **source_date**: 2026-11-06
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Hubo una caída de un mes antes del 6-nov por riesgos de licenciamiento y combustible. No pude verificar el estado regulatorio de Aurora-INL ni nuevos PPAs (búsqueda limitada), y el pack marca flag_balance_revisar=1
    - **source_url**: https://www.chartmill.com/news/OKLO/Chartmill-58222-Oklo-NYSEOKLO-Revenue-Beat-and-Wider-Loss-Fuel-Relief-Rally-After-Steep-Selloff
    - **source_date**: 2026-11-06
    - **verification**: media_report
- [3]:
  - **tipo**: revenue_no_tesis
  - **severidad**: baja
  - **cita**:
    - **claim**: El revenue viene de servicios adquiridos (ARMEC/CEI), no de generación; el beat de consenso no valida la tesis
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm
    - **source_date**: 2026-11-06
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Al 2028-06-30 la liquidez de Oklo (caja + inversiones) está por debajo de $1,8B sin que Aurora-INL haya alcanzado criticidad confirmada por DOE/NRC ni exista un PPA vinculante con depósito de una contraparte IG.
- **fecha_limite**: 2028-06-30
- **que_lo_mataria**: Quemar >$1,3B de la caja actual sin el hito físico ni el contrato: la opción pierde su financiamiento y obliga a una dilución masiva a precios deprimidos.
- **id**: F-OKLO-LIQ-2028
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: Criticidad de Aurora-INL anunciada por DOE/NRC o PPA vinculante con hyperscaler/utility IG con depósito
  - **umbral**: Al menos un hito antes de 2028-06-30
  - **comparador**: Hitos de competidores (TVA/OPG BWRX-300, Kairos Hermes, X-energy/Dow) en el mismo plazo
  - **fuente_medicion**: Comunicados de DOE/NRC y 8-K/10-Q de Oklo (pasivo contractual / RPO)
  - **accion_si_dispara**: Despertar al PM; propuesta de SALIDA
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: liquidez
- **operador**: <
- **umbral**: 1800000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Criticidad/operación de Aurora-INL bajo el programa piloto del DOE, o un PPA vinculante con depósito
- **months_to_inflection**: 20
- **fundamental_impact_if_successful**: Saca del medio el riesgo tecnológico/regulatorio del FOAK y habilita convertir el pipeline en PPAs; reprecia la opción de ~$1,3B de EV a varios miles de millones
- **independent_evidence**: Débil: no hay depósitos de clientes ($2 mil de pasivo contractual). El mercado castigó en octubre-noviembre los riesgos de licenciamiento y combustible. No pude verificar en esta actualización ningún hito regulatorio de un tercero
- **traccion_0_4**: 1
- **milestone_funding_coverage**: Cubierto: $3,13B de liquidez comprometida (sin ATM) alcanzan para el hito INL al ritmo de quema actual (~$300M/año operativo más capex)
- **stress_funding_gap**: Bajo estrés (2 años de atraso, opex creciente y capex de plantas comerciales) la quema acumulada a 2030 se acerca a $2B; queda caja, pero no para construir una flota
- **subsequent_capital_need**: Construir varias Aurora como dueño-operador requiere varios $B más (equity, deuda de proyecto o préstamos DOE) después del FOAK
- **dilution_exposure**: Alta: +25% en 12 meses, estimo 35-40% acumulado al 2032
- **price_implied_requirements**: EV de $1,3B y market cap de $4,43B: exige ~$450-600M de EBITDA al 2032 (CAGR de revenue >100%; tasa base de ≥50% por 5 años ~2%) y FOAK sin atraso mayor (tasa base de ~5%)
- **dependencia_politica_publica**: Alta: depende de la vía de autorización DOE/NRC, de la asignación de HALEU del DOE y del apoyo federal pro-nuclear (órdenes ejecutivas, no ley obligatoria); un cambio de administración puede revertirlo
- **critical_unverified_assumption**: Que Aurora (reactor rápido de sodio) se autorice y opere con un LCOE competitivo frente a uprates, gas y SMR de agua liviana, y que los hyperscalers firmen PPAs vinculantes con Oklo como dueño
- **test_de_atraso**: Con dos años más de atraso (FOAK en 2030), la quema al ritmo actual consume ~$1,5-2B. Llega con la caja reducida a la mitad y necesita otra ronda grande, así que el retorno por acción cae ~40-50% aunque el resultado final sea un éxito; el valor depende del costo de capital y de que los competidores no se hayan quedado con los PPAs
- **analyst_classification**: especulativa

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 600000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: None
  - **anios**: 6
  - **prob**: 0.1
  - **ancla_tasa_base**: mega_nuclear
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 50000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 120000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 15.0
  - **margen_terminal_pct**: None
  - **anios**: 6
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -2200000000.0
  - **new_equity_proceeds**: 600000000.0
  - **new_equity_shares**: 30000000.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 30000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 3.0
  - **margen_terminal_pct**: 5.0
  - **anios**: 6
  - **prob**: 0.55
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -2000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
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
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: pre_revenue
- **arquetipo_confirmado**: pre_revenue
- **override_razon**: None
- **metrica_obligatoria_nombre**: p_exito_aurora_comercial (FOAK operando + PPAs vinculantes al 2032)
- **metrica_obligatoria_bajo**: 0.06
- **metrica_obligatoria_alto**: 0.12
- **banda_inputs**:
  - **p_implicita_alto**: 0.32
  - **p_razonada_bajo**: 0.06
- **precio_referencia**: 22.68
- **financing_gap**: 1200000000.0
- **permanent_loss_mechanism**: El FOAK se atrasa o encarece y la caja se consume en headcount y capex antes de generar ingresos por PPA, lo que fuerza emisiones a precios deprimidos que diluyen de forma permanente.
- **status**: COMPLETE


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
  - **motivo**: XBRL: coincide (1.861e+06 ≈ 1.861e+06)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-7.102e+07 ≈ -7.102e+07)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.55e+09 ≈ 1.55e+09)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.953e+08 ≈ 1.953e+08)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [6]:
  - **claim_id**: c7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'mega_nuclear' no verificada contra la fuente — informa, no gatea