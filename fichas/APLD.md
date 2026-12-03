# APLD — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-10-07 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Applied Digital (APLD) desarrolla, es dueña y opera campus de data centers para HPC/IA en North Dakota (Polaris Forge: Ellendale, Harwood), con terreno + potencia + edificio entregados llave en mano y arrendados a 15-18 años (CoreWeave como ancla, más un hyperscaler IG por 150 MW firmado el 23-nov-2026). Dice tener más de $41B de revenue base contratado. Captura de valor: el cuello (MW energizados en una fecha cierta) le da poder de negociación solo HASTA que firma. Después es un arrendador apalancado con renta fija a 15-18 años. El upside de la IA lo captura el inquilino (CoreWeave / hypersca

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.25
- **deuda_neta**: -499909000.0
- **acciones**: 302387140.0
- **caja**: 2949909000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: None

### Escenarios (ficha)


### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue del FY2027 (cierre al 31-m
  - **afirmacion**: Si el revenue del FY2027 (cierre al 31-may-2027, reportado en el 10-K) es menor a $1.000M, la rampa contratada no se está materializando al ritmo que exige la estructura de deuda.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1000000000.0
  - **fecha_limite**: 2027-08-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
None

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
Applied Digital (APLD) desarrolla, es dueña y opera campus de data centers para HPC/IA en North Dakota (Polaris Forge: Ellendale, Harwood), con terreno + potencia + edificio entregados llave en mano y arrendados a 15-18 años (CoreWeave como ancla, más un hyperscaler IG por 150 MW firmado el 23-nov-2026). Dice tener más de $41B de revenue base contratado. Captura de valor: el cuello (MW energizados en una fecha cierta) le da poder de negociación solo HASTA que firma. Después es un arrendador apalancado con renta fija a 15-18 años. El upside de la IA lo captura el inquilino (CoreWeave / hyperscaler) y el spread lo comparten los tenedores de notas senior al 6,75-7% a nivel de cada proyecto y los socios preferidos del proyecto. Al common le queda un residual muy apalancado. No veo moat de tecnología. Lo diferencial es la velocidad de energización en ND (clima frío, potencia barata). El cuello se libera a medida que IREN, CIFR, WULF, HUT, CORZ y GLXY convierten sus sitios mineros, y eso comprime el pricing de los próximos leases. Estado: dejó de ser promesa y pasó a ejecución (Harwood 25 MW ready for service el 24-nov-2026), pero con el balance todavía en fase de construcción.


### Valuacion que exige el precio
Market cap: $4,8B. El EV del pack ($1,87B, 3,1x revenue) está MAL porque usa deuda XBRL de 2022 ($7M). Solo las notas ComputeCo 2 suman $2,15B, a lo que se agregan ComputeCo 3 (7%), ComputeCo 1 (dato previo, no verificado aquí), las convertibles 2030, el bridge de $300M y el preferido a nivel de proyecto. Estimo un EV real de $8-10B. La renta base de hoy anualiza unos $263M (4×$65,8M). Contra eso, el EV equivale a unas 30-35x la renta anual. A plena carga, $41B en ~15-18 años son ~$2,3-2,7B/año de renta. El precio exige: (a) construir ~1 GW adicional en tiempo y costo (más de $10B de capex incremental, financiado sobre todo con deuda de proyecto al ~7%); (b) que CoreWeave (no IG) pague 15 años; (c) que el NOI residual al común sobreviva al servicio de deuda y al preferido. Tasa base aplicable: megaproyecto on-time y on-budget ~8% (Flyvbjerg). Con el precio 68% abajo del máximo, el mercado ya descuenta una probabilidad baja de que el residual del común valga mucho. No puedo cuantificar el gap con precisión porque no verifiqué la deuda total.


### Conviccion: 0.3


