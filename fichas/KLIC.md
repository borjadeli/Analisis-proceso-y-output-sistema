# KLIC — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Equipos de packaging (bonders, dicing, inspección) · **Cobertura datos:** FULL

**Fecha deep:** 2026-11-22 · **Conocido hasta:** 2026-11-19 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Kulicke & Soffa (KLIC) es el líder histórico en wire bonders (ball/wedge) y está tratando de entrar en advanced packaging con thermocompression/fluxless TCB, dispensado y litografía (todo eso se reporta como 'Advanced Solutions'). En el FY2026 (cerrado el 3-oct-2026) facturó $1.183B, +81% interanual. Casi todo ese salto vino del rebote cíclico del core ball bonding: +162% interanual en el Q4, con utilización de la base instalada del 90% y 93% en China. Advanced Solutions, que es la parte que realmente toca el cuello de IA/HBM, fueron apenas $112.7M (~9.5% de las ventas, sin contar Project W), 

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: -574203000.0
- **acciones**: 52882698.0
- **caja**: 574203000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 120.5369, 'base': 65.2612, 'bear': 30.5582}, 'e_v': 68.6692, 'precio': 65.63, 'retorno_esperado': 0.0152, 'perdida_bear': -0.5344, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $45.15; hoy $65.63 (retorno esperado 2%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1900000000.0
  - **multiplo_salida**: 2.8
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 330000000.0
  - **buyback_shares**: 2500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1350000000.0
  - **multiplo_salida**: 2.0
  - **anios**: 3
  - **prob**: 0.45
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 250000000.0
  - **buyback_shares**: 2000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 750000000.0
  - **multiplo_salida**: 1.5
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 100000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si el revenue del FY2027 (cierre ~oct-20
  - **afirmacion**: Si el revenue del FY2027 (cierre ~oct-2027, en el 10-K) queda por debajo de $900M, el upcycle se revirtió antes de que Advanced Solutions pueda compensar, y la tesis de earnings power sostenido muere.
  - **metrica**: revenue_fy2027
  - **operador**: <
  - **umbral**: 900000000.0
  - **fecha_limite**: 2027-11-30
  - **tipo**: DURO
  - **consecuencia**: SALIDA
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 45.1511
- **recorte**: 54.5118
- **salida**: 95.6861

### Factores de carga
- **cadena_semis**: 1.0
- **ai_datacenter_capex**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-11-22


### Negocio y posicion en el cuello
Kulicke & Soffa (KLIC) es el líder histórico en wire bonders (ball/wedge) y está tratando de entrar en advanced packaging con thermocompression/fluxless TCB, dispensado y litografía (todo eso se reporta como 'Advanced Solutions'). En el FY2026 (cerrado el 3-oct-2026) facturó $1.183B, +81% interanual. Casi todo ese salto vino del rebote cíclico del core ball bonding: +162% interanual en el Q4, con utilización de la base instalada del 90% y 93% en China. Advanced Solutions, que es la parte que realmente toca el cuello de IA/HBM, fueron apenas $112.7M (~9.5% de las ventas, sin contar Project W), aunque casi se duplicaron. Captura de valor: en wire bonding KLIC sí captura (es el líder con escala, aunque es un mercado maduro y cíclico, expuesto a OSATs chinos). En el cuello que importa (TCB para HBM/logic avanzada) KLIC es retador frente a ASMPT (0522.HK), Hanmi/Hanwha, y BESI por la vía de hybrid bonding, que podría saltearse el TCB. O sea que el crecimiento del sector de packaging de IA NO equivale a crecimiento que capture KLIC. Hoy la acción es sobre todo una apuesta al ciclo de semis/assembly, con una opción chica en advanced packaging. El balance es fuerte: caja $329M + inversiones de corto plazo $188M, sin deuda financiera conocida y con EV de ~$2.32B (1.96x ventas).


### Valuacion que exige el precio
Market cap de $2.89B y EV de ~$2.32B (caja+STI $517M, sin deuda): eso es 1.96x las ventas del FY26 y ~11x el EBIT del FY26 ($212M). El run-rate del Q4 es más exigente para el bear: net income de ~$290M anualizado implica ~10x P/E. El precio NO exige crecimiento. Exige que el earnings power a través del ciclo se mantenga en ~$1.0-1.2B de revenue con ~15% de margen operativo (EBIT ~$150-180M → EV/EBIT ~13-15x). Lo que el precio descuenta es una reversión cíclica: KLIC ya hizo $1.5B en FY21-22 y cayó a ~$650-750M en FY23-25. El FCF yield es bajo (1.7%) por el armado de capital de trabajo; la tesis necesita que ese capital se convierta en caja.


### Conviccion: 0.4


### Caja neta terminal: 650000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: c1
  - **contenido**: Revenue del Q4 FY2026 (cerrado el 3-oct-2026): $410.3M; net income $73.2M; EPS diluido GAAP $1.37.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: The Company reported fourth quarter net revenue of $410.3 million, net income of $73.2 million, representing EPS of $1.37 per fully diluted share
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 410.3
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: c2
  - **contenido**: Revenue del FY2026: $1,182.9M, +81% interanual (FY2025: $654.1M).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: Fiscal 2026 net revenue: $1,182.9 million
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1182.936
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: c3
  - **contenido**: Operating income del FY2026: $211.8M (XBRL del 10-K).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: operating income FY2026 211,803 (thousands)
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 211.803
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: c4
  - **contenido**: Caja y equivalentes de $329.0M al cierre del FY2026 (más $188M en inversiones de corto plazo).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: cash and cash equivalents 329,026 (thousands)
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 329.026
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: c5
  - **contenido**: El cash from operations del FY2026 fue de solo $71.9M frente a $211.8M de operating income: el capital de trabajo (inventario $237.5M) absorbió caja.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: net cash provided by operating activities 71,915 (thousands)
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 71.915
  - **escala**: M
  - **periodo**: FY
- [5]:
  - **claim_id**: c6
  - **contenido**: Revenue del Q1 FY2026: $199.6M. El ramp intra-año fue $199.6M → $242.6M → $330.4M → $410.3M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/56978/000005697826000010/ex991liveq12026.htm
  - **cited_text**: The Company reported first quarter net revenue of $199.6 million, net income of $16.8 million
  - **source_date**: 2026-02-04
  - **known_at**: 2026-02-04
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 199.6
  - **escala**: M
  - **periodo**: Q
- [6]:
  - **claim_id**: c7
  - **contenido**: Advanced Solutions facturó $112.7M en el FY2026 sin Project W, contra $57.6M en el FY2025. Es la pata del cuello de IA y representa <10% de las ventas.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/19/kulicke-and-soffa-klic-q4-2026-earnings-call-transcript/
  - **cited_text**: $112.7 million for fiscal 2026, excluding Project W, nearly doubling from $57.6 million in fiscal 2025
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 112.7
  - **escala**: M
  - **periodo**: FY
- [7]:
  - **claim_id**: c8
  - **contenido**: El core ball bonding creció 162% interanual en el Q4. Es el driver principal del salto y es de naturaleza cíclica.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-kulicke-and-soffa-tops-q4-2026-estimates-shares-rise-93CH-5039091
  - **cited_text**: Core ball-bonding sales rose 162% from a year earlier, while wedge sales increased about 65% sequentially.
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 162.0
  - **escala**: 
  - **periodo**: Q
- [8]:
  - **claim_id**: c9
  - **contenido**: Utilización del 90% en la base instalada de ball bonding que trackea la empresa, y 93% en China. Es señal de ciclo alto.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/19/kulicke-and-soffa-klic-q4-2026-earnings-call-transcript/
  - **cited_text**: 90% across the tracked ball-bonding installed base, with utilization in China reaching a healthy 93%
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: 90.0
  - **escala**: 
  - **periodo**: Q
- [9]:
  - **claim_id**: c10
  - **contenido**: El adjusted FCF del Q4 fue de $14.6M, muy por debajo del net income ($73.2M). Gross margin: 48.4% en el FY y 47.8% en el Q4.
  - **tipo**: hecho
  - **source_url**: https://www.quantisnow.com/insight/kulicke-soffa-reports-fourth-quarter-2026-results-6798892
  - **cited_text**: adjusted free cash flow was $14.6 million, well below net income
  - **source_date**: 2026-11-18
  - **known_at**: 2026-11-18
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 14.6
  - **escala**: M
  - **periodo**: Q
- [10]:
  - **claim_id**: c11
  - **contenido**: El Q4 superó el consenso ($1.52 vs $1.42 de EPS; $410.3M vs $364.4M de revenue), pero la acción cayó ~8.65% el día del reporte.
  - **tipo**: hecho
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/19/kulicke-and-soffa-klic-q4-2026-earnings-call-transcript/
  - **cited_text**: (KLIC -8.65%) reported significant growth in revenue and profitability
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: c12
  - **contenido**: En el Q1 FY2027 la empresa empezó a fabricar sistemas de Advanced Solutions en su nuevo piso productivo de Singapur.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: initiated Advanced Solutions system manufacturing within its newly completed Singapore production floor during the fiscal first quarter 2027
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [12]:
  - **claim_id**: c13
  - **contenido**: Hay 52.88M de acciones en circulación (dilución interanual de ~1%); la empresa recompró 0.2M acciones por $10.4M en el FY2026.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000056978/000005697826000038/ex991liveq42026.htm
  - **cited_text**: shares outstanding 52,882,698
  - **source_date**: 2026-11-19
  - **known_at**: 2026-11-19
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 52882698.0
  - **escala**: 
  - **periodo**: instant

### tesis_claims_soporte
- c1
- c2
- c3
- c4

### bull
- **tesis**: El upcycle de assembly (ball bonding con 90% de utilización) tiene más recorrido y Advanced Solutions (fluxless TCB, la nueva planta de Singapur) se duplica de nuevo hasta >$250M, sumando exposición secular a IA/HBM y suavizando el ciclo. Con el revenue del FY29 en ~$1.9B y ~25% de margen operativo, el mercado re-ratea a KLIC de 'wire bonder cíclico' a 'equipo de advanced packaging', con un balance neto de caja y recompras.
- **supuestos**:
  - El revenue del FY29 llega a ~$1.9B (CAGR de ~17% desde FY26; ~+16% sobre el run-rate del Q4 de $1.64B)
  - Advanced Solutions supera los $250M y gana cualificaciones de TCB en HBM/logic frente a ASMPT/Hanmi
  - Margen operativo terminal de ~25% (cerca del pico de FY21-22)
  - EV/ventas de salida 2.8x, coherente con equipos de packaging con 25% de margen y crecimiento de dos dígitos
  - El capital de trabajo se convierte en caja: FCF acumulado de ~$700M
- **contraste_con_calculadoras**: El precio actual (1.96x EV/ventas) no requiere este escenario; el bull exige un re-rating Y ventas sostenidas en el pico cíclico. Ancla: gr_sales_20_3y (~22%). El bull pide ~17% de CAGR a 3 años, por debajo del umbral de 20%, así que le asigno P=0.25.
- **evidencia**: []

### bear
- **tesis**: El FY26 es un pico cíclico clásico: el rebote del ball bonding vino del restocking de los OSATs chinos y de la recuperación de memoria/general semis, con 93% de utilización en China. Igual que en FY22→FY23, el revenue se puede cortar a la mitad. Advanced Solutions sigue siendo marginal frente a ASMPT/Hanmi en TCB, y el hybrid bonding (BESI/AMAT) se come el nodo avanzado. Además la caja no acompaña: el FCF del Q4 fue de $14.6M contra $73.2M de net income, y el inventario está inflado. La reacción de -8.65% a un beat sugiere guidance o visibilidad débiles.
- **supuestos**:
  - El revenue del FY29 vuelve a ~$750M, el rango de FY23-25
  - Margen operativo de trough de ~5-8%
  - EV/ventas de 1.5x en el trough
  - FCF acumulado de solo ~$100M; los dividendos (~$43M/año) consumen caja
  - Advanced Solutions no pasa de ~$150M
- **contraste_con_calculadoras**: Con $750M de revenue a 1.5x más ~$470M de caja neta terminal, el equity vale ~$1.6B, ~45% por debajo de hoy. La caja neta (~$517M, ~18% del market cap) limita el downside frente a un pre-revenue, pero no lo evita: el EV actual ya descuenta un earnings power intermedio, no el de trough.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del Q1 FY2027 y guidance del Q2: ¿se sostiene el revenue >$350M o empieza la reversión?
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: Primeros envíos y órdenes de fluxless TCB desde el nuevo piso de Singapur (Advanced Solutions)
  - **fecha_esperada**: 2027-05-06
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Cualificación/orden de TCB por parte de un fabricante de HBM o una foundry (contraparte de primer nivel)
  - **fecha_esperada**: 2027-09-30
  - **tipo**: contrato
- [3]:
  - **descripcion**: Resultados del FY2027 (conversión de capital de trabajo, revenue anual)
  - **fecha_esperada**: 2027-11-18
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: No pude verificar el guidance del Q1 FY2027 ni el recorrido del precio en los últimos 6 meses (me quedé sin búsquedas). La acción cayó ~8.65% después de un beat, posiblemente por el guidance. Si hubo un movimiento >30% en 6 meses, queda sin explicar.
    - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/19/kulicke-and-soffa-klic-q4-2026-earnings-call-transcript/
    - **source_date**: 2026-11-19
    - **verification**: media_report
- [1]:
  - **tipo**: calidad_de_ganancias_capital_de_trabajo
  - **severidad**: media
  - **cita**:
    - **claim**: Adjusted FCF del Q4 de $14.6M vs net income de $73.2M; CFO del FY de $71.9M vs EBIT de $211.8M. El inventario ($237.5M) y las cuentas por cobrar absorben caja.
    - **source_url**: https://www.quantisnow.com/insight/kulicke-soffa-reports-fourth-quarter-2026-results-6798892
    - **source_date**: 2026-11-18
    - **verification**: media_report
- [2]:
  - **tipo**: ciclicidad_pico
  - **severidad**: alta
  - **cita**:
    - **claim**: El crecimiento lo explica sobre todo el core ball bonding (+162% interanual), con 93% de utilización en China. Es una señal típica de pico de ciclo, no del cuello de IA.
    - **source_url**: https://www.investing.com/news/transcripts/earnings-call-transcript-kulicke-and-soffa-tops-q4-2026-estimates-shares-rise-93CH-5039091
    - **source_date**: 2026-11-19
    - **verification**: media_report
- [3]:
  - **tipo**: narrativa_vs_captura
  - **severidad**: media
  - **cita**:
    - **claim**: Advanced Solutions (la exposición real al packaging de IA) es solo $112.7M, ~9.5% de las ventas.
    - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/19/kulicke-and-soffa-klic-q4-2026-earnings-call-transcript/
    - **source_date**: 2026-11-19
    - **verification**: company_statement

### falsador
- **afirmacion**: Si el revenue del FY2027 (cierre ~oct-2027, en el 10-K) queda por debajo de $900M, el upcycle se revirtió antes de que Advanced Solutions pueda compensar, y la tesis de earnings power sostenido muere.
- **fecha_limite**: 2027-11-30
- **que_lo_mataria**: Revenue del FY2027 < $900M en el XBRL del 10-K (una caída >24% desde $1.183B), o, como señal adelantada, dos trimestres seguidos con revenue < $225M.
- **id**: None
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Ventas globales de equipos de assembly & packaging, 2027 vs 2026
  - **umbral**: caída > 15% interanual
  - **comparador**: Ventas de equipos de A&P de 2026 (la misma serie de SEMI)
  - **fuente_medicion**: Reporte SEMI de ventas de equipos de semiconductores (WWSEMS / pronóstico anual de fin de año), segmento assembly & packaging
  - **accion_si_dispara**: Recortar 50% y revisar la tesis; si coincide con revenue del FY27 < $900M, salir
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_fy2027
- **operador**: <
- **umbral**: 900000000.0
- **tipo**: DURO
- **consecuencia**: SALIDA

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Que Advanced Solutions escale con la producción de fluxless TCB en el nuevo piso de Singapur y supere ~$200M anualizados con al menos un cliente de HBM/foundry de primer nivel, mientras el core sostiene revenue trimestral >$300M.
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Haría a KLIC menos cíclico y permitiría un re-rating de wire bonder (~1.5-2x ventas) a equipo de advanced packaging (2.5-3x), con margen operativo cerca del 25%.
- **independent_evidence**: Débil. El beat del Q4 contra el consenso es externo, pero no hay órdenes de TCB de terceros identificadas. El dato de AS ($112.7M) es de la empresa. Los líderes en TCB para HBM son otros (ASMPT, Hanmi).
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Totalmente financiado: caja+STI de ~$517M, sin deuda, FCF positivo. El hito no requiere capital externo.
- **stress_funding_gap**: Ninguno. Incluso en un trough tipo FY23-25 KLIC fue rentable o cerca del breakeven, y la caja cubre años de dividendos.
- **subsequent_capital_need**: Bajo: capex de ~$20-30M/año. El riesgo no es de financiamiento sino de ciclo.
- **dilution_exposure**: Mínima: ~1% anual por SBC, compensada parcialmente con recompras. No hay convertibles, warrants ni preferidas.
- **price_implied_requirements**: EV de $2.32B = ~13-15x un EBIT through-cycle de $150-180M. Exige mantener ~$1.0-1.2B de ventas con ~15% de margen operativo, es decir, NO caer al trough de ~$700M. No exige el CAGR ≥20% a 3 años (tasa base ~22%). El riesgo está en la reversión de un pico cíclico.
- **dependencia_politica_publica**: Baja en subsidios. Sí hay exposición material a controles de exportación y aranceles EE.UU.-China: la base instalada y los clientes OSAT son mayoritariamente chinos.
- **critical_unverified_assumption**: Que el rebote del ball bonding refleje demanda de uso final (memoria/IA/autos) y no un restocking de OSATs chinos, y que el capital de trabajo se convierta en caja.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde, el balance aguanta sin dilución (caja neta y dividendo). Pero en el medio probablemente llega un downcycle del core que comprime el múltiplo y las ganancias, y el retorno se mueve hacia el bear durante 2-3 años. Se pierde costo de oportunidad, no capital terminal.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1900000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.8
  - **margen_terminal_pct**: 25.0
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 330000000.0
  - **buyback_shares**: 2500000.0
  - **dilucion_sbc**: 0.03
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1350000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 2.0
  - **margen_terminal_pct**: 17.0
  - **anios**: 3
  - **prob**: 0.45
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 400000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 250000000.0
  - **buyback_shares**: 2000000.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 750000000.0
  - **tipo_metrica**: revenue
  - **multiplo_salida**: 1.5
  - **margen_terminal_pct**: 6.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 100000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 150000000.0
  - **buyback_shares**: 500000.0
  - **dilucion_sbc**: 0.03

### factores_carga
- [0]:
  - **factor**: cadena_semis
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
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
  - **motivo**: procedencia trazable (company_statement)
- [1]:
  - **claim_id**: c2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.183e+09 ≈ 1.183e+09)
- [2]:
  - **claim_id**: c3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.118e+08 ≈ 2.118e+08)
- [3]:
  - **claim_id**: c4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.29e+08 ≈ 3.29e+08)
- [4]:
  - **claim_id**: c5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.192e+07 ≈ 7.192e+07)
- [5]:
  - **claim_id**: c6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [10]:
  - **claim_id**: c11
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [11]:
  - **claim_id**: c12
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (company_statement)
- [12]:
  - **claim_id**: c13
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.288e+07 ≈ 5.288e+07)

### Flags de supervivencia


### Motivos / notas
- central c1: fuente NO primaria (company_statement) — no es un hecho verificado
- tracción declarada 3/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea