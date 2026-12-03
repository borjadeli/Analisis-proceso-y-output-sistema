# NXE — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-03-04 · **Visto hasta:** None


## Tesis (resumen de la ficha)

NexGen Energy (NXE) es una desarrolladora de un solo activo: Rook I (Arrow), un yacimiento de uranio de alta ley en la cuenca Athabasca (Saskatchewan), 100% propio. Tiene licencia federal de construcción de la CNSC (emitida 4/5-mar-2026, vence 2036; NO autoriza operar) y empezó la construcción licenciada el 8-jun-2026. El capex de preproducción se estima en C$2.200M (eran C$1.300M en 2021). Posición en el cuello: si llega a nameplate (~25-30 Mlb/año según el plan de la empresa, a confirmar en el filing técnico), sería una de las minas de U3O8 más grandes del mundo y de costo bajo por la ley de

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.15
- **deuda_neta**: -215088003.37
- **acciones**: 659960072.0
- **caja**: 576176438.74
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 26.6134, 'base': 10.4411, 'bear': 1.7371}, 'e_v': 8.9002, 'precio': 7.631, 'retorno_esperado': 0.0312, 'perdida_bear': -0.7724, 'horizonte': 5, 'exige_el_precio': 'rendir 15% a 5a pide ≤ $4.42; hoy $7.63 (retorno esperado 3%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2000000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 5
  - **prob**: 0.12
  - **fcf_cumulative**: -300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 800000000.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1100000000.0
  - **multiplo_salida**: 7.0
  - **anios**: 5
  - **prob**: 0.48
  - **fcf_cumulative**: -700000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 40000000.0
  - **new_debt**: 900000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **multiplo_salida**: 5.0
  - **anios**: 5
  - **prob**: 0.4
  - **fcf_cumulative**: -1600000000.0
  - **new_equity_proceeds**: 1000000000.0
  - **new_equity_shares**: 250000000.0
  - **new_debt**: 500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.03

### Falsadores (ficha)
- [0]:
  - **id**: Si en el reporte del Q2 2027 (publicado 
  - **afirmacion**: Si en el reporte del Q2 2027 (publicado a más tardar el 2027-08-31) la liquidez cae debajo de US$300M y no hay un paquete de deuda senior comprometido ≥US$700M, el camino financiado a producción se rompe y se cae la tesis de que la ejecución no requiere dilución masiva.
  - **metrica**: liquidez
  - **operador**: <
  - **umbral**: 300000000.0
  - **fecha_limite**: 2027-08-31
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 4.425
- **recorte**: 6.0573
- **salida**: 18.1126

### Factores de carga
- **demanda_nuclear**: 1.0
- **precio_commodity**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
NexGen Energy (NXE) es una desarrolladora de un solo activo: Rook I (Arrow), un yacimiento de uranio de alta ley en la cuenca Athabasca (Saskatchewan), 100% propio. Tiene licencia federal de construcción de la CNSC (emitida 4/5-mar-2026, vence 2036; NO autoriza operar) y empezó la construcción licenciada el 8-jun-2026. El capex de preproducción se estima en C$2.200M (eran C$1.300M en 2021). Posición en el cuello: si llega a nameplate (~25-30 Mlb/año según el plan de la empresa, a confirmar en el filing técnico), sería una de las minas de U3O8 más grandes del mundo y de costo bajo por la ley del mineral. Captura de valor: el uranio es un commodity y lo fija el mercado. NXE captura renta por costo bajo y jurisdicción Tier-1 (estratégica para utilities occidentales que se alejan de Rusia/Kazajistán). No captura vía poder de precio. Riesgos competitivos: Cameco/Kazatomprom pueden reiniciar o expandir capacidad (McArthur, Inkai), Denison (Phoenix ISR) llega antes con capex menor, y una oferta nueva masiva (incluida la de la propia Rook I) puede bajar el precio de largo plazo. Si el precio de largo plazo vuelve a $60-70/lb, el cuello se libera por el lado de la oferta. Hoy no tiene ingresos. Es una apuesta de ejecución y financiamiento de un megaproyecto.


### Valuacion que exige el precio
El market cap es US$5,28B y el EV del pack US$5,07B. La empresa no tiene ingresos, así que el precio descuenta Rook I como si se construyera. A 7x EBITDA terminal y ~10% anual de costo de capital por 5 años, el EV actual exige ~US$1,1-1,2B de EBITDA en 2031 (antes de dilución adicional). Eso equivale a ~20-25 Mlb/año a ~US$80-90/lb con márgenes de 70%+, con primera producción ~2029-30 y la deuda/equity faltante (~US$1B+) cerrada sin destruir valor. Es casi exactamente nuestro escenario base: el precio no deja margen para atraso ni sobrecosto. La tasa base de Flyvbjerg para plantas de procesamiento de minerales en tiempo y presupuesto es ~15%, y el capex ya subió 69% desde 2021.


### Conviccion: 0.35


### Caja neta terminal: 100000000.0 · Dilucion esperada %: 0.15


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: La CNSC emitió el 4-mar-2026 la licencia para preparar el sitio y construir Rook I, válida hasta 31-mar-2036. No autoriza la operación, que requiere una audiencia y decisión futuras.
  - **tipo**: hecho
  - **source_url**: https://www.cnsc-ccsn.gc.ca/eng/uranium/mines-and-mills/rook-1/
  - **cited_text**: Licence issued: March 4, 2026 · Licence expires: March 31, 2036 … The licence does not authorize the operation of the facility.
  - **source_date**: 2026-03-05
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [1]:
  - **claim_id**: C2
  - **contenido**: NexGen anunció la aprobación de la Evaluación Ambiental y la emisión de la Licencia de Preparar Sitio y Construir para Rook I, 100% propio (6-K, Ex 99.1).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1698535/000106299326001312/exhibit99-1.htm
  - **cited_text**: NexGen Receives Final Federal Approval for the Rook I Uranium Project
  - **source_date**: 2026-03-05
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Según el MD&A del Q3 2026, la construcción en Rook I avanzó durante el trimestre, después de que la actividad licenciada empezara en junio de 2026.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1698535/000106299326005850/exhibit99-2.htm
  - **cited_text**: During the third quarter of 2026, NexGen continued to successfully advance the construction activities at the Rook I Project following the commencement of licensed activities in June 2026.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Al 30-sep-2026 la caja era C$567,2M, con capital de trabajo superavitario de C$248,4M (incluye las debentures convertibles) y déficit acumulado de C$795,8M. Las cifras están en CAD, mientras que la liquidez del pack figura en USD 576M: puede haber un mismatch de moneda en el pack.
  - **tipo**: hecho
  - **source_url**: https://www.marketscreener.com/news/nexgen-energy-q3-2026-financial-statements-ce785fd3d08bf225
  - **cited_text**: As at September 30, 2026, the Company had an accumulated deficit of $795,760, working capital surplus of $248,380 including the convertible debentures, and $567,172 of cash.
  - **source_date**: 2026-11-09
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: cash
  - **valor_num**: 567.172
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: Las debentures convertibles figuran a valor razonable de C$508,5M al 30-sep-2026 (C$586,2M a dic-2025), con ganancia MTM de C$25,6M en el trimestre.
  - **tipo**: hecho
  - **source_url**: https://www.marketscreener.com/news/nexgen-energy-q3-2026-financial-statements-ce785fd3d08bf225
  - **cited_text**: Convertible debentures · 9 · 508,521 · 586,214
  - **source_date**: 2026-11-09
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [5]:
  - **claim_id**: C6
  - **contenido**: La empresa estima el capex de preproducción de Rook I en C$2.200M, contra C$1.300M en 2021 (+69%).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sharecafe.com.au/2026/11/10/nexgen-energy-asx-nxg-narrows-loss-as-rook-i-construction-accelerates/
  - **cited_text**: Pre-production capital costs for the Rook I Project are now estimated at C$2.2 billion, an increase from C$1.3 billion in 2021
  - **source_date**: 2026-11-10
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Management dice que la liquidez alcanza para financiar operaciones hasta el fin del Q3 2027. Es decir, la caja comprometida NO cubre el capex total.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/10/nexgen-energy-nxe-q3-2026-earnings-call-transcript/
  - **cited_text**: providing sufficient liquidity to fund operations through the end of the third quarter of 2027
  - **source_date**: 2026-11-10
  - **known_at**: 2026-12-03
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La pérdida neta del Q3 2026 fue C$22,3M, contra C$129,2M en el Q3 2025. La mejora viene sobre todo del MTM de las convertibles, no de la operación.
  - **tipo**: hecho
  - **source_url**: https://finance.yahoo.com/markets/stocks/articles/nexgen-energy-tsx-nxe-looks-161315873.html
  - **cited_text**: third quarter 2026 results that showed a net loss of CA$22.27 million, compared with CA$129.22 million a year earlier
  - **source_date**: 2026-11-11
  - **known_at**: 2026-12-03
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: En octubre de 2026 se convirtieron 10,36M unidades de debentures convertibles, que bajaron de 33,65M a 23,30M según el Appendix 4A de ASX. Las acciones subieron de 660M (XBRL, mar-2026) a 688M (Yahoo).
  - **tipo**: hecho
  - **source_url**: https://kalkine.com.au/news/announcements/nexgen-energy-discloses-october-2026-cdi-and-securities-movement-including-104-million-convertible-debenture-conversion
  - **cited_text**: Convertible debentures (NXGAC) fell to 23,299,161 from 33,654,191
  - **source_date**: 2026-11-03
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 688.034761
  - **escala**: M
  - **periodo**: instant
- [9]:
  - **claim_id**: C10
  - **contenido**: En TSX el rango de 52 semanas es C$9,12-18,91 y el último cierre fue C$10,42 (27-nov-2026): la acción está ~45% debajo del máximo.
  - **tipo**: hecho
  - **source_url**: https://stockanalysis.com/quote/tsx/NXE/
  - **cited_text**: 52-Week Range · 9.12 - 18.91
  - **source_date**: 2026-11-27
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: search_summary
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: La empresa reporta el precio de largo plazo del uranio en US$99/lb, un máximo histórico sostenido en el trimestre.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/10/nexgen-energy-nxe-q3-2026-earnings-call-transcript/
  - **cited_text**: Uranium Long-Term Price -- USD 99 per pound, representing a historical high maintained during the quarter
  - **source_date**: 2026-11-10
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [11]:
  - **claim_id**: C12
  - **contenido**: El activo minero (PP&E) subió a C$979M al pasar Rook I de exploración/evaluación a construcción.
  - **tipo**: hecho
  - **source_url**: https://kalkine.com.au/news/energy/how-is-nexgen-energy-asxnxg-funding-its-rook-i-construction
  - **cited_text**: Mineral property, plant and equipment rose to C$979.0 million as Rook I moved from exploration and evaluation into construction.
  - **source_date**: 2026-11-10
  - **known_at**: 2026-12-03
  - **materiality**: secundaria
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

### bull
- **tesis**: Rook I se construye en ~C$2,2-2,5B, entra en producción en 2029-30 y llega a ~28 Mlb/año en 2031, con el precio de largo plazo ≥US$95/lb sostenido por el déficit estructural de oferta occidental y por los contratos de utilities que buscan jurisdicción segura. Con costos operativos de cuartil bajo, el EBITDA supera US$2B y la empresa se vuelve un activo estratégico: candidata a M&A por Cameco u otro major, o a un re-rating a múltiplos de productor de primer nivel. La caída de ~45% desde el máximo ofrece la entrada.
- **supuestos**:
  - Producción 2031 ~28 Mlb a US$100/lb → revenue ~US$2,8B, EBITDA ~US$2,0B (margen ~72%)
  - Financiamiento del resto del capex con deuda senior/ECA de ~US$0,8B sin equity adicional relevante
  - Sin sobrecosto >20% ni atraso >12 meses
  - Licencia de operación de la CNSC otorgada a tiempo (~2029)
  - Múltiplo de salida 9x EBITDA (productor Tier-1 en crecimiento)
- **contraste_con_calculadoras**: El bull vale ~US$18B de EV en 2031 contra US$5,07B hoy (~3x nominal antes de dilución). El precio solo exige el base. La P(bull) asignada (12%) está anclada a mega_proc_minerales (~15%) y queda por debajo de esa tasa porque además exige un precio del uranio alto sostenido.
- **evidencia**: []

### bear
- **tesis**: Rook I es un megaproyecto greenfield, subterráneo, en clima ártico y con una sola empresa de un solo activo detrás. El capex ya pasó de C$1,3B a C$2,2B, y la caja comprometida solo dura hasta el Q3 2027 (sin facility de deuda cerrada). Cuando el uranio salga de su máximo de US$99/lb (nueva oferta de Kazatomprom/Cameco, ralentización de los reinicios nucleares), los prestamistas van a exigir más equity. NXE tendrá que emitir con la acción ~45% debajo del máximo, con sobrecostos de 30-50% y atraso de 2+ años. El accionista actual queda muy diluido, y el valor terminal es apenas el del depósito vendido a un major a precio de liquidación.
- **supuestos**:
  - Sobrecosto ≥40% (capex ~C$3,1B) y primera producción ≥2031
  - Uranio de largo plazo US$65-70/lb → EBITDA 2031 ~US$0,4B en rampa
  - Necesidad de ~US$1,0B de equity a ~US$4/acción (≈250M acciones nuevas) + US$0,5B de deuda cara
  - Múltiplo 5x por riesgo de rampa y de mono-activo
  - La caída de ~45% sin explicación clara puede reflejar información (financiamiento, ingeniería) que el mercado ya descuenta
- **contraste_con_calculadoras**: El bear da un EV ~US$2B con ~940M acciones contra US$5,07B de EV hoy y 688M acciones: pérdida de ~60-70% por acción. El precio actual NO descuenta este escenario. La dilución 12m del pack (0%) está desactualizada: el conteo ya pasó de 660M a 688M por conversiones.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Cierre de un paquete de financiamiento senior (ECA/bancos/streaming) para el capex remanente
  - **fecha_esperada**: 2027-H1
  - **tipo**: financiamiento
- [1]:
  - **descripcion**: Resultados FY2026 (40-F) con actualización de capex y cronograma
  - **fecha_esperada**: 2027-03
  - **tipo**: earnings
- [2]:
  - **descripcion**: Nuevos contratos de offtake de largo plazo con utilities (volumen y precio piso/techo)
  - **fecha_esperada**: 2027
  - **tipo**: contrato
- [3]:
  - **descripcion**: Hitos de construcción: shaft sinking/congelamiento de terreno y avance de la planta de proceso
  - **fecha_esperada**: 2027-2028
  - **tipo**: capacidad
- [4]:
  - **descripcion**: Solicitud y audiencia de la CNSC para la licencia de operación
  - **fecha_esperada**: 2028-2029
  - **tipo**: regulatorio

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: alta
  - **cita**:
    - **claim**: La acción en TSX cayó de un máximo de C$18,91 a ~C$10,4 (-45%) en las últimas 52 semanas, con licencia obtenida y uranio en máximos (US$99/lb). No pude identificar con fuente el disparador (¿financiamiento, capex, rotación sectorial?).
    - **source_url**: https://stockanalysis.com/quote/tsx/NXE/
    - **source_date**: 2026-11-27
    - **verification**: search_summary
- [1]:
  - **tipo**: financing_gap
  - **severidad**: alta
  - **cita**:
    - **claim**: La liquidez solo alcanza hasta el Q3 2027, contra un capex de C$2,2B; el resto no está comprometido.
    - **source_url**: https://www.fool.com/earnings/call-transcripts/2026/11/10/nexgen-energy-nxe-q3-2026-earnings-call-transcript/
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [2]:
  - **tipo**: capex_escalation
  - **severidad**: media
  - **cita**:
    - **claim**: El capex pasó de C$1,3B (2021) a C$2,2B antes de iniciar la construcción plena.
    - **source_url**: https://www.sharecafe.com.au/2026/11/10/nexgen-energy-asx-nxg-narrows-loss-as-rook-i-construction-accelerates/
    - **source_date**: 2026-11-10
    - **verification**: media_report
- [3]:
  - **tipo**: dilucion_convertibles
  - **severidad**: media
  - **cita**:
    - **claim**: Las convertibles se están convirtiendo (10,4M unidades en oct-2026) y las acciones pasaron de 660M a 688M.
    - **source_url**: https://kalkine.com.au/news/announcements/nexgen-energy-discloses-october-2026-cdi-and-securities-movement-including-104-million-convertible-debenture-conversion
    - **source_date**: 2026-11-03
    - **verification**: media_report
- [4]:
  - **tipo**: licencia_parcial
  - **severidad**: baja
  - **cita**:
    - **claim**: La licencia de la CNSC no autoriza operar; operar requiere otra audiencia y decisión.
    - **source_url**: https://www.cnsc-ccsn.gc.ca/eng/uranium/mines-and-mills/rook-1/
    - **source_date**: 2026-03-05
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si en el reporte del Q2 2027 (publicado a más tardar el 2027-08-31) la liquidez cae debajo de US$300M y no hay un paquete de deuda senior comprometido ≥US$700M, el camino financiado a producción se rompe y se cae la tesis de que la ejecución no requiere dilución masiva.
- **fecha_limite**: 2027-08-31
- **que_lo_mataria**: Liquidez < US$300M sin facility comprometida: obliga a una emisión grande de equity con la acción deprimida, o a frenar la construcción.
- **id**: F-NXE-FUND-2027
- **vara_externa**:
  - **tipo**: hito_tercero
  - **metrica**: Monto de deuda senior/ECA comprometida (firmada) para Rook I
  - **umbral**: >= US$700M firmados
  - **comparador**: Capex remanente (~C$1,2-1,5B) menos la caja disponible; benchmark: el financiamiento de proyectos comparables (p.ej. la deuda de proyecto que obtienen desarrolladores Tier-1 en Canadá vía EDC/bancos)
  - **fuente_medicion**: 6-K/40-F en SEC EDGAR (CIK 1698535) y SEDAR+: anuncio de la facility firmada por los prestamistas, más la liquidez del balance del Q2 2027
  - **accion_si_dispara**: Despertar al PM: recorte del 50% y revisión del puente con dilución del escenario bear
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: liquidez
- **operador**: <
- **umbral**: 300000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Cierre de un paquete de financiamiento senior comprometido que cubra el capex remanente (con capex y cronograma reconfirmados)
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: Saca de la mesa la dilución masiva y convierte el proyecto en un camino financiado a producción ~2029-30. El valor pasa de opción a NPV descontado de un activo de ~25+ Mlb/año.
- **independent_evidence**: La licencia de construcción de la CNSC (regulador, mar-2026) es evidencia externa sólida. El precio de largo plazo del uranio en máximos (US$99/lb) apoya la financiabilidad. No hay todavía un term sheet de prestamistas verificable.
- **traccion_0_4**: 2
- **milestone_funding_coverage**: Parcial: la caja de C$567M (sep-2026) alcanza según la empresa hasta el Q3 2027. Cubre el hito de financiamiento (~9 meses), pero no la construcción.
- **stress_funding_gap**: Con sobrecosto de 40% (capex ~C$3,1B) el gap sube a ~US$1,5-1,8B, que tendría que cubrirse con equity/stream a precios deprimidos.
- **subsequent_capital_need**: ~US$1,0-1,2B adicionales (deuda + algo de equity/stream) hasta primera producción, más capital de trabajo durante la rampa.
- **dilution_exposure**: Alta: convertibles en conversión activa (660M→688M acciones), más probable equity para completar el financiamiento. En el bear se suman ~250M acciones.
- **price_implied_requirements**: A US$5,07B de EV, el precio exige ~US$1,1-1,2B de EBITDA en 2031 (20-25 Mlb a US$80-90/lb), con construcción casi en tiempo y presupuesto (tasa base mega_proc_minerales ~15%).
- **dependencia_politica_publica**: Moderada: el financiamiento probablemente dependa de ECAs (EDC/US EXIM) y de la política nuclear occidental. La licencia federal ya está obligada (emitida). La licencia de operación es futura.
- **critical_unverified_assumption**: Que el capex remanente se pueda financiar mayoritariamente con deuda a un costo razonable, sin una emisión de equity grande y sin sobrecosto mayor a ~25%.
- **test_de_atraso**: Si todo sale bien pero dos años más tarde (producción ~2031-32): dos años más de carry sin ingresos, costos de financiamiento capitalizados y más conversiones/emisiones. A los múltiplos actuales, el retorno anualizado cae a un dígito bajo y la tesis se vuelve dependiente de que el uranio siga >US$90/lb en 2032. Atrasarse no destruye el activo, pero sí la mayor parte del retorno del precio actual.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 2000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 72.0
  - **anios**: 5
  - **prob**: 0.12
  - **ancla_tasa_base**: mega_proc_minerales
  - **fcf_cumulative**: -300000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 800000000.0
  - **debt_repaid**: 200000000.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.02
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 1100000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 7.0
  - **margen_terminal_pct**: 65.0
  - **anios**: 5
  - **prob**: 0.48
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -700000000.0
  - **new_equity_proceeds**: 300000000.0
  - **new_equity_shares**: 40000000.0
  - **new_debt**: 900000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.0
  - **margen_terminal_pct**: 45.0
  - **anios**: 5
  - **prob**: 0.4
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1600000000.0
  - **new_equity_proceeds**: 1000000000.0
  - **new_equity_shares**: 250000000.0
  - **new_debt**: 500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.03

### factores_carga
- [0]:
  - **factor**: demanda_nuclear
  - **intensidad**: 1.0
- [1]:
  - **factor**: precio_commodity
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: pre_revenue
- **arquetipo_confirmado**: pre_revenue
- **override_razon**: None
- **metrica_obligatoria_nombre**: p_exito_rook_i_en_presupuesto_y_financiado (probabilidad de primera producción ≤2030 con sobrecosto <25% y sin dilución >20%)
- **metrica_obligatoria_bajo**: 0.4
- **metrica_obligatoria_alto**: 0.55
- **banda_inputs**:
  - **p_implicita_alto**: 0.55
  - **p_razonada_bajo**: 0.4
- **precio_referencia**: 7.675
- **financing_gap**: 1100000000.0
- **permanent_loss_mechanism**: Un sobrecosto/atraso grande con el uranio a la baja obliga a financiar el capex remanente con equity a precios deprimidos (o vía stream/royalty caro), y la dilución transfiere el valor del depósito a los nuevos financiadores.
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
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: sin DataPoint de referencia en el pack
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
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
  - **motivo**: procedencia trazable (media_o_busqueda)
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: True
  - **numeros_ok**: False
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: difiere: claim 6.88e+08 vs XBRL 6.6e+08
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
  - **motivo**: procedencia trazable (media_o_busqueda)

### Flags de supervivencia


### Motivos / notas
- central C1: fuente NO primaria (media_o_busqueda) — no es un hecho verificado
- central C4: fuente NO primaria (media_o_busqueda) — no es un hecho verificado
- no-central C9 contradice XBRL: difiere: claim 6.88e+08 vs XBRL 6.6e+08
- calibración bull (D3): ancla 'mega_proc_minerales' no verificada contra la fuente — informa, no gatea