### Caja neta terminal: None · Dilucion esperada %: 0.25


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue del 1T FY2027 (trimestre al 31-ago-2026): $341,9M, +322% interanual. Pérdida neta atribuible al común: $221,0M ($0,76/acción).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000114487926000057/apldq127earningsrelease.htm
  - **cited_text**: Revenues: $341.9 million, up 322% from the prior year comparable period ... Net loss attributable to common stockholders: $221.0 million
  - **source_date**: 2026-10-07
  - **known_at**: 2026-10-07
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 341.9
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Del revenue de HPC Hosting ($262,6M), solo $65,8M es renta base. $183,5M es fit-out del inquilino (no recurrente) y $13,3M son recuperos. El revenue recurrente real es una fracción del total reportado.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000114487926000057/apldq127earningsrelease.htm
  - **cited_text**: Revenue from our HPC Hosting business totaled $262.6 million for the quarter, including $65.8 million related to base rent, $183.5 million related to tenant fit-out services, and $13.3 million related to tenant recoveries.
  - **source_date**: 2026-10-07
  - **known_at**: 2026-10-07
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 65.8
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Nuevo lease de 150 MW a 18 años con un hyperscaler tier-one investment grade. Según la empresa, el revenue contratado de base-term supera los $41B (cerca de $100B con todas las renovaciones).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1144879/000149315226054002/ex99-1.htm
  - **cited_text**: Applied Digital Secures New 150 MW, 18-Year Lease with Tier-One Investment-Grade Hyperscaler, Bringing Contracted Base-Term Revenue Above $41 Billion
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 41.0
  - **escala**: B
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: En marzo de 2026, APLD ComputeCo 2 LLC colocó $2,15B de Senior Secured Notes al 6,750% con vencimiento 2031 (deuda a nivel de proyecto).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1144879/000149315226008772/form8-k.htm
  - **cited_text**: APLD ComputeCo 2 LLC, its subsidiary, priced its offering of $2.15 billion aggregate principal
  - **source_date**: 2026-03-04
  - **known_at**: 2026-03-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 2.15
  - **escala**: B
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: En junio de 2026, APLD ComputeCo 3 LLC colocó Senior Secured Notes al 7,000% con vencimiento 2031. No pude verificar el monto en esta sesión.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000149315226028899/form8-k.htm
  - **cited_text**: APLD ComputeCo 3 LLC ... completed its previously announced private offering of 7.000% Senior Secured Notes due 2031
  - **source_date**: 2026-06-16
  - **known_at**: 2026-06-16
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: El 23-nov-2026 la empresa anunció un Senior Secured Bridge Facility de $300M: sigue dependiendo de financiación incremental.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.cnn.com/markets/stocks/APLD
  - **cited_text**: Applied Digital Announces $300 Million Senior Secured Bridge Facility
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 300.0
  - **escala**: M
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: La acción cayó 70,9% entre el 21-may y el 19-nov-2026. Máximo de $49,65 el 28-may-2026 y cierre de $11,49 el 20-nov-2026 (−17,8% ese día, sin noticias de la empresa), en una venta sectorial de desarrolladores de data centers de IA.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/just-happened-applied-digital-stock-122251439.html
  - **cited_text**: The stock closed at $11.49, its lowest close in a year, against a high of $49.65 on May 28, 2026
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: Harwood ND: primeros 25 MW ready for service para el hyperscaler y comisionado del base-build de los primeros 75 MW (24-nov-2026). La acción cayó 11,6% ese día.
  - **tipo**: declaracion_empresa
  - **source_url**: https://ir.applieddigital.com/
  - **cited_text**: Applied Digital Achieves Initial 25 MW Ready for Service in Harwood, North Dakota, for Hyperscaler, Completes Base-Build Commissioning of First 75 MW
  - **source_date**: 2026-11-24
  - **known_at**: 2026-11-24
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 25.0
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Caja según XBRL: $2,95B al cierre del 1T FY27 (probablemente buena parte restringida o comprometida a construcción). Acciones: 302,4M contra 279,6M un año antes (+8,2%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000114487926000057/apldq127earningsrelease.htm
  - **cited_text**: XBRL companyfacts cash 2,949,909,000; shares 302,387,140
  - **source_date**: 2026-10-07
  - **known_at**: 2026-10-07
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 2949.909
  - **escala**: M
  - **periodo**: instant
- [9]:
  - **claim_id**: C10
  - **contenido**: Pérdida operativa del trimestre: −$62,4M. Caja usada en operaciones en el trimestre: $63,9M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000114487926000057/apldq127earningsrelease.htm
  - **cited_text**: XBRL operating_income_loss_q -62,379,000; cash_used_ops_q 63,921,000
  - **source_date**: 2026-10-07
  - **known_at**: 2026-10-07
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -62.379
  - **escala**: M
  - **periodo**: Q
- [10]:
  - **claim_id**: C11
  - **contenido**: Notas convertibles senior con vencimiento 2030 (oferta propuesta de $300M en oct-2024). No verifiqué el saldo remanente ni el precio de conversión.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1144879/000149315224043070/ex99-1.htm
  - **cited_text**: $300 million aggregate principal amount of convertible senior notes due 2030
  - **source_date**: 2024-10-30
  - **known_at**: 2024-10-30
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 300.0
  - **escala**: M
  - **periodo**: instant
- [11]:
  - **claim_id**: C12
  - **contenido**: La prensa señala la concentración en CoreWeave, los plazos de construcción y el costo de la deuda como drivers de la caída de 2026.
  - **tipo**: estimacion
  - **source_url**: https://247wallst.com/investing/2026/11/16/applied-digital-is-down-41-this-year-what-will-it-take-to-get-apld-stock-back-to-20/
  - **cited_text**: Construction deadlines, a tenant like CoreWeave, and the cost of debt will decide whether the rebound happens.
  - **source_date**: 2026-11-16
  - **known_at**: 2026-11-16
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
- C9
- C10

### bull
- **tesis**: Los contratos ya están firmados ($41B, con un IG hyperscaler sumado en nov-2026) y la fase de riesgo de construcción se está cerrando (Harwood 25 MW RFS). A medida que la renta base escala de ~$263M/año a más de $2B/año hacia FY2030, la estructura de deuda de proyecto se refinancia a spreads IG. El residual del common, comprado 68% abajo del máximo, vale varias veces el market cap. La pipeline de 1 GW en Finlandia agrega opcionalidad.
- **supuestos**:
  - CoreWeave e inquilinos IG pagan la renta completa durante 15-18 años
  - Entrega de los campus sin sobrecostos mayores al 15% ni atrasos mayores a 6 meses
  - Refinanciamiento de la deuda de proyecto a ≤7% sin emisión masiva de common
  - Margen NOI cercano al 80% sobre renta base
- **contraste_con_calculadoras**: El pack muestra un EV/revenue de 3,07x, pero está subestimado por la deuda faltante. Aun con un EV real de $8-10B, si la renta llega a $2,3B y el NOI al 80%, el EV/NOI terminal queda en ~5x, barato para infra contratada. El bull exige ejecución de megaproyecto (tasa base ~8%) y no crecimiento de demanda: la demanda ya está contratada.
- **evidencia**: []

### bear
- **tesis**: APLD es un arrendador hiperapalancado con un inquilino ancla no-IG (CoreWeave), en plena desconfianza del mercado sobre el capex de IA. El revenue titular está inflado por fit-out no recurrente (solo $65,8M de $341,9M fue renta base). La pérdida neta es de $221M en el trimestre. Cada MW nuevo se financia con notas secured al 6,75-7%, preferido de proyecto y bridges, y la acción común queda estructuralmente subordinada. Si un inquilino renegocia o cae (CoreWeave con estrés de crédito) o la construcción se atrasa, las notas de proyecto capturan los activos y el common vale cerca de cero. La oferta de powered land de los ex-mineros (IREN, CIFR, WULF, CORZ) comprime el pricing de los próximos leases.
- **supuestos**:
  - Estrés crediticio de CoreWeave o renegociación de rentas antes de 2028
  - Sobrecostos o atrasos en Polaris Forge que exijan más deuda o equity
  - Spreads de crédito de la deuda de proyecto en IA que se amplían
  - Continúa la dilución (8%/año o más) y aparecen nuevos bridges
- **contraste_con_calculadoras**: El EV del pack (1,87B) es engañoso. Con deuda de $5-7B o más, el equity es una opción sobre el residual. Una caída del 20% en el NOI terminal con deuda fija puede borrar la mayor parte del valor del common. El fcf_yield de 0,65% del pack no cubre ni el interés de la deuda nueva.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 2T FY2027 (trimestre al 30-nov-2026): rampa de renta base y saldo de deuda total en el 10-Q
  - **fecha_esperada**: 2027-01-10
  - **tipo**: earnings
- [1]:
  - **descripcion**: Rampa de Harwood de 25 a 75 MW o más para el hyperscaler IG
  - **fecha_esperada**: 2027-03-31
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Refinanciación o take-out del bridge de $300M con deuda de largo plazo
  - **fecha_esperada**: 2027-05-31
  - **tipo**: financiamiento
- [3]:
  - **descripcion**: Primer contrato para el sitio de hasta 1 GW en Finlandia
  - **fecha_esperada**: 2027-12-31
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: dato_pack_erroneo_deuda
  - **severidad**: alta
  - **cita**:
    - **claim**: El pack usa long_term_debt de 2022 ($7,19M) y saca un EV de $1,87B, pero solo ComputeCo 2 ya suma $2,15B en notas secured. El EV real es muy superior.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1144879/000149315226008772/form8-k.htm
    - **source_date**: 2026-03-04
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: calidad_revenue
  - **severidad**: media
  - **cita**:
    - **claim**: Solo $65,8M de renta base sobre $341,9M de revenue: predomina el fit-out no recurrente.
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000114487926000057/apldq127earningsrelease.htm
    - **source_date**: 2026-10-07
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: concentracion_inquilino
  - **severidad**: alta
  - **cita**:
    - **claim**: El riesgo de inquilino CoreWeave aparece señalado como driver del precio.
    - **source_url**: https://247wallst.com/investing/2026/11/16/applied-digital-is-down-41-this-year-what-will-it-take-to-get-apld-stock-back-to-20/
    - **source_date**: 2026-11-16
    - **verification**: media_report
- [3]:
  - **tipo**: movimiento_precio_>30%
  - **severidad**: media
  - **cita**:
    - **claim**: −70,9% entre mayo y noviembre de 2026. Lo explico por la venta sectorial de desarrolladores de data centers de IA (sin noticia propia de la empresa el 20-nov), más el apalancamiento. No identifiqué un evento idiosincrático.
    - **source_url**: https://www.trefis.com/stock/apld/articles/627217/applied-digital-fell-nearly-71-trim-or-add/2026-11-20
    - **source_date**: 2026-11-20
    - **verification**: media_report
- [4]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No verifiqué en esta sesión la deuda total, el saldo y el precio de conversión de las convertibles 2030, el monto de ComputeCo 3 ni los términos del preferido de proyecto (por límite de búsquedas).
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001144879/000149315226028899/form8-k.htm
    - **source_date**: 2026-06-16
    - **verification**: hypothesis
- [5]:
  - **tipo**: dependencia_financiamiento
  - **severidad**: media
  - **cita**:
    - **claim**: Bridge facility secured de $300M en nov-2026.
    - **source_url**: https://www.cnn.com/markets/stocks/APLD
    - **source_date**: 2026-11-23
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue del FY2027 (cierre al 31-may-2027, reportado en el 10-K) es menor a $1.000M, la rampa contratada no se está materializando al ritmo que exige la estructura de deuda.
- **fecha_limite**: 2027-08-15
- **que_lo_mataria**: Revenue FY2027 < $1,0B por atrasos de energización/entrega o por renegociación de rentas con CoreWeave
- **id**: F-APLD-REV-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: revenue FY (renta base + fit-out) contra el calendario de renta contratada
  - **umbral**: < $1.000M en FY2027
  - **comparador**: Calendario de renta contratada declarado (~$468M de renta debida hasta may-2027) más fit-out, contra lo cobrado. Cruce con el costo/gasto de leases que reporta CoreWeave en su 10-K.
  - **fuente_medicion**: 10-K FY2027 de APLD en sec.gov (XBRL Revenues) y 10-Q/10-K de CoreWeave
  - **accion_si_dispara**: Despertar al PM: recorte del 50% y revisión de covenants y deuda de proyecto
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Rampa de renta base trimestral por encima de $150M (Ellendale para CoreWeave + Harwood para el IG) con refinanciación del bridge sin emitir common
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: La renta base pasa de ~$263M a más de $600M anualizados, con NOI que empieza a cubrir intereses. Validaría que el residual del common existe.
- **independent_evidence**: Contrato con un hyperscaler IG (8-K del 23-nov-2026); 25 MW ready for service en Harwood; colocación de más de $2B en notas secured en marzo y junio de 2026 (el mercado de crédito financió los proyectos).
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Parcial: las notas de ComputeCo 2 y 3 y la caja de $2,95B financian la fase en curso. El bridge de $300M indica que la siguiente fase no está 100% comprometida.
- **stress_funding_gap**: Si CoreWeave se estresa o se cierran los mercados de high yield para data centers de IA, los nuevos MW (150 MW IG y Finlandia) requieren deuda o preferido nuevos a costo mayor, o equity a precios deprimidos.
- **subsequent_capital_need**: Más de $10B de capex incremental (estimación propia) para construir los ~1 GW contratados pendientes, financiado mayormente con deuda de proyecto.
- **dilution_exposure**: Acciones +8,2% en 12 meses. Hay convertibles 2030 y uso de ATM. Espero dilución continua del 5-10% anual.
- **price_implied_requirements**: EV real estimado de $8-10B (el del pack está mal). Exige ejecutar ~1 GW en tiempo y costo (tasa base de megaproyectos on-time/on-budget ~8%) y cobranza íntegra a 15+ años, incluido CoreWeave (no IG).
- **dependencia_politica_publica**: Baja: no hay subsidios federales críticos. Hay dependencia de tarifas e interconexión de utilities en ND y de incentivos fiscales estatales (no verificados).
- **critical_unverified_assumption**: Que el NOI de los leases supere con holgura el servicio de deuda de proyecto al 6,75-7% más el preferido, y que CoreWeave honre 15 años de renta.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, se acumulan dos años de intereses al ~7% sobre más de $5B (unos $700M o más) sin renta compensatoria, más los bridges y la posible dilución. Las penalidades por entrega tardía podrían dar derecho de salida a inquilinos. Probablemente destruye gran parte del residual del common: la tesis es muy sensible al atraso.
- **analyst_classification**: satelite

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: infra
- **arquetipo_confirmado**: infra
- **override_razon**: None
- **metrica_obligatoria_nombre**: cobertura del EV por revenue contratado IG (PV)
- **metrica_obligatoria_bajo**: 0.4
- **metrica_obligatoria_alto**: 1.2
- **banda_inputs**:
  - **cobertura_ig_bajo**: 0.4
- **precio_referencia**: 15.93
- **financing_gap**: None
- **permanent_loss_mechanism**: Default o renegociación del inquilino ancla (o sobrecosto de construcción) con deuda secured de proyecto senior: los acreedores se quedan con los activos y el common queda en cero.
- **status**: INCOMPLETE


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
  - **motivo**: XBRL: coincide (3.419e+08 ≈ 3.419e+08)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (company_statement)
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.95e+09 ≈ 2.95e+09)
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-6.238e+07 ≈ -6.238e+07)
- [10]:
  - **claim_id**: C11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [11]:
  - **claim_id**: C12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central C3: fuente NO primaria (company_statement) — no es un hecho verificado
