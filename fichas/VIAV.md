# VIAV — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-05 · **Visto hasta:** None


## Tesis (resumen de la ficha)

VIAVI vende equipos y software de test y medición para redes: Network & Service Enablement, que incluye lab/producción para óptica de data center y, desde la compra de Spirent, Ethernet de alta velocidad, seguridad y emulación de canal. También tiene Optical Security & Performance (filtros/recubrimientos ópticos) y ahora negocio de aeroespacial y defensa/PNT. El cuello es la certificación de transceptores y enlaces de 800G/1.6T para los clusters de IA. VIAVI captura valor por su base instalada en los fabricantes de transceptores y en los laboratorios de NEMs, y porque la compra de Spirent sacó

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.06
- **deuda_neta**: -134400000.0
- **acciones**: 245922122.0
- **caja**: 531800000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 65.1932, 'base': 33.9746, 'bear': 11.909}, 'e_v': 33.5986, 'precio': 33.94, 'retorno_esperado': -0.0034, 'perdida_bear': -0.6491, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $22.09; hoy $33.94 (retorno esperado -0%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 960000000.0
  - **multiplo_salida**: 16.0
  - **anios**: 3
  - **prob**: 0.2
  - **fcf_cumulative**: 1500000000.0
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
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 594000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 1000000000.0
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
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 252000000.0
  - **multiplo_salida**: 10.0
  - **anios**: 3
  - **prob**: 0.3
  - **fcf_cumulative**: 450000000.0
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
  - **id**: Si los ingresos de FY27 (cierre jun-2027
  - **afirmacion**: Si los ingresos de FY27 (cierre jun-2027, 10-K ~ago-2027) son menores a $1.750M, el run-rate de ~$1,9B del 1T FY27 fue el pico de un ciclo de compra adelantada y no la nueva base de mitad de ciclo. La tesis de la base cae.
  - **metrica**: revenue
  - **operador**: <
  - **umbral**: 1750000000.0
  - **fecha_limite**: 2027-08-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 22.0917
- **recorte**: 26.6717
- **salida**: 51.7525

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **ciclo_defensa**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
VIAVI vende equipos y software de test y medición para redes: Network & Service Enablement, que incluye lab/producción para óptica de data center y, desde la compra de Spirent, Ethernet de alta velocidad, seguridad y emulación de canal. También tiene Optical Security & Performance (filtros/recubrimientos ópticos) y ahora negocio de aeroespacial y defensa/PNT. El cuello es la certificación de transceptores y enlaces de 800G/1.6T para los clusters de IA. VIAVI captura valor por su base instalada en los fabricantes de transceptores y en los laboratorios de NEMs, y porque la compra de Spirent sacó a Keysight de Ethernet de alta velocidad en ese nicho, lo que reduce la competencia directa. Límites a la captura: (1) el test es una fracción chica del capex de óptica y se compra por adelantado en cada transición de velocidad, así que la demanda es cíclica (llega antes que el volumen y se digiere después); (2) Keysight sigue siendo un rival grande en óptica y capa física; (3) los clientes (hyperscalers, Coherent/InnoLight/Fabrinet) tienen poder de compra. Ojo: el crecimiento del sector no es todo capturable. El salto de +40% en FY26 y +56,9% interanual en el 1T FY27 mezcla crecimiento orgánico de IA con la consolidación inorgánica de Spirent (desde oct-2025).


### Valuacion que exige el precio
Market cap $8,41B, EV $8,28B: 5,45x las ventas de FY26 y ~4,4x el run-rate del 1T FY27 (~$1,88B). Contra el EBIT no-GAAP anualizado del 1T (~$545M, que ya incluye +110 pb por el reintegro arancelario), el EV es ~15x. El FCF yield trailing es 0,98% (pack); con el 1T anualizado sería ~4,4%. El precio exige que el margen no-GAAP de ~29% y los ingresos de ~$1,9B sean la base de mitad de ciclo, no el pico de una transición 800G→1.6T. En la práctica pide sostener ~15-20% de CAGR otros 3 años, cosa que según la tasa base gr_sales_20_3y logra solo ~22% de las empresas, sin la reversión típica del test & measurement después del ciclo de compras.


### Conviccion: 0.35


### Caja neta terminal: 1100000000.0 · Dilucion esperada %: 0.06


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos del 1T FY27 (cerrado el 3-oct-2026): $469,3M, +56,9% interanual
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026070170/viavq1fy278-kex991.htm
  - **cited_text**: Net revenue of $469.3 million, up $170.2 million or 56.9% year-over-year
  - **source_date**: 2026-11-04
  - **known_at**: 2026-11-04
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 469.3
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Margen operativo GAAP del 1T FY27 de 17,4% y no-GAAP de 29,0%
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: GAAP operating margin of 17.4%, up 1,490 bps year-over-year. Non-GAAP operating margin of 29.0%, up 1,270 bps
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 81.7
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Ingresos FY26 (cerrado jun-2026): $1.518,3M vs $1.084,3M en FY25 (+40%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: revenue FY2026 1,518.3 (XBRL companyfacts)
  - **source_date**: 2026-08-13
  - **known_at**: 2026-08-13
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 1518.3
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Spirent (Ethernet de alta velocidad, seguridad y emulación de canal) adquirida a Keysight el 16-oct-2025, financiada con un term loan senior garantizado de $600M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/912093/000091209325000153/viav-20250927.htm
  - **cited_text**: On October 16, 2025, the Company completed the acquisition of Spirent Communications plc's (Spirent) high-speed ethernet, network security and channel emulation testing business from Keysight
  - **source_date**: 2025-10-30
  - **known_at**: 2025-10-30
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja e inversiones de corto plazo de $535,3M al cierre del 1T FY27, contra $656,7M el trimestre anterior, pese a un flujo operativo de $104,7M (uso de caja no explicado: probable pago de deuda/convertibles o M&A)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: Total Cash and Short-term Investments -- $535.3 million, compared to $656.7 million at the end of the prior fiscal quarter
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 526.7
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Acciones en circulación: 245.922.122 al 31-oct-2026, vs 223,2M un año antes (+10,2%), consistente con conversión de notas 1,625% y/o emisión
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: Entity Common Stock, Shares Outstanding — as of 2026-10-31: 245,922,122 shares
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 245922122.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: El 10-Q del 1T FY27 todavía menciona 1.625% Senior Convertible Notes como instrumento de deuda
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: Stated interest rate — as of 2026-10-03, Debt Instrument: 1.625% Senior Convertible Notes
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La acción subió más de 400% en el año a junio de 2026, impulsada por el re-rating como proveedor de test para óptica de data centers de IA
  - **tipo**: estimacion
  - **source_url**: https://analysisofficial.substack.com/p/viavi-solutions-nasdaq-viav-from
  - **cited_text**: up more than 400% in a year as a quiet telecom test company turned into a supplier of the instruments that certify AI data-center optics
  - **source_date**: 2026-11-22
  - **known_at**: 2026-11-22
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: El margen operativo del trimestre incluyó un beneficio de 110 pb por un reintegro arancelario de $11M (no recurrente)
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/05/viavi-solutions-viav-q1-2027-earnings-call-transcript/
  - **cited_text**: 110 basis points, resulting from an $11 million tariff refund received during the quarter
  - **source_date**: 2026-11-05
  - **known_at**: 2026-11-05
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Inferencia: run-rate anualizado de ~$1,88B de ingresos y ~$545M de EBIT no-GAAP. EV ≈ $8,28B ≈ 15x EBIT no-GAAP del pico actual; el FCF owner de FY26 fue de apenas ~$83M (OCF $113,9M − capex $31,1M), mientras que el 1T FY27 solo generó ~$93M
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
  - **cited_text**: Net revenue of $469.3 million ... Non-GAAP operating margin of 29.0%
  - **source_date**: 2026-11-05
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 104.7
  - **escala**: M
  - **periodo**: Q

### tesis_claims_soporte
- C1
- C2
- C3
- C4

### bull
- **tesis**: El test óptico/Ethernet de alta velocidad es un cuello recurrente: cada transición de velocidad (800G→1.6T→3.2T, CPO) obliga a recomprar equipos de lab y producción. Con Spirent, VIAVI es la opción principal en Ethernet de alta velocidad fuera de Keysight. Si el capex de IA sigue y el apalancamiento operativo sostiene márgenes no-GAAP ≥30%, los ingresos llegan a ~$3B en FY29 y el EBITDA a ~$950M; el FCF limpia la deuda y el múltiplo se sostiene.
- **supuestos**:
  - CAGR de ventas ~25% FY26→FY29 (de $1,52B a ~$3,0B)
  - Margen EBITDA terminal de 32%
  - Múltiplo de salida de 16x EBITDA (comparables de T&M en crecimiento: KEYS en máximos de ciclo)
  - Sin pérdida de share frente a Keysight en óptica 1.6T
- **contraste_con_calculadoras**: El bull necesita 25% de CAGR por 3 años: tasa base gr_sales_20_3y ~22%, así que P(bull)=0,20 (por debajo de 2x el ancla). Con 16x sobre $960M de EBITDA más ~$1,6B de caja neta, el equity rondaría ~$17B, ~2x el precio actual en 3 años.
- **evidencia**: []

### bear
- **tesis**: El salto de 2025-26 es un ciclo de compra adelantada de test para la rampa 800G/1.6T más la consolidación de Spirent, no un cambio estructural. El test se compra antes que el volumen; cuando los fabricantes de transceptores terminan de equipar líneas, la demanda se digiere (como en 2001 y 2022-23 en T&M). El negocio legado (NSE telecom/field instruments, OSP) es maduro y cíclico. Si los ingresos vuelven a ~$1,4B y el margen EBITDA a ~18%, el múltiplo vuelve a ~10x y el equity vale menos de la mitad del precio.
- **supuestos**:
  - Los ingresos de FY29 vuelven a ~$1,4B (orgánico ex-IA más Spirent, con digestión del capex óptico)
  - Margen EBITDA de 18% (cercano a la historia de VIAV pre-IA)
  - Múltiplo de 10x EBITDA (mitad de ciclo de T&M)
  - Keysight y proveedores chinos ganan share en 1.6T/CPO
- **contraste_con_calculadoras**: El bear no requiere quiebra: el FCF sigue positivo y la deuda es manejable. La pérdida viene de la compresión de múltiplo y de ganancias desde el pico: ~$252M de EBITDA × 10x más ~$0,6B de caja neta ≈ $3,1B de equity, ~-60%. La asimetría está sesgada al downside si el 1T FY27 es el pico.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del 2T FY27 (trimestre de diciembre) y guía del 3T: confirmar el run-rate ≥$450M y el margen no-GAAP ≥27% sin el reintegro arancelario
  - **fecha_esperada**: 2027-02-05
  - **tipo**: earnings
- [1]:
  - **descripcion**: 10-K de FY27: ingresos anuales, desglose por segmento y orgánico vs Spirent, y estado de las notas convertibles y del term loan
  - **fecha_esperada**: 2027-08-20
  - **tipo**: earnings
- [2]:
  - **descripcion**: Rampa 1.6T/CPO en hyperscalers (OFC marzo 2027): demanda de test de producción
  - **fecha_esperada**: 2027-03-31
  - **tipo**: producto

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción subió >400% en el año a junio de 2026. No pude verificar la trayectoria de precio de los últimos 6 meses (de ~jun a dic-2026) ni explicar movimientos >30% en ese tramo, porque el límite de búsquedas impidió confirmarlo
    - **source_url**: https://analysisofficial.substack.com/p/viavi-solutions-nasdaq-viav-from
    - **source_date**: 2026-11-22
    - **verification**: media_report
- [1]:
  - **tipo**: estructura_capital_no_verificada
  - **severidad**: media
  - **cita**:
    - **claim**: El 10-Q menciona notas convertibles 1,625% todavía vigentes. Las acciones subieron +10,2% en 12 meses y la caja cayó ~$121M en el trimestre pese a un OCF de $105M; no verifiqué el nominal remanente, el precio de conversión, el capped call ni el saldo del term loan de $600M (el pack solo muestra $397,4M de deuda LP)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: calidad_crecimiento_inorganico
  - **severidad**: media
  - **cita**:
    - **claim**: El crecimiento de +56,9% incluye Spirent (consolidada desde oct-2025) y un reintegro arancelario de $11M en el margen; el crecimiento orgánico de IA no está aislado
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026070170/viavq1fy278-kex991.htm
    - **source_date**: 2026-11-04
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: brecha_gaap_nogaap
  - **severidad**: baja
  - **cita**:
    - **claim**: Margen operativo GAAP 17,4% vs no-GAAP 29,0%: ~1.160 pb de diferencia (amortización, SBC, costos de adquisición)
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0000912093/000162828026071076/viav-20261003.htm
    - **source_date**: 2026-11-05
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si los ingresos de FY27 (cierre jun-2027, 10-K ~ago-2027) son menores a $1.750M, el run-rate de ~$1,9B del 1T FY27 fue el pico de un ciclo de compra adelantada y no la nueva base de mitad de ciclo. La tesis de la base cae.
- **fecha_limite**: 2027-08-31
- **que_lo_mataria**: Ingresos FY27 < $1,75B (implica 2S FY27 < ~$800M, o sea una caída secuencial >15% desde el 1T), o un crecimiento de VIAVI inferior al del segmento de comunicaciones de Keysight
- **id**: F-VIAV-REV-FY27
- **vara_externa**:
  - **tipo**: competitivo
  - **metrica**: Crecimiento interanual de ingresos de VIAVI en FY27 vs crecimiento del Communications Solutions Group de Keysight en el mismo período
  - **umbral**: Ingresos FY27 de VIAVI < $1.750M, o crecimiento orgánico de VIAVI (ex-Spirent) inferior al de Keysight CSG
  - **comparador**: Keysight Technologies CSG (el mejor comparable en test óptico/Ethernet) y el propio run-rate del 1T FY27
  - **fuente_medicion**: 10-K de VIAVI FY27 (XBRL Revenues) y 10-Q/10-K de Keysight en sec.gov
  - **accion_si_dispara**: Despertar al PM: recortar 50% y reclasificar como cíclica en fase de digestión
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue
- **operador**: <
- **umbral**: 1750000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Confirmar que los ingresos se sostienen en ≥$450M por trimestre con margen no-GAAP ≥27% durante los resultados del 2T y 3T FY27, ya con Spirent en la base comparable (el crecimiento interanual pasa a ser orgánico desde el 2T FY27)
- **months_to_inflection**: 5
- **fundamental_impact_if_successful**: Validaría ~$1,9B de ingresos y ~$500M+ de EBIT como base, con FCF de ~$350-400M al año; el EV de $8,3B quedaría ~20x FCF, defendible pero no barato
- **independent_evidence**: Los ingresos y márgenes vienen de un filing de la SEC (no de declaraciones). El capex de IA de los hyperscalers sostiene la rampa 800G/1.6T. Keysight vendió Spirent HSE a VIAVI por exigencia regulatoria (es un activo de share real). No pude verificar datos independientes de share en test 1.6T.
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Totalmente cubierto: el negocio es generador de caja (OCF del 1T de $104,7M) y tiene $531,8M de liquidez; no requiere capital externo para el hito.
- **stress_funding_gap**: En una baja de ingresos del 30%, el FCF sigue ~positivo. El riesgo es el refinanciamiento/vencimiento de las convertibles 1,625% y del term loan, que no verifiqué; pero la caja de ~$530M cubre la deuda de LP del pack ($397M).
- **subsequent_capital_need**: Ninguno estructural; la dilución proviene de SBC (~2%/año) y de conversiones de convertibles (+10% en 12 meses, a verificar).
- **dilution_exposure**: Media: +10,18% de acciones en 12 meses (pack), probablemente por conversión de notas in-the-money; dilución SBC baseline de ~2%/año.
- **price_implied_requirements**: El precio exige que el run-rate pico del 1T FY27 (~$1,9B de ventas, ~29% de margen no-GAAP) sea la base de mitad de ciclo y que siga creciendo ~15-20% CAGR por 3 años. La tasa base gr_sales_20_3y da ~22%, y en T&M domina la reversión post-ciclo (margin_expand_5y ~20%).
- **dependencia_politica_publica**: Baja. Algo de exposición a aranceles (el reintegro de $11M muestra sensibilidad) y a controles de exportación hacia China para clientes de transceptores; no depende de subsidios.
- **critical_unverified_assumption**: Que la demanda de test óptico/Ethernet para IA sea recurrente por cada transición de velocidad (1.6T, 3.2T, CPO) y no un adelanto de compra de una sola vez; además, cuánto del +57% es orgánico vs Spirent.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (digestión en 2027-28 antes de la ola 3.2T/CPO), el negocio sobrevive sin problemas porque es generador de caja, pero la acción probablemente revierte hacia el valor de mitad de ciclo ($19-32/acción) y se queda ahí mientras dura el valle. Es pérdida de costo de oportunidad y potencialmente -30/-45% mark-to-market, no pérdida de capital por insolvencia.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 960000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 16.0
  - **margen_terminal_pct**: 32.0
  - **anios**: 3
  - **prob**: 0.2
  - **ancla_tasa_base**: gr_sales_20_3y
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 594000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 27.0
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 252000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 10.0
  - **margen_terminal_pct**: 18.0
  - **anios**: 3
  - **prob**: 0.3
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 450000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.06

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: ciclo_defensa
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: valor_por_accion_mitad_de_ciclo (owner-earnings normalizados × múltiplo de mitad de ciclo + caja neta)
- **metrica_obligatoria_bajo**: 19.0
- **metrica_obligatoria_alto**: 32.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 19.0
  - **valor_mitad_ciclo_alto**: 32.0
- **precio_referencia**: 34.21
- **financing_gap**: None
- **permanent_loss_mechanism**: Que se compren las ganancias de un pico de ciclo de test (adelanto de capex óptico para IA más Spirent) a 15x EBIT pico, y que luego la normalización de ingresos y márgenes comprima earnings y múltiplo a la vez, sin vuelta al precio de compra en el horizonte.
- **status**: COMPLETE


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
  - **motivo**: XBRL: coincide (4.693e+08 ≈ 4.693e+08)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (8.17e+07 ≈ 8.17e+07)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.518e+09 ≈ 1.518e+09)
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
  - **motivo**: XBRL: coincide (5.267e+08 ≈ 5.267e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.459e+08 ≈ 2.459e+08)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.047e+08 ≈ 1.047e+08)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'gr_sales_20_3y' no verificada contra la fuente — informa, no gatea