# EXE — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Gas natural (producción y midstream) · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-10-27 · **Visto hasta:** None


## Tesis (resumen de la ficha)

Esta es una actualización delta. Las búsquedas web nuevas fallaron por el límite de uso de la herramienta, así que no se verificó ningún evento posterior al 10-Q del 3T26 (presentado el 2026-10-27). El análisis previo sigue en pie y está anclado al data pack. Expand Energy (ex Chesapeake + Southwestern) es el mayor productor de gas de EE.UU.: según el dossier previo, ~7,5 Bcfe/d en el 3T26, 92% gas, en Haynesville y Appalachia. Desde la compra de Twin Eagle (cierre 16-sep-2026) también comercializa gas. El cuello es la oferta de gas para el GNL de la Costa del Golfo y para la generación eléctr

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 4250000000.0
- **acciones**: 230957348.0
- **caja**: 382000000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 239.7822, 'base': 125.8226, 'bear': 54.6584}, 'e_v': 136.5214, 'precio': 86.15, 'retorno_esperado': 0.1659, 'perdida_bear': -0.3655, 'horizonte': 3, 'exige_el_precio': 'rendir 15% a 3a pide ≤ $89.77; hoy $86.15 (retorno esperado 17%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **multiplo_salida**: 6.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 9000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 5000000000.0
  - **buyback_shares**: 31000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 5300000000.0
  - **multiplo_salida**: 5.5
  - **anios**: 3
  - **prob**: 0.5
  - **fcf_cumulative**: 5500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 15500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3800000000.0
  - **multiplo_salida**: 4.5
  - **anios**: 3
  - **prob**: 0.25
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1600000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: None

### Falsadores (ficha)
- [0]:
  - **id**: Si el resultado operativo de FY2027 (10-
  - **afirmacion**: Si el resultado operativo de FY2027 (10-K, ~feb-2028) es < USD 1.500M, el EBITDA de mitad de ciclo es menor al supuesto y la tesis de que el precio descuenta el piso del ciclo cae.
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 1500000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 89.7651
- **recorte**: 108.3751
- **salida**: 190.3468

### Factores de carga
- **precio_commodity**: 1.0
- **ai_datacenter_capex**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
Esta es una actualización delta. Las búsquedas web nuevas fallaron por el límite de uso de la herramienta, así que no se verificó ningún evento posterior al 10-Q del 3T26 (presentado el 2026-10-27). El análisis previo sigue en pie y está anclado al data pack. Expand Energy (ex Chesapeake + Southwestern) es el mayor productor de gas de EE.UU.: según el dossier previo, ~7,5 Bcfe/d en el 3T26, 92% gas, en Haynesville y Appalachia. Desde la compra de Twin Eagle (cierre 16-sep-2026) también comercializa gas. El cuello es la oferta de gas para el GNL de la Costa del Golfo y para la generación eléctrica de los data centers. Sobre la captura de valor, EXE es TOMADORA de precio: captura vía Henry Hub/basis y vía su costo de reposición. Gran parte de la demanda incremental se la quedan los exportadores de GNL, el midstream con contratos firmes y los generadores. La oferta marginal (Haynesville de EQT y privados, más el gas asociado del Permian) puede tapar el cuello. El crecimiento del sector no se traduce en crecimiento capturable salvo por precio. La ventaja propia es Haynesville cerca del Golfo, la escala y una deuda neta de ~USD 4,5B (~1x EBITDAX).


### Valuacion que exige el precio
A USD 88,15 (market cap de USD 20,4B, EV de ≈ USD 24,6B) el precio NO exige crecimiento. Exige sostener un EBITDAX de mitad de ciclo de ~USD 4,5-5B (Henry Hub ~USD 3,5-4) y un FCF de ~USD 1,8B. El FCF yield es 9% sobre el FCF de FY25. Con salida a 5-5,5x, el retorno sale de FCF + dividendo + recompras (~8-10%/año). La P(bull) implícita es baja: el mercado descuenta la sobreoferta de 2027. Los números del pack son casi idénticos a los del dossier previo, así que la lectura no cambia.


### Conviccion: 0.45


### Caja neta terminal: -3000000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Resultado operativo FY2025 de USD 2.471M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-K
  - **cited_text**: Operating income (loss) 2,471
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 2471.0
  - **escala**: M
  - **periodo**: FY
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue FY2025 de USD 12.124M (incluye marketing)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-K
  - **cited_text**: Total revenues and other 12,124
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 12124.0
  - **escala**: M
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Cash de operaciones FY2025 de USD 4.575M, con capex de USD 2.736M → FCF ≈ USD 1,84B
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-K
  - **cited_text**: Net cash provided by operating activities 4,575
  - **source_date**: 2026-02-18
  - **known_at**: 2026-02-18
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 4575.0
  - **escala**: M
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Resultado operativo del 3T26 de USD 640M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-Q
  - **cited_text**: Operating income (loss) 640
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 640.0
  - **escala**: M
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: Revenue del 3T26 de USD 3.286M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-Q
  - **cited_text**: Total revenues and other 3,286
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3286.0
  - **escala**: M
  - **periodo**: Q
- [5]:
  - **claim_id**: C6
  - **contenido**: Deuda de largo plazo de USD 4.632M y caja de USD 118M al 30-sep-2026
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-Q
  - **cited_text**: Long-term debt, net 4,632
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 118.0
  - **escala**: M
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: Acciones en circulación: 230,96M (vs 238,17M hace un año) → recompras netas de ~3%
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-Q
  - **cited_text**: 230,957,348 shares of common stock outstanding
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 230957348.0
  - **escala**: 
  - **periodo**: instant
- [7]:
  - **claim_id**: C8
  - **contenido**: Producción de ~7,54 Bcfe/d en el 3T26 (92% gas); la gerencia espera sobreoferta de gas al menos hasta 1S27 y recorta actividad
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=8-K
  - **cited_text**: Net production averaged approximately 7.54 Bcfe per day
  - **source_date**: 2026-10-27
  - **known_at**: 2026-10-27
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: Cierre de la compra de Twin Eagle (comercialización de gas) el 16-sep-2026
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=8-K
  - **cited_text**: completed the acquisition of Twin Eagle
  - **source_date**: 2026-09-16
  - **known_at**: 2026-10-27
  - **materiality**: secundaria
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: Al precio de USD 88,15 el EV es ≈ USD 24,6B (2,0x revenue, ~5x el EBITDAX anualizado del 3T26) y el FCF yield es 9%
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=10-Q
  - **cited_text**: data pack: enterprise_value 24.6B; fcf_yield 9.03%
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: central
  - **verification**: analyst_prior
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C3
- C4

### bull
- **tesis**: Los trenes de GNL del Golfo (2026-2028) más la generación para data centers ajustan el mercado en 2028. Haynesville captura una prima de basis y Twin Eagle suma margen de comercialización. Con ~7,5 Bcfe/d, cada USD 1/MMBtu suma ~USD 2,5B de EBITDA. Las recompras cerca de mínimos acrecientan el valor por acción.
- **supuestos**:
  - Henry Hub promedio ≥ USD 4,25 en 2028
  - EBITDAX de USD 7,5B en el año 3
  - Múltiplo de salida 6,5x (similar a pares gaseros en un ciclo alto)
  - FCF acumulado de USD 9B a 3 años, del que ~USD 3,4B va a recompras
- **contraste_con_calculadoras**: EV de 24,6B contra EV de salida de ~48,8B: el bull exige ~1,5x de EBITDA sobre el nivel actual, apoyado en precio, no en volumen. El precio no lo descuenta (P implícita < 0,25).
- **evidencia**: []

### bear
- **tesis**: El cuello no existe o lo tapa la oferta. La productividad de Haynesville y el gas asociado del Permian cubren el GNL y los data centers, y Henry Hub queda en USD 2,5-3,2 por años. Vencen las coberturas, Twin Eagle agrega riesgo de trading y la asignación de capital queda sin dueño claro. EXE es tomadora de precio sin moat.
- **supuestos**:
  - Henry Hub de USD 2,5-3,0 en 2027-2028
  - EBITDAX de USD 3,8B
  - Múltiplo de 4,5x
  - FCF acumulado de USD 1,5B que apenas cubre el dividendo base; sin recompras
- **contraste_con_calculadoras**: EV de salida ~17,1B menos deuda neta ~4,5B ≈ USD 12,6B de equity (~USD 55/acción) contra 88 hoy: ~-35%. Pérdida acotada, pero no trivial.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados del 4T26 / 10-K FY2026 y guía 2027 (rigs, volumen, capex)
  - **fecha_esperada**: 2027-02-20
  - **tipo**: earnings
- [1]:
  - **descripcion**: Puesta en marcha de nuevos trenes de GNL en el Golfo (Plaquemines fase 2, Golden Pass, Corpus Christi etapa 3)
  - **fecha_esperada**: 2027-06-30
  - **tipo**: capacidad
- [2]:
  - **descripcion**: Primer año completo de Twin Eagle consolidado: margen de marketing
  - **fecha_esperada**: 2027-10-31
  - **tipo**: earnings

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Las búsquedas web de esta actualización fallaron (límite de herramienta). No se verificaron noticias del 27-oct al 2-dic-2026 (CEO definitivo, guía 2027, gas) ni la evolución del precio a 6 meses. El pack marca flag_balance_desactualizado=1.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: gobierno
  - **severidad**: media
  - **cita**:
    - **claim**: CEO interino según el dossier previo: la asignación de capital queda sin dueño definitivo
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=8-K
    - **source_date**: 2026-10-27
    - **verification**: analyst_prior
- [2]:
  - **tipo**: riesgo_trading
  - **severidad**: baja
  - **cita**:
    - **claim**: Twin Eagle suma exposición a comercialización/trading y engorda el revenue sin margen equivalente
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000895126&type=8-K
    - **source_date**: 2026-09-16
    - **verification**: company_statement

### falsador
- **afirmacion**: Si el resultado operativo de FY2027 (10-K, ~feb-2028) es < USD 1.500M, el EBITDA de mitad de ciclo es menor al supuesto y la tesis de que el precio descuenta el piso del ciclo cae.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Henry Hub sostenido < USD 3 y fin de las coberturas, que llevan el resultado operativo por debajo de USD 1,5B
- **id**: F-EXE-OPINC-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: Henry Hub spot promedio de 2027
  - **umbral**: < USD 3,00/MMBtu
  - **comparador**: Supuesto de mitad de ciclo de USD 3,5-4,0
  - **fuente_medicion**: EIA, serie Henry Hub Natural Gas Spot Price (RNGWHHD), promedio anual
  - **accion_si_dispara**: Despertar al PM: revisar el EBITDA de mitad de ciclo y recortar a la mitad
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 1500000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: comercial
- **next_value_inflection**: Demanda de gas para GNL del Golfo en 2027-2028 que lleve Henry Hub a ≥ USD 3,5 y sostenga el EBITDAX de mitad de ciclo
- **months_to_inflection**: 15
- **fundamental_impact_if_successful**: EBITDAX de USD 5-7,5B contra ~USD 4,9B anualizado; FCF de USD 2-3B/año
- **independent_evidence**: Trenes de GNL en construcción con FID tomada (EIA/FERC). La propia gerencia espera sobreoferta hasta 1S27 (evidencia en contra a corto plazo).
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciada: el FCF de FY25 fue ~USD 1,84B; no necesita capital externo para llegar al hito
- **stress_funding_gap**: Con Henry Hub en USD 2,5 el FCF se acerca a cero, pero la deuda de ~USD 4,6B es manejable; el ajuste se hace recortando recompras
- **subsequent_capital_need**: Ninguno material
- **dilution_exposure**: Negativa: recompras de ~3%/año; no hay convertibles materiales
- **price_implied_requirements**: EBITDAX ~USD 4,5-5B sostenido a ~5x; no exige CAGR. La tasa base de expansión de margen sostenida (20%) solo aplica al bull.
- **dependencia_politica_publica**: Baja-media: los permisos de exportación de GNL (DOE) pueden revertirse con un cambio político; no hay subsidios
- **critical_unverified_assumption**: Que la demanda de GNL + data centers supere al crecimiento de la oferta (Haynesville + gas asociado del Permian) y sostenga Henry Hub ≥ USD 3,5
- **test_de_atraso**: Si el ajuste llega en 2030 en vez de 2028, la empresa sigue generando FCF positivo a USD 3 y pagando dividendo: el costo de oportunidad es moderado (retorno ~5-7%/año), no una pérdida permanente
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 7500000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 6.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 9000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 2000000000.0
  - **distributions**: 5000000000.0
  - **buyback_shares**: 31000000.0
  - **dilucion_sbc**: None
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 5300000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 5.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 5500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 1500000000.0
  - **distributions**: 3000000000.0
  - **buyback_shares**: 15500000.0
  - **dilucion_sbc**: None
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 3800000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 4.5
  - **margen_terminal_pct**: None
  - **anios**: 3
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 1600000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: None

### factores_carga
- [0]:
  - **factor**: precio_commodity
  - **intensidad**: 1.0
- [1]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: ciclica
- **arquetipo_confirmado**: ciclica
- **override_razon**: None
- **metrica_obligatoria_nombre**: owner_FCF_normalizado_mitad_ciclo_USD
- **metrica_obligatoria_bajo**: 1500000000.0
- **metrica_obligatoria_alto**: 2300000000.0
- **banda_inputs**:
  - **valor_mitad_ciclo_bajo**: 78.0
  - **valor_mitad_ciclo_alto**: 110.0
- **precio_referencia**: 88.15
- **financing_gap**: None
- **permanent_loss_mechanism**: Henry Hub estructuralmente < USD 3 por exceso de oferta (gas asociado y productividad de Haynesville), que reduce el valor de las reservas mientras se sigue pagando dividendo y recomprando a precios de ciclo alto.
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
  - **motivo**: XBRL: coincide (2.471e+09 ≈ 2.471e+09)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.212e+10 ≈ 1.212e+10)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.575e+09 ≈ 4.575e+09)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.4e+08 ≈ 6.4e+08)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.286e+09 ≈ 3.286e+09)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.18e+08 ≈ 1.18e+08)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (2.31e+08 ≈ 2.31e+08)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [9]:
  - **claim_id**: C10
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C8 sin procedencia
- no-central C9 sin procedencia
- no-central C10 sin procedencia
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea