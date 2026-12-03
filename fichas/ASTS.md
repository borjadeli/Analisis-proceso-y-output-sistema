# ASTS — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** especulativa · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

AST SpaceMobile (ASTS) construye una constelación LEO de satélites BlueBird con antenas phased-array gigantes para dar banda ancha celular directa a smartphones sin modificar (direct-to-device, D2D/SCS), usando el espectro de los operadores móviles socios (AT&T, Verizon, Vodafone, Rakuten, etc.) y con un carril dual-use para el gobierno de EE.UU. (rating DPAS). El cuello es doble: (1) espectro + acuerdos con los operadores (el que tiene a los operadores captura el reparto de ingresos) y (2) capacidad de lanzamiento, que hoy NO controla: BB7 se perdió en New Glenn-3 (abril 2026), New Glenn expl

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.0
- **deuda_neta**: -1447115996.0
- **acciones**: 311349798.0
- **caja**: 5530824996.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 93.2562, 'base': 18.6977, 'bear': 0.0}, 'e_v': 22.4024, 'precio': 30.52, 'retorno_esperado': -0.06, 'perdida_bear': -1.0, 'horizonte': 5, 'exige_el_precio': 'rendir 20% a 5a pide ≤ $9.00; hoy $30.52 (retorno esperado -6%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2800000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 5
  - **prob**: 0.15
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 30000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 800000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 5
  - **prob**: 0.45
  - **fcf_cumulative**: -3500000000.0
  - **new_equity_proceeds**: 2000000000.0
  - **new_equity_shares**: 95000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 100000000.0
  - **multiplo_salida**: 8.0
  - **anios**: 5
  - **prob**: 0.4
  - **fcf_cumulative**: -4500000000.0
  - **new_equity_proceeds**: 2000000000.0
  - **new_equity_shares**: 170000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.08

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue trimestral reportado del 3
  - **afirmacion**: Si el revenue trimestral reportado del 3T27 (10-Q de nov-2027) es menor a $75M, la red no está monetizando servicio D2C a escala y la tesis de inflexión 2027 cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 75000000.0
  - **fecha_limite**: 2027-11-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 9.003
- **recorte**: 15.2467
- **salida**: 63.4686

### Factores de carga
- **espacio_lanzamiento**: 1.0
- **ciclo_defensa**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
AST SpaceMobile (ASTS) construye una constelación LEO de satélites BlueBird con antenas phased-array gigantes para dar banda ancha celular directa a smartphones sin modificar (direct-to-device, D2D/SCS), usando el espectro de los operadores móviles socios (AT&T, Verizon, Vodafone, Rakuten, etc.) y con un carril dual-use para el gobierno de EE.UU. (rating DPAS). El cuello es doble: (1) espectro + acuerdos con los operadores (el que tiene a los operadores captura el reparto de ingresos) y (2) capacidad de lanzamiento, que hoy NO controla: BB7 se perdió en New Glenn-3 (abril 2026), New Glenn explotó en la plataforma el 28 de mayo, el bloque de ~45 satélites pasó de 2026 a mediados de 2027 y la próxima tanda aún no tiene fecha con SpaceX. El precio cayó de ~$113 (fines de mayo) a $30,7 (-73%). Captura de valor: ASTS se queda con ~50% del revenue share con los operadores, pero el operador controla al cliente y el precio, y SpaceX/Starlink D2C (con el espectro comprado a EchoStar) es a la vez competidor y proveedor de lanzamiento. Si Starlink resuelve el D2C por otro camino con más satélites y lanzamiento propio, el cuello lo captura otro: ese es el falsador estructural. Revenue actual ($42,3M en el 3T26) viene sobre todo de gateways e hitos del gobierno de EE.UU., no del servicio D2C recurrente que valida la tesis.


### Valuacion que exige el precio
Market cap $12,3B (≈401M acciones económicas incluyendo Clase B/C; Yahoo reporta 311M Clase A), EV del pack $10,9B, 153x el revenue FY25 de $70,9M y ~64x el run-rate del 3T26 ($42,3M × 4). La deuda de largo plazo es de $4,08B (mayormente convertibles) contra ~$5,3B líquidos, o sea ~$1,2B de caja neta hoy. Mi lectura: el precio exige llegar a ~$1,5-2B de revenue con margen EBITDA del 60% o más hacia 2031, lo que implica una constelación de unos 100+ satélites operativos en 2028 y revenue share D2C real con los operadores. Desde ~$150M estimados para 2026, eso es un CAGR de 60-70% a 5 años (la tasa base para ≥50% CAGR a 5 años es ~2%). Con mis escenarios, el precio implica una probabilidad de ~40-45% de algo entre base alto y bull, contra mi 15% de bull.


### Conviccion: 0.0


### Caja neta terminal: None · Dilucion esperada %: None


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue 3T26 de $42,3M, impulsado por entregas de gateways e hitos del gobierno de EE.UU. (no por servicio D2C recurrente).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526453758/asts-ex99_1.htm
  - **cited_text**: Third quarter revenue of $42.3 million driven by gateway deliveries and U.S. Government milestones met
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 42.3
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: La empresa apunta a ~45 BlueBird en órbita para mediados de 2027 (antes: fin de 2026) y a acuerdos de lanzamiento por más de 100 satélites desplegados entre 2027 y 2028.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526453758/asts-ex99_1.htm
  - **cited_text**: Targeting approximately 45 BlueBird satellites in orbit by middle 2027
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 45.0
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: BB7 quedó en una órbita más baja que la planeada en la misión New Glenn 3 (19-abr-2026); BB6 (Block 2) se desplegó en febrero de 2026; los 5 Block 1 están en órbita desde septiembre de 2024.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526342550/asts-20260630.htm
  - **cited_text**: On April 19, 2026, during the New Glenn 3 mission, BB7 was placed into a lower than planned orbit by the upper stage of the launch vehicle.
  - **source_date**: 2026-08-10
  - **known_at**: 2026-08-10
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Concesión de la FCC (Supplemental Coverage from Space) que autoriza el servicio comercial en EE.UU. con hasta 248 satélites.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526216946/asts-ex99_1.htm
  - **cited_text**: FCC grant of Supplemental Coverage from Space authorizes provision of commercial SpaceMobile Service in the United States
  - **source_date**: 2026-05-11
  - **known_at**: 2026-05-11
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 248.0
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: $1.000M de financiamiento no dilutivo del Ministerio de Asuntos Internos y Comunicaciones de Japón para fabricar y lanzar satélites midband.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526453758/asts-ex99_1.htm
  - **cited_text**: $1.0 billion in non-dilutive funding for manufacturing and launch of midband satellites from the Japan Ministry of Internal Affairs and Communications
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 1.0
  - **escala**: B
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Anuncio de Blacklift, un cohete reutilizable propio de 20 t con motores de Firefly, para lanzar BlueBirds desde fines de 2028 (otro programa de capex y de ingeniería).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1780312/000149315226050513/ex99-1.htm
  - **cited_text**: Starting in late 2028, the use of the Blacklift rocket will complete AST SpaceMobile's end-to-end vertical integration
  - **source_date**: 2026-11-06
  - **known_at**: 2026-11-06
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Caja, equivalentes y caja restringida de ~$3.200M al 30-sep-2026. El XBRL del pack da cash $2.799M + inversiones de corto plazo $2.500M; la diferencia es de definición.
  - **tipo**: declaracion_empresa
  - **source_url**: https://feeds.issuerdirect.com/news-release.html?newsid=7492534759712978&amp=&symbol=ASTS
  - **cited_text**: As of September 30, 2026, we had cash, cash equivalents, and restricted cash of approximately $3.2 billion
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 3.2
  - **escala**: B
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Opex total del 3T26 de $211,0M (incluye $77,4M de D&A y SBC); opex ajustado de $133,6M, +$14,5M contra el 2T26.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.marketscreener.com/news/ast-spacemobile-provides-business-update-and-third-quarter-2026-results-ce785fd3d18cf025
  - **cited_text**: Total operating expenses for the third quarter of 2026 were $211.0 million, including $77.4 million of depreciation and amortization
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 211.0
  - **escala**: M
  - **periodo**: Q
