# CIFR — ficha + dossier + verificacion

**Estado:** VIGENTE · **Nivel:** BANCA · **Clase D4:** satelite · **Cuello:** Mineros de bitcoin reconvertidos a HPC/IA (power + sitios) · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-02 · **Conocido hasta:** 2026-11-02 · **Visto hasta:** None


## Tesis (resumen de la ficha)

DELTA 2026-12-02. Verificación externa muy limitada: la búsqueda llegó al límite de uso después de una sola consulta. El único hecho nuevo es una nota de H.C. Wainwright del 2026-11-02 que menciona una caída de ~60% de la acción desde septiembre de 2026. Mantiene Buy y precio objetivo de $20; no se usa como ancla. No pude identificar la causa de la caída con fuente primaria; quedó registrada como brecha_informativa. El último filing es el 10-Q del 3T26 (2026-11-02, 30 días): la evidencia central está dentro del umbral de 120 días.

Negocio, sin cambios:
- Cipher Digital (ex Cipher Mining) pasa

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.3
- **deuda_neta**: 4621100002.0
- **acciones**: 456365113.0
- **caja**: 826073998.0
- **bajo_caja**: False
- **datos_conflicted**: False
- **puente**: {'valor_accion': {'bull': 22.7697, 'base': 5.895, 'bear': 0.0}, 'e_v': 6.363, 'precio': 7.345, 'retorno_esperado': -0.0352, 'perdida_bear': -1.0, 'horizonte': 4, 'exige_el_precio': 'rendir 15% a 4a pide ≤ $3.64; hoy $7.34 (retorno esperado -4%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1400000000.0
  - **multiplo_salida**: 14.0
  - **anios**: 4
  - **prob**: 0.15
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 800000000.0
  - **new_equity_shares**: 80000000.0
  - **new_debt**: 2500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 750000000.0
  - **multiplo_salida**: 12.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 70000000.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **multiplo_salida**: 9.0
  - **anios**: 4
  - **prob**: 0.35
  - **fcf_cumulative**: -1200000000.0
  - **new_equity_proceeds**: 600000000.0
  - **new_equity_shares**: 150000000.0
  - **new_debt**: 600000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.05

### Falsadores (ficha)
- [0]:
  - **id**: Si Barber Lake y Black Pearl rampean seg
  - **afirmacion**: Si Barber Lake y Black Pearl rampean según lo contratado, el ingreso trimestral del 3T27 (10-Q) supera $120M. Por debajo de ese nivel, la conversión de la cartera en renta está fallando o demorada y, con más de $5B de deuda, el equity queda en riesgo.
  - **metrica**: revenue_q
  - **operador**: <
  - **umbral**: 120000000.0
  - **fecha_limite**: 2027-11-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 3.638
- **recorte**: 4.677
- **salida**: 16.7364

### Factores de carga
- **ai_datacenter_capex**: 1.0
- **costo_de_capital**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-02


### Negocio y posicion en el cuello
DELTA 2026-12-02. Verificación externa muy limitada: la búsqueda llegó al límite de uso después de una sola consulta. El único hecho nuevo es una nota de H.C. Wainwright del 2026-11-02 que menciona una caída de ~60% de la acción desde septiembre de 2026. Mantiene Buy y precio objetivo de $20; no se usa como ancla. No pude identificar la causa de la caída con fuente primaria; quedó registrada como brecha_informativa. El último filing es el 10-Q del 3T26 (2026-11-02, 30 días): la evidencia central está dentro del umbral de 120 días.

Negocio, sin cambios:
- Cipher Digital (ex Cipher Mining) pasa de minero de BTC a dueño y desarrollador de campus HPC/IA arrendados a ~20 años.
- Le queda un solo sitio de minería, Odessa.
- Tiene 3 campus HPC contratados, ~700 MW brutos y ~$16,6B de ingresos contratados, según la empresa: Barber Lake con Fluidstack (respaldo de Google, ~$9,1B tras la enmienda) y Black Pearl con AWS.

Cuello y captura de valor:
- El cuello es la energía ya conectada en Texas. Cipher cobra una renta de constructor de ~15% de rendimiento sobre costo y no captura el margen del cómputo.
- El poder de negociación lo tiene el inquilino: en el 3T Cipher aceptó compartir sobrecostos (de ~$10,4M a ~$13M por MW de TI) a cambio de 10 años más de plazo.
- Compite con IREN, WULF, HUT, CORZ y GLXY por los mismos inquilinos, y los hyperscalers pueden resolver el cuello por su cuenta (self-build o generación behind-the-meter).

La opcionalidad está en el pipeline no contratado: Colcus (1 GW, Batch 0 condicional) y generación propia a gas.


### Valuacion que exige el precio
Sin cambio material: el precio quedó en $7,04 (vs $7,035 previo).

Valuación:
- EV de $7,83B (cap $3,21B + deuda $5,45B − caja $0,66B). El EV/ventas de 35x no informa porque el ingreso es de minería.
- Los $16,6B contratados en ~19 años dan ~$0,87B por año. Con margen de ~82%, el EBITDA queda en ~$0,72B: el EV equivale a ~10,9x el EBITDA de 2029-30.
- Con deuda neta terminal base de ~$7B (capex restante más sobrecostos), 12x sobre $0,75B da un EV de ~$9B y un equity de ~$2B, por debajo de la capitalización actual.

Conclusión: el precio exige que los 700 MW se entreguen casi en plazo y presupuesto (la tasa base de megaproyectos on-time/on-budget es ~8%) y, además, al menos un contrato adicional del pipeline (Colcus o generación propia). Cobertura del EV por flujos contratados con respaldo IG (VP al 8%): ~0,6-0,85x.


### Conviccion: 0.25


### Caja neta terminal: -7000000000.0 · Dilucion esperada %: 0.3


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Ingresos del 3T26 de $26,7M, todavía casi todos de minería; la renta HPC aún no está en régimen.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: Revenue (3 months) 26,701 (thousands)
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 26.701
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: Pérdida operativa del 3T26 de -$71,9M.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: Operating loss (71,915) (thousands)
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: -71.915
  - **escala**: M
  - **periodo**: Q
- [2]:
  - **claim_id**: C3
  - **contenido**: Caja de $656M al cierre del 3T26.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: Cash and cash equivalents 656,009 (thousands)
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: cash
  - **valor_num**: 656.009
  - **escala**: M
  - **periodo**: instant
- [3]:
  - **claim_id**: C4
  - **contenido**: Deuda de largo plazo de $5,45B, ~8,3x la caja.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: Long-term debt 5,447,174 (thousands)
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: long_term_debt
  - **valor_num**: 5447.174
  - **escala**: M
  - **periodo**: instant
- [4]:
  - **claim_id**: C5
  - **contenido**: 456,4M de acciones en circulación (+15,5% en 12 meses) y 203,8M de acciones potenciales antidilutivas (convertibles, warrants, equity awards).
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: 456,365,113 shares outstanding; antidilutive securities 203,756,356
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: shares_outstanding
  - **valor_num**: 456.365113
  - **escala**: M
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Según la empresa, tiene ~700 MW brutos contratados en 3 campus HPC, con ~$16,6B de ingresos contratados a ~20 años (AWS en Black Pearl; Fluidstack/Google en Barber Lake, ~$9,1B tras la enmienda).
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=8-K
  - **cited_text**: contracted revenue of approximately $16.6 billion (dossier previo; no re-verificado en este delta)
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Enmienda de Barber Lake: el costo sube de ~$10,4M a ~$13M por MW de TI, compartido con el inquilino, a cambio de una extensión de plazo de 10 años.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: dossier previo (3T26); no re-verificado en este delta
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [7]:
  - **claim_id**: C8
  - **contenido**: La acción cayó ~60% desde septiembre de 2026. H.C. Wainwright mantiene Buy con PT $20, citando la demanda de los inquilinos y el respaldo financiero. La causa de la caída no está documentada en la fuente.
  - **tipo**: hecho
  - **source_url**: https://www.gurufocus.com/news/9162860/hc-wainwright-sees-buying-opportunity-in-cipher-mining-cifr-after-60-share-decline
  - **cited_text**: Despite the 60% drop since September, the firm maintains a Buy rating
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: soporte
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [8]:
  - **claim_id**: C9
  - **contenido**: EV de ~$7,83B (cap $3,21B + deuda $5,45B − caja $0,66B) frente a un EBITDA estabilizado contratado estimado en ~$0,72B/año (2029-30): ~10,9x.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
  - **cited_text**: cálculo propio sobre data pack y C6
  - **source_date**: 2026-12-02
  - **known_at**: 2026-12-02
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
- C4
- C5

### bull
- **tesis**: Los contratos de ~20 años con AWS y con Fluidstack (respaldado por Google) convierten a Cipher en un arrendador de cómputo tipo utility. Al energizar salas entre el 4T26 y 2027, el ingreso pasa de ~$27M a más de $200M trimestrales en 2028. El pipeline de Texas (Colcus y generación propia a gas) suma arrendamientos al ~15% de rendimiento sobre costo. La caída de ~60% desde septiembre deja la acción valuada como un minero endeudado, no como un arrendador con contraparte IG.
- **supuestos**:
  - Barber Lake y Black Pearl energizan sin más de 2 trimestres de atraso.
  - Google sigue respaldando a Fluidstack.
  - Al menos 300 MW adicionales contratados antes de 2028 a ~15% de rendimiento sobre costo.
  - Refinanciación a tasas de ~7% o menos.
- **contraste_con_calculadoras**: Bull: EBITDA de $1,4B × 14x = EV de ~$19,6B menos ~$9B de deuda neta, alrededor de ~$10B de equity con ~650M de acciones. Exige el 8% on-time/on-budget de la tasa base más un contrato nuevo de 1 GW. La P(bull) de 0,15 está anclada en mega_ontime_onbudget (~8%), por debajo de 2x.
- **evidencia**: []

### bear
- **tesis**: Cipher es un constructor apalancado que asume el riesgo de obra sin capturar el valor del cuello:
- Ya absorbió un sobrecosto de ~25% y extendió el plazo a favor del inquilino.
- Tiene $5,45B de deuda contra $0,66B de caja.
- Pierde ~$72M por trimestre en lo operativo.
- La dilución fue de 15,5% en 12 meses y hay 204M de acciones potenciales.
La caída de ~60% puede estar descontando un enfriamiento del capex de IA o del crédito para neoclouds. Si Fluidstack (sin grado de inversión propio) renegocia o se demora, la estructura de capital se come el equity. Un rendimiento de ~15% sobre un costo inflado apenas supera el costo de la deuda después de impuestos y mantenimiento.
- **supuestos**:
  - Fluidstack renegocia, se demora o el backstop de Google se aplica parcialmente.
  - Sin contratos nuevos en el pipeline.
  - Equity emitido a precios bajos para cubrir la brecha de capex.
  - Exit de 9x sobre ~$0,4B de EBITDA.
- **contraste_con_calculadoras**: Bear: EBITDA de $0,4B × 9x = EV de $3,6B, contra deuda neta de más de $6B: el equity vale ~0. Coherente con un pre-revenue apalancado cuyo futuro falla.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: 10-K FY26: energización de salas en Barber Lake y Black Pearl, primeros ingresos por arrendamiento HPC
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [1]:
  - **descripcion**: Contrato firme en Colcus (Batch 0) o en el sitio de generación a gas
  - **fecha_esperada**: 2027-06-30
  - **tipo**: contrato
- [2]:
  - **descripcion**: 10-Q del 3T27: ingresos HPC en régimen
  - **fecha_esperada**: 2027-11-15
  - **tipo**: earnings
- [3]:
  - **descripcion**: Refinanciación o nueva deuda de proyecto para cubrir el capex restante
  - **fecha_esperada**: 2027-06-30
  - **tipo**: financiamiento

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: Caída de ~60% desde septiembre de 2026 sin causa primaria identificada; la búsqueda llegó al límite de uso.
    - **source_url**: https://www.gurufocus.com/news/9162860/hc-wainwright-sees-buying-opportunity-in-cipher-mining-cifr-after-60-share-decline
    - **source_date**: 2026-11-02
    - **verification**: media_report
- [1]:
  - **tipo**: apalancamiento
  - **severidad**: alta
  - **cita**:
    - **claim**: Deuda de largo plazo de $5,45B contra caja de $0,66B; pérdida operativa trimestral de -$72M.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
    - **source_date**: 2026-11-02
    - **verification**: confirmed_by_filing
- [2]:
  - **tipo**: dilucion
  - **severidad**: alta
  - **cita**:
    - **claim**: Acciones +15,5% en 12 meses; 203,8M de acciones potenciales antidilutivas.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
    - **source_date**: 2026-11-02
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: sobrecosto_obra
  - **severidad**: media
  - **cita**:
    - **claim**: Costo por MW de TI de ~$10,4M a ~$13M en Barber Lake, compartido con extensión de plazo.
    - **source_url**: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001819989&type=10-Q
    - **source_date**: 2026-11-02
    - **verification**: company_statement

### falsador
- **afirmacion**: Si Barber Lake y Black Pearl rampean según lo contratado, el ingreso trimestral del 3T27 (10-Q) supera $120M. Por debajo de ese nivel, la conversión de la cartera en renta está fallando o demorada y, con más de $5B de deuda, el equity queda en riesgo.
- **fecha_limite**: 2027-11-15
- **que_lo_mataria**: Ingreso del 3T27 menor a $120M: demora de energización, renegociación de Fluidstack o falta de pago.
- **id**: F-CIFR-REV-3T27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: revenue_q (ingreso trimestral XBRL) frente a la renta contratada anualizada
  - **umbral**: < $120M en el 3T27 (~55% de la renta contratada en régimen para ~700 MW)
  - **comparador**: Ramp de ingresos HPC de comparables con inquilinos hyperscaler o neocloud (IREN, WULF, CORZ) en sus 10-Q
  - **fuente_medicion**: XBRL Revenues del 10-Q del 3T27 de CIFR en sec.gov
  - **accion_si_dispara**: Despertar al PM; recorte del 50% y revisión de la cobertura de deuda
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: revenue_q
- **operador**: <
- **umbral**: 120000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: ingenieria
- **next_value_inflection**: Energización y primeros pagos de renta HPC en Barber Lake y Black Pearl (visibles en el 10-K FY26 y los 10-Q de 2027)
- **months_to_inflection**: 9
- **fundamental_impact_if_successful**: El ingreso pasa de ~$27M/trimestre a más de $120M/trimestre en 2027-28 y el EBITDA contratado cubre los intereses.
- **independent_evidence**: Contrapartes AWS y Google (backstop de Fluidstack); prestamistas que financiaron ~$5B de deuda. H.C. Wainwright reitera Buy (no es evidencia fuerte).
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Parcial: la caja de $656M más la deuda de proyecto ya levantada cubren gran parte del capex; el runway es de 14 meses (11 bajo estrés).
- **stress_funding_gap**: Con sobrecostos adicionales o demora, falta ~$1-1,5B: nueva deuda o equity a precios bajos.
- **subsequent_capital_need**: Cada GW adicional (Colcus) requiere varios $B de capex financiado con deuda de proyecto más equity.
- **dilution_exposure**: Alta: 15,5% en 12 meses y 204M de acciones potenciales (~45% del conteo actual).
- **price_implied_requirements**: Entrega casi on-time/on-budget de 700 MW (tasa base ~8%) más un contrato adicional relevante; la cartera actual sola deja un equity de ~$2B, menor a la cap de $3,2B.
- **dependencia_politica_publica**: Baja: no depende de subsidios. Riesgo de interconexión y regulación de ERCOT para grandes cargas en Texas.
- **critical_unverified_assumption**: Que Fluidstack (respaldado por Google) pague durante los ~20 años sin renegociar, y que el costo final por MW no siga subiendo.
- **test_de_atraso**: Si todo sale bien pero dos años tarde: se suman ~2 años de intereses sobre $5,45B sin renta, más dilución para cubrir la brecha; el equity por acción probablemente cae a la mitad o menos aunque el activo termine funcionando.
- **analyst_classification**: satelite

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 14.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.15
  - **ancla_tasa_base**: mega_ontime_onbudget
  - **fcf_cumulative**: -2500000000.0
  - **new_equity_proceeds**: 800000000.0
  - **new_equity_shares**: 80000000.0
  - **new_debt**: 2500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 750000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 12.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1500000000.0
  - **new_equity_proceeds**: 500000000.0
  - **new_equity_shares**: 70000000.0
  - **new_debt**: 1500000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 400000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 9.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.35
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: -1200000000.0
  - **new_equity_proceeds**: 600000000.0
  - **new_equity_shares**: 150000000.0
  - **new_debt**: 600000000.0
  - **debt_repaid**: 0.0
  - **distributions**: 0.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.05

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
- **metrica_obligatoria_nombre**: cobertura del EV por flujos contratados con respaldo IG (VP al 8%)
- **metrica_obligatoria_bajo**: 0.6
- **metrica_obligatoria_alto**: 0.85
- **banda_inputs**:
  - **cobertura_ig_bajo**: 0.6
- **precio_referencia**: 7.04
- **financing_gap**: 1500000000.0
- **permanent_loss_mechanism**: Demora o renegociación del inquilino con $5,45B de deuda: los acreedores toman los campus o se emite equity masivo a precio de liquidación.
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
  - **motivo**: XBRL: coincide (2.67e+07 ≈ 2.67e+07)
- [1]:
  - **claim_id**: C2
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (-7.192e+07 ≈ -7.192e+07)
- [2]:
  - **claim_id**: C3
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (6.56e+08 ≈ 6.56e+08)
- [3]:
  - **claim_id**: C4
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (5.447e+09 ≈ 5.447e+09)
- [4]:
  - **claim_id**: C5
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.564e+08 ≈ 4.564e+08)
- [5]:
  - **claim_id**: C6
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [6]:
  - **claim_id**: C7
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (media_o_busqueda)
- [8]:
  - **claim_id**: C9
  - **procedencia_ok**: False
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: True
  - **dato_vigente**: True
  - **motivo**: source_url no trazable

### Flags de supervivencia


### Motivos / notas
- tracción declarada 3/4 (vinculante) sin claim central de fuente primaria que lo respalde — posible MOU inflado
- no-central C6 sin procedencia
- no-central C7 sin procedencia
- no-central C9 sin procedencia
- calibración bull (D3): ancla 'mega_ontime_onbudget' no verificada contra la fuente — informa, no gatea