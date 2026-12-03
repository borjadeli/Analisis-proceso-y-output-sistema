# RKLB — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-09 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Rocket Lab (RKLB): lanzador de cohetes chicos (Electron/HASTE, el único lanzador chico occidental con cadencia alta) + fabricante de satélites y componentes (Space Systems, que ya genera ~80% del revenue; contratos SDA Tranche 3 por $816M). En 9M 2026 facturó $702M (+66%); en Q3 2026 $268M (+73% interanual), con backlog de $3,57B y cash flow operativo GAAP positivo de $7,2M en el trimestre. Cuello: capacidad de lanzamiento medio fuera de SpaceX (escasa) y fabricación rápida de buses satelitales para defensa. Captura de valor: en lanzamiento chico captura poco, porque el mercado es limitado y F

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: -4702133000.0
- **acciones**: 632020915.0
- **caja**: 4703849000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 93.7862, 'base': 27.8624, 'bear': 11.177}, 'e_v': 29.9334, 'precio': 60.39, 'retorno_esperado': -0.131, 'perdida_bear': -0.8149, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $14.88; hoy $60.39 (retorno esperado -13%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7000000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 5
  - **prob**: 0.12
  - **fcf_cumulative**: -4240000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.15
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 3800000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 5
  - **prob**: 0.53
  - **fcf_cumulative**: -5440000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.15
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 2600000000.0
  - **multiplo_salida**: 3.0
  - **anios**: 5
  - **prob**: 0.35
  - **fcf_cumulative**: -7240000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.18

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue de FY2027 reportado en el 
  - **afirmacion**: Si el revenue de FY2027 reportado en el 10-K (incluye ~medio año de Iridium) es menor a $1,6B, el crecimiento que exige el precio (~40% CAGR proforma) queda refutado.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1600000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 14.8822
- **recorte**: 20.3721
- **salida**: 63.8293

### Factores de carga
- **ciclo_defensa**: 1.0
- **espacio_lanzamiento**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
Rocket Lab (RKLB): lanzador de cohetes chicos (Electron/HASTE, el único lanzador chico occidental con cadencia alta) + fabricante de satélites y componentes (Space Systems, que ya genera ~80% del revenue; contratos SDA Tranche 3 por $816M). En 9M 2026 facturó $702M (+66%); en Q3 2026 $268M (+73% interanual), con backlog de $3,57B y cash flow operativo GAAP positivo de $7,2M en el trimestre. Cuello: capacidad de lanzamiento medio fuera de SpaceX (escasa) y fabricación rápida de buses satelitales para defensa. Captura de valor: en lanzamiento chico captura poco, porque el mercado es limitado y Falcon 9 rideshare pone un techo al precio. El valor grande depende de Neutron (lanzador medio reutilizable), que todavía no voló: el debut se atrasó a NET 2027 por fallas en el material compuesto del tanque. Si Neutron llega tarde, SpaceX, New Glenn y otros resuelven el cuello por otro camino. En Space Systems compite con primes (Lockheed, L3Harris, Northrop) y se queda con margen de integrador vertical, no de monopolio. Cambio de perfil: compra de Iridium (~$8B, $54/acción en efectivo + acciones, cierre esperado a mediados de 2027). La parte en efectivo ya está financiada con un ATM de $1,94B ya completado, y además se asume/garantiza el term loan de Iridium (~$1,8B). Con eso RKLB pasa a ser una plataforma integrada con ingresos recurrentes de servicios y espectro en banda L. La tesis pasa a ser: Neutron + sinergia vertical con Iridium.


### Valuacion que exige el precio
A $58,74 el EV es de $34,8B: ~58x el revenue de FY2025, ~35x el run-rate standalone de 2026 (~$0,98B) y ~9,8x el backlog. Proforma con Iridium (+~$3,8B en acciones y +~$1,8B de deuda) el EV queda en ~$40B contra ~$1,9B de revenue combinado. Para justificarlo con un múltiplo de salida de 6x revenue a 5 años y 10% de costo de capital, en 2031 hacen falta ~$10-11B de revenue: un CAGR proforma de ~40% durante 5 años. La tasa base es de ~3% (gr_sales_40_5y); para la parte standalone, ~50% CAGR (~2%). El precio ya descuenta que Neutron vuele en 2027, alcance cadencia y capture una porción grande del lanzamiento medio no-SpaceX, y que Space Systems + Iridium escalen con margen. En el escenario base el valor por acción queda por debajo del precio.


### Conviccion: 0.35


### Caja neta terminal: 3060000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue de Q3 2026 de $267,8M, +73% interanual, impulsado por Space Systems (+$100,6M) y 6 lanzamientos de Electron.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000074/rklb-20260930.htm
  - **cited_text**: We generated $267.8 million and $155.1 million in revenue for the three months ended September 30, 2026 and 2025
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 267.834
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Backlog récord de $3,57B, +52% contra Q2 2026; 117 lanzamientos en backlog.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000073/rklb-11092026ex991.htm
  - **cited_text**: alongside a record backlog which has grown to $3.57 billion
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 3.57
  - **escala**: B
  - **periodo**: instant
- [2]:
  - **claim_id**: C3
  - **contenido**: Cash flow operativo GAAP positivo de $7,2M en Q3 2026 (primer trimestre positivo).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1819994/000181999426000073/rklb-11092026ex991.htm
  - **cited_text**: Positive GAAP operating cash flow of $7.2M.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 7.2
  - **escala**: M
  - **periodo**: Q
- [3]:
  - **claim_id**: C4
  - **contenido**: El primer lanzamiento de Neutron quedó para NET 2027, y su backlog es de 16 misiones (más de $515M firmados en Q3, precio base de $70M en varias).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1819994/000181999426000073/rklb-11092026ex991.htm
  - **cited_text**: With first launch now targeted for no earlier than 2027
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Acuerdo definitivo para adquirir Iridium a $54 por acción, en efectivo y acciones.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000175392626001087/g085783_ex99-1.htm
  - **cited_text**: Rocket Lab will acquire all the outstanding shares of Iridium common stock for $54 per share in a cash and stock transaction.
  - **source_date**: 2026-06-29
  - **known_at**: 2026-06-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: Se completó el ATM de $1,944B para financiar la parte en efectivo de la compra de Iridium; cierre esperado a mediados de 2027; RKLB USA garantizará (sin garantía real) el term loan de Iridium.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000175392626001771/g085951_ex99-1.htm
  - **cited_text**: Rocket Lab completes the $1.944 billion At-The-Market to fully fund its pending acquisition of Iridium Communications - expected to close in mid-2027
  - **source_date**: 2026-09-15
  - **known_at**: 2026-09-15
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Caja de $4,45B al 30/09/2026 (incluye lo recaudado por el ATM, comprometido para Iridium).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000074/rklb-20260930.htm
  - **cited_text**: cash and cash equivalents (XBRL CashAndCashEquivalents 4,447,665 thousand)
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 4447.665
  - **escala**: M
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Acciones en circulación: 632,0M, contra 534,2M un año antes (+18,3%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000074/rklb-20260930.htm
  - **cited_text**: shares of common stock outstanding (dei 632,020,915)
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 632.020915
  - **escala**: M
  - **periodo**: instant
- [8]:
  - **claim_id**: C9
  - **contenido**: Contrato prime de la SDA por $816M para 18 satélites Tracking Layer Tranche 3.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1819994/000181999425000024/ex991.htm
  - **cited_text**: Rocket Lab Awarded $816M Prime Contract to Build Missile- Defense Satellite Constellation for U.S. Space Force
  - **source_date**: 2025-12-19
  - **known_at**: 2025-12-19
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Revenue de FY2025: $601,8M (+38% contra FY2024); pérdida operativa de FY2025: -$228,8M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000074/rklb-20260930.htm
  - **cited_text**: Revenues FY2025 601,799 (XBRL companyfacts, 10-K 2026-02-26)
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 601.799
  - **escala**: M
  - **periodo**: FY
- [10]:
  - **claim_id**: C11
  - **contenido**: Guía de revenue para Q4 2026: entre $270M y $290M.
  - **tipo**: declaracion_empresa
  - **source_url**: https://investors.rocketlabcorp.com/news-releases/news-release-details/rocket-lab-announces-third-quarter-2026-financial-results-posts
  - **cited_text**: Revenue between $270 million and $290 million.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: Se espera convertir en revenue ~32,9% del backlog dentro de los próximos 12 meses (~$1,17B).
  - **tipo**: declaracion_empresa
  - **source_url**: https://ca.investing.com/news/stock-market-news/rocket-lab-q3-2026-slides-record-268m-revenue-36b-backlog-93CH-4944784
  - **cited_text**: approximately 32.9% of its ending Q3 backlog is expected to be recognized within 12 months
  - **source_date**: 2026-11-09
  - **known_at**: 2026-11-09
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: C13
  - **contenido**: La acción hizo máximo de $150,23 el 27/05/2026 y cayó 49,7% en seis meses (cierre de $53,07 a principios de noviembre).
  - **tipo**: hecho
  - **source_url**: https://www.trefis.com/stock/rklb/articles/623715/what-sent-rocket-lab-stock-higher/2026-11-07
  - **cited_text**: The shares lost 49.7% over the past six months
  - **source_date**: 2026-11-07
  - **known_at**: 2026-11-07
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [13]:
  - **claim_id**: C14
  - **contenido**: Causa del atraso de Neutron: vacíos en la fabricación en fibra de carbono del tanque de propelente de la primera etapa.
  - **tipo**: hecho
  - **source_url**: https://www.nasaspaceflight.com/2026/10/carbon-fibre-force-rocket-lab-delay-neutron-debut/
  - **cited_text**: carbon fibre manufacturing problems on the first stage propellant tank
  - **source_date**: 2026-10-15
  - **known_at**: 2026-10-15
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [14]:
  - **claim_id**: C15
  - **contenido**: La deuda de Iridium que RKLB pasaría a cargar: ~$1,775B.
  - **tipo**: estimacion
  - **source_url**: https://tech-insider.org/rocket-lab-64-percent-collapse-neutron-2027-space-infrastructure-2026/
  - **cited_text**: the Iridium debt the company would carry stands at $1.775 billion
  - **source_date**: 2026-11-16
  - **known_at**: 2026-11-16
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 1.775
  - **escala**: B
  - **periodo**: instant
- [15]:
  - **claim_id**: C16
  - **contenido**: Los insiders vendieron cerca de 6M de acciones en 2026.
  - **tipo**: estimacion
  - **source_url**: https://seekingalpha.com/article/4955605-how-rocket-lab-corporation-became-a-falling-knife
  - **cited_text**: Insiders have disposed of nearly six million shares in 2026
  - **source_date**: 2026-10-21
  - **known_at**: 2026-10-21
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [16]:
  - **claim_id**: C17
  - **contenido**: Revenue de Iridium ~ $0,85-0,9B y OEBITDA ~ $0,45-0,5B anuales (orden de magnitud: dato previo, no verificado en esta sesión).
  - **tipo**: estimacion
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000175392626001087/g085783_ex99-1.htm
  - **cited_text**: Iridium’s global network, spectrum, and experience
  - **source_date**: 2026-06-29
  - **known_at**: 2026-06-29
  - **materiality**: secundaria
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C2
- C5
- C6
- C7

### bull
- **tesis**: RKLB se convierte en el 'segundo SpaceX' integrado verticalmente: Neutron vuela en 2027, alcanza cadencia de 10+/año en 2029 con precios de ~$70M en un mercado de lanzamiento medio escaso; Space Systems (SDA, satélites para constelaciones) sigue componiendo a 30%+; Iridium aporta flujo recurrente, espectro en banda L y un cliente cautivo para la próxima constelación (lanzamiento + buses propios). Revenue de ~$7B en 2031 con margen operativo de ~25%.
- **supuestos**:
  - Neutron llega a primer vuelo exitoso en 2027 y a reutilización en 2028-29
  - El backlog de Neutron (16 misiones) se ejecuta sin cancelaciones
  - El cierre de Iridium a mediados de 2027 se da sin remedios materiales
  - Crecimiento combinado de ~28% anual 2026-2031 y expansión de margen a ~25% EBIT
  - Múltiplo de salida de 10x revenue (plataforma espacial líder con margen alto)
- **contraste_con_calculadoras**: Aun con el bull (revenue de $7B x 10x + ~$4,3B de caja neta, ~800M de acciones tras Iridium y SBC) el valor da ~$93/acción: MOIC ~1,6x en 5 años (~10% anual). El precio actual ya descuenta la mayor parte del bull; la asimetría no está a favor.
- **evidencia**: []

### bear
- **tesis**: Neutron es un programa caro que llega tarde: atrasos repetidos (2024→2025→NET 2027), problemas de material compuesto y, mientras tanto, SpaceX (ya cotizante) y New Glenn absorben la demanda de lanzamiento medio con precios más bajos. RKLB queda como integrador de satélites con márgenes de contratista de defensa (brutos ~34%) y un Iridium apalancado comprado al pico, pagado en parte con acciones a precios inflados. Electron se estanca frente al rideshare. La valuación converge a la de un prime/integrador: 2-3x revenue.
- **supuestos**:
  - Neutron no logra cadencia comercial antes de 2029, o falla en el primer vuelo
  - Clientes de Neutron cancelan o migran a Falcon 9 / New Glenn
  - Space Systems crece pero con margen operativo de un dígito bajo
  - Iridium suma deuda (~$1,8B garantizados) y riesgo de reemplazo de constelación
  - Múltiplo de salida de 3x revenue (comparables integradores/operadores satelitales)
- **contraste_con_calculadoras**: Bear: revenue de $2,6B x 3x = EV de $7,8B + ~$1,3B de caja neta, sobre ~800M de acciones → ~$11/acción (−80%). El runway de 175 meses del pack no protege: el valor del bear viene del múltiplo, no de la caja, y ~$1,9B de la caja ya está comprometida para Iridium.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados de Q4 2026: contra la guía de $270-290M y continuidad del OCF positivo
  - **fecha_esperada**: 2027-02-26
  - **tipo**: earnings
- [1]:
  - **descripcion**: Primer lanzamiento de Neutron (NET 2027) desde LC-3
  - **fecha_esperada**: 2027-09-30
  - **tipo**: producto
- [2]:
  - **descripcion**: Cierre de la compra de Iridium (aprobaciones regulatorias, voto de accionistas)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: regulatorio
- [3]:
  - **descripcion**: Nuevos contratos de Neutron/SDA (Tranche 4 y constelaciones)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: atraso_producto_critico
  - **severidad**: alta
  - **cita**:
    - **claim**: Neutron vuelve a atrasarse a NET 2027 por problemas de fibra de carbono en el tanque
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1819994/000181999426000073/rklb-11092026ex991.htm
    - **source_date**: 2026-11-09
    - **verification**: confirmed_by_filing
- [1]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: Acciones +18,3% en 12 meses (534M→632M) por ATMs de ~$0,47B en abril y $1,94B en septiembre, más el pago en acciones de Iridium todavía pendiente
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000175392626001771/g085951_ex99-1.htm
    - **source_date**: 2026-09-15
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No verifiqué la relación de canje ni el número de acciones RKLB a emitir por Iridium, ni el tamaño exacto del term loan (~$1,775B según prensa). Los escenarios asumen ~65M de acciones y $1,775B de deuda
    - **source_url**: https://tech-insider.org/rocket-lab-64-percent-collapse-neutron-2027-space-infrastructure-2026/
    - **source_date**: 2026-11-16
    - **verification**: media_report
- [3]:
  - **tipo**: adquisicion_transformacional
  - **severidad**: media
  - **cita**:
    - **claim**: Compra de Iridium por ~$8B, en efectivo y acciones, comprada cerca del pico de la acción; riesgo de integración y garantía de deuda
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001819994/000175392626001087/g085783_ex99-1.htm
    - **source_date**: 2026-06-29
    - **verification**: confirmed_by_filing
- [4]:
  - **tipo**: ventas_insiders
  - **severidad**: baja
  - **cita**:
    - **claim**: Insiders vendieron ~6M de acciones en 2026
    - **source_url**: https://seekingalpha.com/article/4955605-how-rocket-lab-corporation-became-a-falling-knife
    - **source_date**: 2026-10-21
    - **verification**: media_report
- [5]:
  - **tipo**: volatilidad_precio_explicada
  - **severidad**: media
  - **cita**:
    - **claim**: −49,7% en 6 meses desde el máximo de $150 (27/05/2026). Explicación: euforia pre-IPO de SpaceX y anuncio de Iridium → luego atraso de Neutron (oct), ATM de $1,94B y reseteo de growth/IA en octubre
    - **source_url**: https://www.trefis.com/stock/rklb/articles/623715/what-sent-rocket-lab-stock-higher/2026-11-07
    - **source_date**: 2026-11-07
    - **verification**: media_report

### falsador
- **afirmacion**: Si el revenue de FY2027 reportado en el 10-K (incluye ~medio año de Iridium) es menor a $1,6B, el crecimiento que exige el precio (~40% CAGR proforma) queda refutado.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Revenue de FY2027 < $1,6B: implicaría un standalone de ~≤$1,15B (crecimiento <17%), Neutron sin contribución material y/o Iridium sin cerrar.
- **id**: F-RKLB-REV-FY2027
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: Primer lanzamiento orbital exitoso de Neutron con carga de cliente, registrado por FAA/Space-Track
  - **umbral**: antes de 2027-12-31
  - **comparador**: Falcon 9 y New Glenn ya operativos en lanzamiento medio; Neutron es el único acceso de RKLB a ese mercado y a su precio de $70M
  - **fuente_medicion**: Licencia y registro de lanzamiento de la FAA AST + catálogo de objetos de Space-Track; confirmación en el 10-K FY2027
  - **accion_si_dispara**: Si Neutron no voló al 2027-12-31: despertar al PM, recortar 50% y reclasificar a watchlist
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1600000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Primer vuelo orbital exitoso de Neutron (NET 2027) y cierre de Iridium (a mediados de 2027)
- **months_to_inflection**: 10
- **fundamental_impact_if_successful**: Desbloquea el backlog de 16 misiones a ~$70M (>$1B) y el lanzamiento cautivo de constelaciones propias e Iridium NEXT-gen; Iridium suma ~$0,9B de revenue recurrente con FCF positivo
- **independent_evidence**: Contratos firmados por terceros: SDA T3 por $816M (SEC 8-K), $515M+ de Neutron firmados por operadores de constelaciones; la escasez de capacidad de lanzamiento medio no-SpaceX es reconocida por el mercado (suba del precio base). En contra: los atrasos repetidos de Neutron
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Cubierto. Liquidez de $4,7B; descontados ~$1,94B comprometidos para Iridium, quedan ~$2,7B contra un capex de Neutron ya mayormente invertido y OCF que ya es positivo
- **stress_funding_gap**: Bajo estrés (Neutron +2 años, OCF de −$300M/año) la caja libre alcanza más de 5 años; la deuda garantizada de Iridium suma servicio de deuda, pero la respalda el FCF de Iridium
- **subsequent_capital_need**: Bajo si Neutron funciona (las ventas a cadencia autofinancian). Una próxima constelación Iridium o constelación propia podría exigir capex multimillonario y nueva deuda/equity
- **dilution_exposure**: Alta histórica (+18% en 12m); pendiente la emisión en acciones por Iridium (~65M estimadas, ~10%), más SBC de ~3%/año. El ATM está registrado y se usa con agresividad
- **price_implied_requirements**: ~40% CAGR proforma por 5 años con múltiplo de salida de 6x revenue (tasa base ~3%, gr_sales_40_5y); el escenario base da ~$27/acción contra $58,74
- **dependencia_politica_publica**: Media-alta: Space Systems depende del gasto de defensa de EE.UU. (SDA/Space Force, contratos OTA obligados). El presupuesto PWSA puede reasignarse; el subsidio no es directo
- **critical_unverified_assumption**: Que Neutron alcance cadencia y reutilización a un costo que permita márgenes altos a ~$50-70M por lanzamiento frente a Falcon 9
- **test_de_atraso**: Si todo sale bien pero dos años tarde (Neutron con cadencia en 2030-31): la caja aguanta, pero el bull a 5 años se reduce a ~base, el múltiplo comprime y la paciencia del mercado ya se perdió una vez (−65% desde el máximo). El retorno anual pasa de ~10% a ~0-negativo: la inversión no rinde aunque la empresa sobreviva
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7000000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 25.0
  - **anios**: 5
  - **prob**: 0.12
  - **ancla_tasa_base**: gr_sales_30_5y
  - **fcf_cumulative**: -4240000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 500000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.15
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 3800000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 12.0
  - **anios**: 5
  - **prob**: 0.53
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -5440000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.15
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 2600000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 3.0
  - **margen_terminal_pct**: 5.0
  - **anios**: 5
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -7240000000.0
  - **new_equity_proceeds**: 3800000000.0
  - **new_equity_shares**: 65000000.0
  - **new_debt**: 1775000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.18

### factores_carga
- [0]:
  - **factor**: ciclo_defensa
  - **intensidad**: 1.0
- [1]:
  - **factor**: espacio_lanzamiento
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: revenue_cagr_5y_proforma
- **metrica_obligatoria_bajo**: 0.18
- **metrica_obligatoria_alto**: 0.32
- **banda_inputs**:
  - **g_exigido**: 0.4
  - **g_sost_bajo**: 0.18
  - **g_sost_alto**: 0.32
- **precio_referencia**: 58.74
- **financing_gap**: 0.0
- **permanent_loss_mechanism**: Neutron no logra cadencia comercial y la valuación converge a la de un integrador de satélites (2-3x revenue) sobre una base de acciones ya diluida por ATMs e Iridium, lo que deja pérdidas de ~80% que no se recuperan.
- **status**: COMPLETE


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
  - **motivo**: XBRL: coincide (2.678e+08 ≈ 2.678e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.57e+09 ≈ 3.573e+09)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 7.2e+06 vs XBRL -5.033e+07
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.448e+09 ≈ 4.448e+09)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.32e+08 ≈ 6.32e+08)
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
  - **motivo**: XBRL: coincide (6.018e+08 ≈ 6.018e+08)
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
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [14]:
  - **claim_id**: C15
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [15]:
  - **claim_id**: C16
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [16]:
  - **claim_id**: C17
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)

### Flags de supervivencia


### Motivos / notas
- no-central C3 contradice XBRL: difiere: claim 7.2e+06 vs XBRL -5.033e+07
- central C5: fuente NO primaria (company_statement) — no es un hecho verificado
- central C6: fuente NO primaria (company_statement) — no es un hecho verificado
- calibración bull (D3): ancla 'gr_sales_30_5y' no verificada contra la fuente — informa, no gatea