- [8]:
  - **claim_id**: C9
  - **contenido**: El 15-jul-2026 la empresa movió el bloque de ~45 satélites a principios de 2027 y lanzó una oferta de convertibles por $1.000M; la acción se desplomó.
  - **tipo**: hecho
  - **source_url**: https://invezz.com/news/2026/07/16/ast-spacemobile-stock-sinks-on-double-dose-of-bad-news/
  - **cited_text**: targeting the launch of its next block of roughly 45 BlueBird satellites for early 2027
  - **source_date**: 2026-07-16
  - **known_at**: 2026-07-16
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 1.0
  - **escala**: B
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: New Glenn explotó en la plataforma el 28-may-2026 y no volvió a volar; la próxima tanda no tiene fecha de SpaceX; Berenberg bajó a Hold con objetivo $30 (27-nov), igualado por Barclays; rally de 28% en la última semana.
  - **tipo**: hecho
  - **source_url**: https://247wallst.com/investing/2026/12/02/ast-spacemobile-just-rallied-28-in-a-week-can-asts-stock-make-a-forever-floor-out-of-30
  - **cited_text**: BlueBird satellites in AST SpaceMobile's next batch still lack a SpaceX launch date
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Cierre de $113,41 el 29-may-2026 (-14,8% en el día) tras la explosión de New Glenn y un downgrade de Deutsche Bank: es el punto de partida de la caída de ~73% a $30,7.
  - **tipo**: hecho
  - **source_url**: https://www.fool.com/coverage/stock-market-today/2026/05/29/stock-market-today-may-29-ast-spacemobile-falls-after-blue-origin-rocket-test-failure-raises-launch-delay-fears/
  - **cited_text**: The stock closed Friday at $113.41, down 14.79%.
  - **source_date**: 2026-05-29
  - **known_at**: 2026-05-29
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 113.41
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: La empresa activaría un servicio nacional intermitente en EE.UU. y otros mercados clave antes de fin de 2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526453758/asts-ex99_1.htm
  - **cited_text**: Nationwide intermittent service activation in the United States and other key markets before year-end 2026
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: Market cap de Yahoo de $12.313M / precio $30,727 ≈ 400,7M acciones económicas (incluye Clase B/C), contra 311M Clase A en shares_outstanding. La valuación debe usar ~401M + convertibles.
  - **tipo**: inferencia
  - **source_url**: https://247wallst.com/investing/2026/12/02/ast-spacemobile-just-rallied-28-in-a-week-can-asts-stock-make-a-forever-floor-out-of-30
  - **cited_text**: Launch delays, a rival that doubles as a supplier, and heavy debt will decide whether that line holds or breaks.
  - **source_date**: 2026-12-03
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: 400.7
  - **escala**: M
  - **periodo**: instant

### tesis_claims_soporte
- C1
- C2
- C3
- C4

### bull
- **tesis**: ASTS es la única arquitectura D2C con banda ancha real (phased arrays de ~223 m² que ya demostraron ~99 Mbps pico a teléfonos sin modificar) y con acuerdos de revenue share con operadores que suman miles de millones de suscriptores, más la licencia SCS de la FCC para 248 satélites y un carril dual-use del gobierno de EE.UU. con DPAS. La caja (~$5,3B líquidos más $1B no dilutivo de Japón) financia el bloque de ~45 satélites. Si SpaceX y New Glenn retoman la cadencia en 2027, la red llega a cobertura continua en EE.UU. en 2027-28, el revenue share D2C escala a varios miles de millones con márgenes de infraestructura (70%+) y la acción a $30 (−73% desde mayo) descuenta un atraso que no destruye la economía terminal.
- **supuestos**:
  - ≥45 BlueBird operativos al 3T27 y >100 a fines de 2028
  - Revenue 2031 ~$4B, con margen EBITDA del 70% → EBITDA de $2,8B
  - Starlink D2C no erosiona el pricing de los operadores ni les quita los acuerdos
  - Emisión adicional limitada (~$1,5B a ~$50/acción)
  - Múltiplo de salida de 12x EBITDA, propio de una infra satelital madura que crece >20%
- **contraste_con_calculadoras**: Con EV terminal ~$33,6B y deuda neta de ~$2B, el equity queda en ~$31B sobre ~470M acciones ≈ $66/acción en 2031, unas 2,1x el precio (~16% TIR). Hace falta un CAGR de revenue >60% durante 5 años (tasa base ≤2% en gr_sales_50_5y) o tratarlo como megaproyecto en tiempo (8%, mega_ontime_onbudget). Incluso el bull exige ejecutar casi sin más atrasos.
- **evidencia**: []

### bear
- **tesis**: El cuello no es de ASTS. La capacidad de lanzamiento la controlan terceros, uno de los cuales (SpaceX) es el competidor directo en D2C con espectro propio (comprado a EchoStar) y miles de satélites. Los atrasos acumulados (BB7 perdido, New Glenn en tierra desde mayo, 45 satélites corridos de 2026 a mediados de 2027, sin fecha de SpaceX) le dan a Starlink la ventana para quedarse con los operadores. ASTS además acumula $4B+ de deuda convertible y ahora suma un cohete propio (Blacklift) como segundo megaproyecto. El revenue actual son gateways e hitos del gobierno, no servicio. Si la cobertura continua llega en 2029, los operadores ya habrán negociado precios con Starlink, el revenue share se comprime y ASTS tiene que refinanciar y diluir a precios deprimidos. El equity queda subordinado a ~$4B de deuda.
- **supuestos**:
  - Al 3T27 menos de 30 satélites operativos por falta de cohetes y cadencia
  - Revenue 2031 ~$500M, EBITDA ~$100M (margen bajo por la competencia en precios)
  - Quema acumulada de ~$4,5B; necesita ~$2B de equity nuevo a ~$12 y ~$1B de deuda nueva
  - Los convertibles no convierten (out of the money) y quedan como deuda senior
  - Múltiplo de 8x EBITDA para un operador satelital subescala
- **contraste_con_calculadoras**: EV terminal ~$0,8B contra deuda neta terminal de ~-$4B: el equity vale ~0. Aun con un activo estratégico vendible (espectro de banda L/S, contratos con el gobierno) a 1-2x la deuda, el recupero para el común es <20% del precio actual. El runway del pack (58 meses; 45 en estrés) no protege porque el capex de constelación y cohete se come la liquidez antes de que llegue el revenue.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Activación del servicio nacional intermitente en EE.UU. con AT&T/Verizon (prometida antes de fin de 2026)
  - **fecha_esperada**: 2026-12-31
  - **tipo**: producto
- [1]:
  - **descripcion**: Fecha firme y lanzamiento de la próxima tanda en SpaceX Falcon 9
  - **fecha_esperada**: 2027-Q1
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Vuelta al vuelo de New Glenn con carga de BlueBirds (reservado para el 1T27)
  - **fecha_esperada**: 2027-Q1
  - **tipo**: capacidad
- [3]:
  - **descripcion**: 10-K FY2026: revenue, capex y deuda; primeros ingresos de servicio
  - **fecha_esperada**: 2027-03-01
  - **tipo**: earnings
- [4]:
  - **descripcion**: ~45 satélites en órbita (objetivo de la empresa: mediados de 2027)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [5]:
  - **descripcion**: Nuevas emisiones de convertibles o equity para el capex de 100+ satélites y el cohete Blacklift
  - **fecha_esperada**: 2027
  - **tipo**: financiamiento

### red_flags
- [0]:
  - **tipo**: ejecucion_lanzamiento
  - **severidad**: alta
  - **cita**:
    - **claim**: BB7 perdido en una órbita baja; New Glenn explotó en la plataforma el 28 de mayo y no volvió a volar; la próxima tanda sin fecha de SpaceX
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526342550/asts-20260630.htm
    - **source_date**: 2026-08-10
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: guidance_corrida
  - **severidad**: alta
  - **cita**:
    - **claim**: El objetivo de ~45 satélites pasó de fin de 2026 a mediados de 2027
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001780312/000119312526453758/asts-ex99_1.htm
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: apalancamiento_convertibles
  - **severidad**: alta
  - **cita**:
    - **claim**: Deuda de largo plazo de $4,08B (XBRL, 30-sep-2026), mayormente convertible; nueva emisión de $1B en julio de 2026
    - **source_url**: https://invezz.com/news/2026/07/16/ast-spacemobile-stock-sinks-on-double-dose-of-bad-news/
    - **source_date**: 2026-07-16
    - **verification**: media_report
- [3]:
  - **tipo**: competidor_proveedor
  - **severidad**: alta
  - **cita**:
    - **claim**: SpaceX es a la vez proveedor de lanzamiento y competidor D2C (Starlink)
    - **source_url**: https://247wallst.com/investing/2026/12/02/ast-spacemobile-just-rallied-28-in-a-week-can-asts-stock-make-a-forever-floor-out-of-30
    - **source_date**: 2026-12-02
    - **verification**: media_report
- [4]:
  - **tipo**: scope_creep_capex
  - **severidad**: media
  - **cita**:
    - **claim**: Cohete propio Blacklift de 20 t para fines de 2028: un segundo programa de capex con riesgo de ingeniería
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1780312/000149315226050513/ex99-1.htm
    - **source_date**: 2026-11-06
    - **verification**: confirmed_by_filing
- [5]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La caída de ~$113 (29-may) a ~$24 antes del rebote de noviembre se explica en parte por New Glenn, el atraso de julio, el convertible y el downgrade de Berenberg, pero no pude verificar los términos del convertible de jul-2026 (precio de conversión, capped call) ni la secuencia de precios de ago-oct por un límite de búsquedas
    - **source_url**: https://247wallst.com/investing/2026/12/02/ast-spacemobile-just-rallied-28-in-a-week-can-asts-stock-make-a-forever-floor-out-of-30
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [6]:
  - **tipo**: conteo_acciones
  - **severidad**: media
  - **cita**:
    - **claim**: shares_outstanding del pack (311M) excluye Clase B/C; el market cap implica ~401M acciones económicas
    - **source_url**: https://247wallst.com/investing/2026/12/02/ast-spacemobile-just-rallied-28-in-a-week-can-asts-stock-make-a-forever-floor-out-of-30
    - **source_date**: 2026-12-03
    - **verification**: hypothesis

### falsador
- **afirmacion**: Si el revenue trimestral reportado del 3T27 (10-Q de nov-2027) es menor a $75M, la red no está monetizando servicio D2C a escala y la tesis de inflexión 2027 cae.
- **fecha_limite**: 2027-11-15
- **que_lo_mataria**: Un revenue_q del 3T27 < $75M (menos de ~2x el 3T26, que es todo gateways e hitos del gobierno), o una constelación con menos de 40 BlueBird operativos al 30-sep-2027 según tracking público, mientras Starlink D2C suma operadores.
- **id**: F-ASTS-REVQ-2027
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: BlueBird Block 2 operativos en órbita (despliegue completado), contra la cadencia D2C de Starlink
  - **umbral**: < 40 satélites al 2027-09-30
  - **comparador**: Objetivo de ~45 a mediados de 2027 y número de operadores firmados por Starlink D2C en el mismo período
  - **fuente_medicion**: Catálogo Space-Track/CelesTrak (18th SDS), FCC IBFS/filings de la empresa y manifiestos de lanzamiento de SpaceX/Blue Origin
  - **accion_si_dispara**: Despertar al PM: recorte del 50% de la posición y revisión del bear como escenario base
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 75000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: ~45 BlueBird operativos y servicio continuo en EE.UU. con revenue share D2C reportado (no gateways ni hitos)
- **months_to_inflection**: 10
- **fundamental_impact_if_successful**: Pasar de revenue por hitos (~$40M/trimestre) a revenue recurrente de servicio con los operadores; valida el run-rate necesario para $1B+ de revenue en 2028-29 y reduce el costo de capital para financiar los 100+ satélites.
- **independent_evidence**: Licencia SCS de la FCC por hasta 248 satélites (regulador); BB6 desplegado y en operación; contratos y DPAS del gobierno de EE.UU.; $1B del MIC japonés. En contra: BB7 perdido, New Glenn sin volar desde mayo y analistas (Berenberg, Barclays) recortando por cadencia de lanzamiento.
- **traccion_0_4**: 2
- **milestone_funding_coverage**: ~$5,3B líquidos (pack: $2,8B de cash + $2,5B de inversiones de corto plazo) más $1B de Japón. Cubren holgadamente el bloque de ~45 satélites (~$1-1,5B estimado) y el opex (~$530M/año ajustado). El hito está financiado con capital comprometido.
- **stress_funding_gap**: Runway en estrés de 44,9 meses según el pack, pero eso es sin el capex de 100+ satélites ni Blacklift. Con un año más de atraso y capex de ~$2,5-3B para la constelación completa, el gap ronda $2-3B en 2028.
- **subsequent_capital_need**: $2-3B adicionales para pasar de 45 a 100+ satélites y el cohete Blacklift (2027-2029), probablemente vía convertibles o equity.
- **dilution_exposure**: Alta: ~40M acciones potenciales antidilutivas (pack), ~$4,08B de deuda mayormente convertible, overhang de emisiones recurrentes (4 convertibles en 18 meses) y ~401M acciones económicas incluyendo Clase B/C.
- **price_implied_requirements**: EV de $10,9B ≈ 153x el revenue FY25; exige revenue de ~$1,5-2B y EBITDA de 60%+ hacia 2031, o sea un CAGR >60% a 5 años (tasa base ≥50% CAGR a 5 años: ~2%) y ejecución de megaproyecto casi en tiempo (tasa base ~8%).
- **dependencia_politica_publica**: Moderada: licencia SCS de la FCC ya obligada; revenue y DPAS del gobierno de EE.UU. (contratos, no subsidio); $1B de Japón anunciado como no dilutivo (desembolso condicionado a hitos, sin verificar).
- **critical_unverified_assumption**: Que los operadores sigan priorizando a ASTS frente a Starlink D2C cuando la cobertura continua llegue 1-2 años tarde, sosteniendo un revenue share de ~50% con pricing premium.
- **test_de_atraso**: Si todo sale bien pero 2 años más tarde (cobertura continua en 2029, 100+ satélites en 2030): se queman ~$1-1,5B extra de opex e intereses, hay otra ronda de convertibles o equity de ~$2B a precios bajos (dilución del 20-35%) y Starlink consolida operadores en la ventana. El valor por acción del bull cae ~40-50% y la TIR desde $30 se vuelve de un dígito o negativa. La tesis es muy sensible al atraso.
- **analyst_classification**: especulativa

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: 70.0
  - **anios**: 5
  - **prob**: 0.15
  - **ancla_tasa_base**: mega_ontime_onbudget
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 1500000000.0
  - **new_equity_shares**: 30000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 55.0
  - **anios**: 5
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -3500000000.0
  - **new_equity_proceeds**: 2000000000.0
  - **new_equity_shares**: 95000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 8.0
  - **margen_terminal_pct**: 20.0
  - **anios**: 5
  - **prob**: 0.4
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -4500000000.0
  - **new_equity_proceeds**: 2000000000.0
  - **new_equity_shares**: 170000000.0
  - **new_debt**: 1000000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.08

### factores_carga
- [0]:
  - **factor**: espacio_lanzamiento
  - **intensidad**: 1.0
- [1]:
  - **factor**: ciclo_defensa
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: pre_revenue
- **arquetipo_confirmado**: pre_revenue
- **override_razon**: None
- **metrica_obligatoria_nombre**: p_exito_constelacion (prob. de ≥100 satélites operativos y revenue D2C ≥$1,5B para 2031)
- **metrica_obligatoria_bajo**: 0.12
- **metrica_obligatoria_alto**: 0.45
- **banda_inputs**:
  - **p_implicita_alto**: 0.45
  - **p_razonada_bajo**: 0.12
- **precio_referencia**: 30.727
- **financing_gap**: 3000000000.0
- **permanent_loss_mechanism**: Atrasos de lanzamiento que le ceden los operadores a Starlink mientras ~$4B de deuda convertible queda senior y obliga a refinanciar o diluir a precios deprimidos, dejando al común con un valor residual cercano a cero.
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
  - **motivo**: XBRL: coincide (4.23e+07 ≈ 4.232e+07)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [12]:
  - **claim_id**: C13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central C2: fuente NO primaria (company_statement) — no es un hecho verificado
- central C4: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'mega_ontime_onbudget' no verificada contra la fuente — informa, no gatea