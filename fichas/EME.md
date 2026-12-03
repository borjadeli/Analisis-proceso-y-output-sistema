# EME — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** Construcción y EPC de datacenters · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-10-29 · **Visto hasta:** None


## Tesis (resumen de la ficha)

DELTA 2026-12-02 (3ª pasada): no hay hechos nuevos verificados. La herramienta de búsqueda volvió a llegar a su límite antes de devolver resultados, así que no pude revisar 8-K ni noticias de noviembre-diciembre 2026. Es la segunda pasada seguida con esta brecha (red flag brecha_informativa). El último filing periódico sigue siendo el 10-Q/8-K del Q3 2026 (2026-10-29), con 34 días de antigüedad, por debajo del umbral de 120. El precio está prácticamente igual: $687,0 contra $691,2 de referencia (−0,6%). La tesis se conserva.

EMCOR es el mayor contratista especializado eléctrico/mecánico (MEP)

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.03
- **deuda_neta**: -774752000.0
- **acciones**: 43782004.0
- **caja**: 774752000.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 1689.8279, 'base': 1051.7356, 'bear': 346.2161}, 'e_v': 1034.8788, 'precio': 701.065, 'retorno_esperado': 0.1023, 'perdida_bear': -0.5062, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $657.68; hoy $701.07 (retorno esperado 10%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 4200000000.0
  - **multiplo_salida**: 15.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 7000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 4500000000.0
  - **buyback_shares**: 5000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 3000000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 5800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 3800000000.0
  - **buyback_shares**: 4500000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1350000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2500000000.0
  - **buyback_shares**: 4000000.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si en el 10-Q del Q2 2027 el RPO cae por
  - **afirmacion**: Si en el 10-Q del Q2 2027 el RPO cae por debajo de $15,0B (−19% vs $18,57B de sep-2026), se rompe la tesis de crecimiento sostenido por el cuello MEP/datacenter: la demanda no se repone y el g sostenible cae debajo del exigido.
  - **metrica**: rpo
  - **operador**: <
  - **umbral**: 15000000000.0
  - **fecha_limite**: 2027-08-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 657.6842
- **recorte**: 760.6668
- **salida**: 1242.074

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **politica_industrial_us**: 0.5
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
DELTA 2026-12-02 (3ª pasada): no hay hechos nuevos verificados. La herramienta de búsqueda volvió a llegar a su límite antes de devolver resultados, así que no pude revisar 8-K ni noticias de noviembre-diciembre 2026. Es la segunda pasada seguida con esta brecha (red flag brecha_informativa). El último filing periódico sigue siendo el 10-Q/8-K del Q3 2026 (2026-10-29), con 34 días de antigüedad, por debajo del umbral de 120. El precio está prácticamente igual: $687,0 contra $691,2 de referencia (−0,6%). La tesis se conserva.

EMCOR es el mayor contratista especializado eléctrico/mecánico (MEP) de EE.UU.: potencia, enfriamiento y fire/life-safety para datacenters, semis/manufactura, healthcare e institucional, más un segmento recurrente de building services.

Captura valor en el cuello de construcción de datacenters por la escasez de mano de obra calificada sindicalizada, su escala, la prefabricación y las relaciones con GCs y hyperscalers. El cuello es CAPACIDAD DE EJECUCIÓN, no tecnología: es real pero no propietario. FIX, IESC, STRL, MYR, Rosendin y privados compiten por el mismo trabajo, y el hyperscaler tiene poder de compra.

La captura llega vía margen operativo de ~10% (contra 5-7% histórico), no vía renta monopólica. Riesgo estructural: que el cuello se libere y el margen revierta a la media. Diferenciales: diversificación (~47% del RPO en datacenters), cero deuda financiera y recompras (−2,2% de acciones en 12 meses).


### Valuacion que exige el precio
Market cap de $30,08B y EV de $29,30B.

Múltiplos:
- Sobre el revenue de FY2025: 1,73x EV/revenue.
- Forward, con la guía 2026 (~$20,8B de revenue, EBITDA ~$2,3B): ~1,4x EV/revenue y ~12,7x EV/EBITDA.
- FCF yield: 4,3%.

Con un costo de capital de ~9%, el precio exige ~5% de crecimiento perpetuo del owner-FCF, o ~8% CAGR de revenue a 2030 con margen EBITDA ~10,5% y salida a 13x para rendir ~10% anual.

No exige el boom de IA. Sí exige que el margen récord de ~10% no revierta a 5-7%. El RPO (1,09x revenue) da ~12-15 meses de visibilidad.


### Conviccion: 0.5


### Caja neta terminal: 1800000000.0 · Dilucion esperada %: 0.03


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: RPO de $18,57B al 30-sep-2026 (Q3 2026 10-Q).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-Q
  - **cited_text**: Remaining performance obligations 18,572,631 (thousands)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: rpo
  - **valor_num**: 18572631000.0
  - **escala**: 
  - **periodo**: instant
- [1]:
  - **claim_id**: C2
  - **contenido**: Revenue FY2025 de $16,99B (+16,6% vs FY2024 $14,57B).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-K
  - **cited_text**: Revenues 16,986,422 (thousands)
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 16986422000.0
  - **escala**: 
  - **periodo**: FY
- [2]:
  - **claim_id**: C3
  - **contenido**: Ingreso operativo FY2025 de $1,71B (margen ~10,1%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-K
  - **cited_text**: Operating income 1,713,418 (thousands)
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 1713418000.0
  - **escala**: 
  - **periodo**: FY
- [3]:
  - **claim_id**: C4
  - **contenido**: Revenue Q3 2026 de $5,54B e ingreso operativo de $546M (margen ~9,8%).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-Q
  - **cited_text**: Revenues 5,541,520; Operating income 545,792 (thousands)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 5541520000.0
  - **escala**: 
  - **periodo**: Q
- [4]:
  - **claim_id**: C5
  - **contenido**: Caja de $775M y sin deuda financiera de largo plazo.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-Q
  - **cited_text**: Cash and cash equivalents 774,752 (thousands)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 774752000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Acciones en circulación de 43,78M contra 44,77M un año antes (−2,2% por recompras).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-Q
  - **cited_text**: 43,782,004 shares outstanding
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 43782004.0
  - **escala**: 
  - **periodo**: instant
- [6]:
  - **claim_id**: C7
  - **contenido**: Flujo operativo FY2025 de $1,30B.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-K
  - **cited_text**: Net cash provided by operating activities 1,302,063 (thousands)
  - **source_date**: 2026-02-26
  - **known_at**: 2026-02-26
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash_used_ops
  - **valor_num**: 1302063000.0
  - **escala**: 
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: ~47% del RPO corresponde a datacenters/network and communications (sector de mercado según disclosure de la empresa).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=8-K
  - **cited_text**: Remaining performance obligations by market sector (network and communications)
  - **source_date**: 2026-10-29
  - **known_at**: 2026-10-29
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: No pude verificar hechos posteriores al 2026-10-29: la búsqueda web no estuvo disponible (límite de la herramienta).
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634
  - **cited_text**: n/a — búsqueda no disponible
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
  - **materiality**: secundaria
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
- **tesis**: El cuello de mano de obra MEP calificada persiste hasta 2030. Datacenters (potencia y enfriamiento líquido, con más contenido MEP por MW), reshoring de semis/manufactura y healthcare sostienen crecimiento orgánico de dos dígitos bajos. EME mantiene un margen operativo de 10,5-11%, recompra ~2% anual y hace M&A tuck-in con balance limpio.
- **supuestos**:
  - Revenue ~$27B en 2030 (~12% CAGR desde la guía 2026)
  - Margen EBITDA ~15,5%, lo que da EBITDA ~$4,2B
  - Múltiplo de salida 15x EBITDA (compounder de calidad)
  - Recompras ~2% anual
- **contraste_con_calculadoras**: Contra el ~5% de g que exige el precio, el bull implica un g del owner-FCF de ~10-12%. La expansión de margen sostenida 5 años tiene una tasa base de ~20%, y el bull exige mantener un margen ya en pico, no ampliarlo mucho: P(bull) 0,25 es consistente.
- **evidencia**: []

### bear
- **tesis**: EME es un contratista cíclico que cotiza sobre márgenes pico. El capex de IA de los hyperscalers se digiere en 2027-28. La competencia (FIX, IESC, STRL, privados) y el poder de compra del cliente comprimen precios. Los contratos de precio fijo en megaproyectos generan sobrecostos, y el impairment del Q3 2026 sugiere que las adquisiciones rinden menos de lo pagado. El margen revierte a ~7-8%, el revenue se estanca y el múltiplo vuelve a ~9x EBITDA.
- **supuestos**:
  - Revenue ~$17-18B en 2030 (estancamiento)
  - Margen EBITDA ~7,5%, lo que da EBITDA ~$1,35B
  - Múltiplo de salida 9x
  - Las recompras continúan con menor FCF
- **contraste_con_calculadoras**: El bear implica un EV de ~$12B más la caja acumulada, ~−50% de downside. Con este FCF yield el precio no descuenta reversión del margen. No hay riesgo de quiebra (sin deuda): la pérdida es de múltiplo y margen, no de solvencia.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados Q4/FY2026 y guía 2027 (RPO, margen)
  - **fecha_esperada**: 2027-02-26
  - **tipo**: earnings
- [1]:
  - **descripcion**: 10-Q Q1 2027: tendencia del RPO de datacenters
  - **fecha_esperada**: 2027-04-30
  - **tipo**: earnings
- [2]:
  - **descripcion**: Guías de capex 2027 de los hyperscalers (enero-febrero)
  - **fecha_esperada**: 2027-02-15
  - **tipo**: otro

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Segunda pasada consecutiva sin acceso a búsqueda web: no se verificaron 8-K ni noticias posteriores al 10-Q del 2026-10-29
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634
    - **source_date**: 2026-12-02
    - **verification**: hypothesis
- [1]:
  - **tipo**: impairment
  - **severidad**: media
  - **cita**:
    - **claim**: Impairment reconocido en Q3 2026: señal de retornos de adquisiciones por debajo de lo pagado
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-Q
    - **source_date**: 2026-10-29
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: margen_pico
  - **severidad**: media
  - **cita**:
    - **claim**: Margen operativo ~10% contra 5-7% histórico pre-2023
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000105634&type=10-K
    - **source_date**: 2026-02-26
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si en el 10-Q del Q2 2027 el RPO cae por debajo de $15,0B (−19% vs $18,57B de sep-2026), se rompe la tesis de crecimiento sostenido por el cuello MEP/datacenter: la demanda no se repone y el g sostenible cae debajo del exigido.
- **fecha_limite**: 2027-08-15
- **que_lo_mataria**: RPO < $15,0B en el 10-Q de jun-2027
- **id**: F-EME-RPO-2027
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: RPO (backlog contratado por clientes terceros)
  - **umbral**: < $15,0B
  - **comparador**: RPO de $18,57B a sep-2026 y tendencia del RPO de FIX/IESC en el mismo período
  - **fuente_medicion**: XBRL RevenueRemainingPerformanceObligation en el 10-Q de EME en SEC EDGAR
  - **accion_si_dispara**: Despertar al PM; revisar g_sost y recortar posición 50% si la caída es específica de EME y no sectorial
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: rpo
- **operador**: <
- **umbral**: 15000000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía 2027 y RPO de FY2026 (febrero 2027): confirmar RPO ≥$18B y margen operativo ≥9,5%
- **months_to_inflection**: 3
- **fundamental_impact_if_successful**: Valida el g_sost de 8-10% y el margen de ~10% como nuevo piso, y sostiene el múltiplo de ~13x EBITDA
- **independent_evidence**: Guías de capex de los hyperscalers y RPO de pares (FIX, IESC); RPO récord de $18,57B en el filing SEC
- **traccion_0_4**: 4
- **milestone_funding_coverage**: Autofinanciada: FCF ~$1,3B/año, caja de $775M y cero deuda financiera
- **stress_funding_gap**: Ninguno: aun con margen del 7% sigue siendo FCF-positiva
- **subsequent_capital_need**: Ninguna; el capital de trabajo lo cubre el FCF
- **dilution_exposure**: Negativa (recompras de ~2%/año); SBC menor
- **price_implied_requirements**: ~5% de g perpetuo del owner-FCF, o ~8% CAGR de revenue a 2030 con margen sostenido. Retener un margen pico 4-5 años tiene una tasa base de ~20-25%, aunque el g exigido es moderado
- **dependencia_politica_publica**: Baja-media: reshoring de semis (CHIPS) e incentivos a manufactura; los datacenters son capex privado
- **critical_unverified_assumption**: Que el margen operativo de ~10% sea estructural (cuello de mano de obra) y no un pico cíclico
- **test_de_atraso**: Si todo sale bien pero dos años tarde, el costo es bajo: EME genera FCF y recompra durante la espera, así que el retorno cae a ~6-7% anual pero el capital no se pierde. El riesgo real es la reversión del margen, no la demora.
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 4200000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 15.0
  - **margen_terminal_pct**: 15.5
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 7000000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 4500000000.0
  - **buyback_shares**: 5000000.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 3000000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: 11.5
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 5800000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 3800000000.0
  - **buyback_shares**: 4500000.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 1350000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: 7.5
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 3500000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 0.0
  - **distributions**: 2500000000.0
  - **buyback_shares**: 4000000.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ai_datacenter_capex
  - **intensidad**: 1.0
- [1]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5
- [2]:
  - **factor**: costo_de_capital
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento sostenible del owner-FCF (g_sost) vs g exigido por el precio
- **metrica_obligatoria_bajo**: 0.04
- **metrica_obligatoria_alto**: 0.1
- **banda_inputs**:
  - **g_exigido**: 0.05
  - **g_sost_bajo**: 0.04
  - **g_sost_alto**: 0.1
- **precio_referencia**: 687.0
- **financing_gap**: None
- **permanent_loss_mechanism**: Reversión permanente del margen a 5-7% por liberación del cuello de mano de obra y digestión del capex de IA, con el múltiplo comprimido a ~9x EBITDA, combinada con recompras hechas a precios pico.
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
  - **motivo**: XBRL: coincide (1.857e+10 ≈ 1.857e+10)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.699e+10 ≈ 1.699e+10)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.713e+09 ≈ 1.713e+09)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.542e+09 ≈ 5.542e+09)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (7.748e+08 ≈ 7.748e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.378e+07 ≈ 4.378e+07)
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (1.302e+09 ≈ 1.302e+09)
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

### Flags de supervivencia


### Motivos / notas
- tracción declarada 4/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C8 sin procedencia
- no-central C9 sin procedencia
- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea