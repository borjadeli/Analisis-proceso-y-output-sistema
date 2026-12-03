# BWXT — ficha + dossier + verificacion

**Estado:** EN_REVISION · **Nivel:** BANCA · **Clase D4:** core · **Cuello:** None · **Cobertura datos:** FULL

**Fecha deep:** 2026-12-03 · **Conocido hasta:** 2026-11-02 · **Visto hasta:** None


## Tesis (resumen de la ficha)

BWXT es el proveedor único de reactores y combustible para la propulsión naval de EE.UU. (submarinos Virginia/Columbia, portaaviones). Eso es un monopolio de hecho con instalaciones con licencia NRC/DOE, autorizaciones de seguridad y décadas de know-how con HEU. Government Operations es el grueso del EBITDA y crece a dos dígitos. Commercial Operations (componentes CANDU/SMR, servicios, fuel handling; Kinectrics y la recién adquirida PCG en EE.UU.) creció 25% en 3Q26. El negocio de medical está en venta. Captura de valor: en naval captura porque es fuente única cost-plus y la Marina no tiene al

## Ficha — campos clave

- **tope_duro**: None
- **dilucion_total**: 0.01
- **deuda_neta**: 1445094000.0
- **acciones**: 91625197.0
- **caja**: 576789000.0
- **bajo_caja**: False
- **datos_conflicted**: True
- **puente**: {'valor_accion': {'bull': 287.816, 'base': 181.2691, 'bear': 99.1437}, 'e_v': 187.3745, 'precio': 130.31, 'retorno_esperado': 0.095, 'perdida_bear': -0.2392, 'horizonte': 4, 'exige_el_precio': 'rendir 12% a 4a pide ≤ $119.08; hoy $130.31 (retorno esperado 10%)'}

### Escenarios (ficha)
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1150000000.0
  - **multiplo_salida**: 22.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 1950000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 420000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 940000000.0
  - **multiplo_salida**: 18.0
  - **anios**: 4
  - **prob**: 0.5
  - **fcf_cumulative**: 1700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 400000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 750000000.0
  - **multiplo_salida**: 13.0
  - **anios**: 4
  - **prob**: 0.25
  - **fcf_cumulative**: 1250000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 380000000.0
  - **buyback_shares**: 0.0
  - **debt_converted**: 0.0
  - **shares_converted**: 0.0
  - **senior_claims**: 0.0
  - **dilucion_sbc**: 0.01

### Falsadores (ficha)
- [0]:
  - **id**: Si el operating income GAAP de FY2027 (1
  - **afirmacion**: Si el operating income GAAP de FY2027 (10-K, ~feb-2028) queda por debajo de $480M, el crecimiento sostenible cae por debajo del ~6-6.5% que exige el precio y la tesis de compounder se rompe.
  - **metrica**: operating_income_loss
  - **operador**: <
  - **umbral**: 480000000.0
  - **fecha_limite**: 2028-03-15
  - **tipo**: DURO
  - **consecuencia**: RECORTE_50
  - **estado**: OK

### Gatillos (ficha)
- **compra**: 119.0799
- **recorte**: 137.7258
- **salida**: 211.5534

### Factores de carga
- **ciclo_defensa**: 1.0
- **demanda_nuclear**: 0.5
- **politica_industrial_us**: 0.5


---
## DOSSIER (analisis del Analista)

**Fecha dossier:** 2026-12-03


### Negocio y posicion en el cuello
BWXT es el proveedor único de reactores y combustible para la propulsión naval de EE.UU. (submarinos Virginia/Columbia, portaaviones). Eso es un monopolio de hecho con instalaciones con licencia NRC/DOE, autorizaciones de seguridad y décadas de know-how con HEU. Government Operations es el grueso del EBITDA y crece a dos dígitos. Commercial Operations (componentes CANDU/SMR, servicios, fuel handling; Kinectrics y la recién adquirida PCG en EE.UU.) creció 25% en 3Q26. El negocio de medical está en venta. Captura de valor: en naval captura porque es fuente única cost-plus y la Marina no tiene alternativa. En el cuello comercial (vasijas/generadores de vapor para SMR) compite con GHM, CW, Doosan y otros, y el valor lo pueden capturar los vendors de reactores o las utilities: ahí BWXT es tomador de precio parcial. Hay opcionalidad en microrreactores (BANR, elegido para el Janus del Army y para Prodigy) y en enriquecimiento/materiales especiales para el DOE. La tesis futura (nuclear comercial) es incremental sobre una base de defensa de alta visibilidad. No hay que confundir el crecimiento del sector nuclear con lo que BWXT captura: hoy el núcleo del valor sigue siendo naval.


### Valuacion que exige el precio
Market cap $11.9B, EV $13.4B (deuda $2.02B, caja $0.57B). EV/EBITDA ajustado 2026 de ~20x (guía ~$667M). P/E ~27x sobre EPS ajustado de $4.75. FCF yield ~2.5-2.7% (pack 2.48%; guía FCF $355M). Con un costo de capital de ~8.5%, el precio exige un crecimiento perpetuo del owner-FCF de ~6-6.5%. El outlook 2027 de la empresa (EBITDA de un dígito alto a dos dígitos bajos) está por encima de esa vara: al precio actual no hace falta que el nuclear comercial explote, alcanza con que naval + DOE sostengan ~7-9%. En abril, a ~50x, el precio exigía el escenario SMR completo.


### Conviccion: 0.55


### Caja neta terminal: -200000000.0 · Dilucion esperada %: 0.01


### claims
- [0]:
  - **claim_id**: C1
  - **contenido**: Revenue 3Q26 de $953.0M (+10% interanual, 7% orgánico), net income $102.0M, EPS ajustado $1.26
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000053/bwxt_93026xerexhibit991.htm
  - **cited_text**: 3Q26 revenues of $953.0 million • 3Q26 net income of $102.0 million, adjusted EBITDA (1) of $179.7 million
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 953.0
  - **escala**: M
  - **periodo**: Q
- [1]:
  - **claim_id**: C2
  - **contenido**: La guía 2026 se ajustó a EPS no-GAAP de $4.72-4.77 y FCF de $350-360M. La empresa presentó un outlook 2027 preliminar con crecimiento de revenue de un dígito alto y de EBITDA/EPS de un dígito alto a dos dígitos bajos.
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000053/bwxt_93026xerexhibit991.htm
  - **cited_text**: Introducing preliminary 2027 outlook calling for high-single-digit revenue growth, and high-single-digit to low-double-digit adjusted EBITDA (1) and non-GAAP EPS (1) growth
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: central
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [2]:
  - **claim_id**: C3
  - **contenido**: Tecnología BANR seleccionada para el programa Janus del U.S. Army (Fort Campbell) y para el proyecto de Prodigy en Canadá
  - **tipo**: declaracion_empresa
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000053/bwxt_93026xerexhibit991.htm
  - **cited_text**: BWXT Advanced Nuclear Reactor (BANR) technology selected for the U.S. Army's Janus Program at Fort Campbell
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: soporte
  - **verification**: company_statement
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [3]:
  - **claim_id**: C4
  - **contenido**: Anuncio de la venta del negocio medical. PCG cerrada el 1-jul-2026, lo que da huella de manufactura nuclear comercial en EE.UU.
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000041/bwxt_63026xerexhibit991.htm
  - **cited_text**: Closed the acquisition of Precision Components Group, LLC (PCG) on July 1, 2026, establishing a U.S. footprint for commercial nuclear component manufacturing
  - **source_date**: 2026-08-03
  - **known_at**: 2026-08-03
  - **materiality**: soporte
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [4]:
  - **claim_id**: C5
  - **contenido**: Notas convertibles 0% por $1.25B con vencimiento 1-nov-2030, emitidas en nov-2025, con capped call (costo $131.9M)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1486957/000148695726000007/bwxt-20251231.htm
  - **cited_text**: In November 2025, the Company issued $1.25 billion aggregate principal amount of 0% Convertible Senior Notes due 2030
  - **source_date**: 2026-02-23
  - **known_at**: 2026-02-23
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: 
  - **valor_num**: 1250000000.0
  - **escala**: 
  - **periodo**: instant
- [5]:
  - **claim_id**: C6
  - **contenido**: Cap price inicial del capped call de $396.24, 100% de prima sobre $198.12
  - **tipo**: hecho
  - **source_url**: https://ca.investing.com/news/company-news/bwxt-prices-11-billion-convertible-notes-offering-with-zero-interest-93CH-4295358
  - **cited_text**: capped call transactions with an initial cap price of $396.24 per share, representing a 100% premium
  - **source_date**: 2025-11-05
  - **known_at**: 2025-11-05
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: 396.24
  - **escala**: 
  - **periodo**: 
- [6]:
  - **claim_id**: C7
  - **contenido**: Revenue FY2025 de $3,198M vs $2,704M en FY2024 (+18.3%)
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1486957/000148695726000007/bwxt-20251231.htm
  - **cited_text**: XBRL Revenues FY2025 3,198,425 (miles)
  - **source_date**: 2026-02-23
  - **known_at**: 2026-02-23
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: revenue
  - **valor_num**: 3198.425
  - **escala**: M
  - **periodo**: FY
- [7]:
  - **claim_id**: C8
  - **contenido**: Operating income FY2025 de $404.5M
  - **tipo**: hecho
  - **source_url**: https://www.sec.gov/Archives/edgar/data/1486957/000148695726000007/bwxt-20251231.htm
  - **cited_text**: XBRL OperatingIncomeLoss FY2025 404,459 (miles)
  - **source_date**: 2026-02-23
  - **known_at**: 2026-02-23
  - **materiality**: central
  - **verification**: confirmed_by_filing
  - **ref_metrica**: operating_income_loss
  - **valor_num**: 404.459
  - **escala**: M
  - **periodo**: FY
- [8]:
  - **claim_id**: C9
  - **contenido**: La acción cayó 54.5% entre el 15-abr-2026 y el 20-nov-2026 (máximo 52s $241.82, mínimo $112.55)
  - **tipo**: hecho
  - **source_url**: https://amaltash.com/market/bwxt
  - **cited_text**: fell 54.5% from Apr 15, 2026 to Nov 20, 2026
  - **source_date**: 2026-11-23
  - **known_at**: 2026-11-23
  - **materiality**: central
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [9]:
  - **claim_id**: C10
  - **contenido**: En 3Q26 el revenue quedó ~1.8% debajo del consenso y el EPS ajustado le ganó; la acción bajó en after-hours
  - **tipo**: hecho
  - **source_url**: https://www.investing.com/news/company-news/bwxt-q3-2026-slides-margins-expand-despite-revenue-miss-93CH-4993192
  - **cited_text**: fell short of the $970.42 million consensus estimate by approximately 1.8%
  - **source_date**: 2026-11-02
  - **known_at**: 2026-11-02
  - **materiality**: secundaria
  - **verification**: media_report
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 
- [10]:
  - **claim_id**: C11
  - **contenido**: Al precio de $130 la acción cotiza a ~27x EPS ajustado 2026 (punto medio $4.745). En el pico de $241.82 cotizaba a ~50x. Por eso la caída se explica sobre todo por compresión de múltiplo y no por deterioro de resultados.
  - **tipo**: inferencia
  - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000053/bwxt_93026xerexhibit991.htm
  - **cited_text**: Tightening 2026 non-GAAP EPS (1) guidance to $4.72-$4.77
  - **source_date**: 2026-11-02
  - **known_at**: 2026-12-03
  - **materiality**: soporte
  - **verification**: hypothesis
  - **ref_metrica**: 
  - **valor_num**: None
  - **escala**: 
  - **periodo**: 

### tesis_claims_soporte
- C1
- C5
- C7
- C8

### bull
- **tesis**: BWXT es un compounder de defensa con monopolio naval cost-plus (Columbia + Virginia a 2/año) más materiales especiales/enriquecimiento para el DOE. A eso se suma una opción comercial real: componentes para SMR/CANDU en EE.UU. vía PCG y Kinectrics, y microrreactores BANR. El de-rating del 54% dejó el múltiplo en ~20x EBITDA con crecimiento de EBITDA de ~10%+ y expansión de margen ya demostrada (EBITDA de Gov Ops con margen de 22.6%). Si el EBITDA crece ~14% anual a 2030 y el mercado le vuelve a pagar ~22x, el retorno es alto, con un capped call que neutraliza la dilución de la convertible hasta $396.
- **supuestos**:
  - EBITDA ajustado 2030 de ~$1.15B (CAGR ~14% desde ~$667M en 2026)
  - Commercial Ops sostiene >20% de crecimiento con órdenes de componentes SMR firmes
  - Presupuesto de shipbuilding sostiene 2 Virginia/año + Columbia
  - Múltiplo de salida de 22x EBITDA por crecimiento de dos dígitos y monopolio
- **contraste_con_calculadoras**: El precio exige ~6-6.5% de g perpetuo. El bull supone ~14% a 4 años, más del doble. Ancla margin_expand_5y (~20%): P(bull) 0.25, dentro de 2x de la tasa base.
- **evidencia**: []

### bear
- **tesis**: La tesis del nuclear comercial falla o la capturan otros: los vendors de reactores y las utilities se quedan con el margen, GHM/CW/Doosan compiten en vasijas, los SMR se atrasan (tasa base Flyvbjerg) y BANR/Janus queda como contrato de I+D chico. Lo que queda es un contratista de defensa cost-plus de crecimiento medio, con riesgo de cadencia naval (ya hubo menor volumen en naval propulsion en 3Q26). Al quedar así, merece el múltiplo de un defense prime (~13x EBITDA), no 20x. La deuda neta de ~$1.45B y la caída del 54% sin un catalizador idiosincrático identificado sugieren que el mercado está repreciando la narrativa nuclear como un todo, y eso puede seguir.
- **supuestos**:
  - EBITDA 2030 de ~$750M (CAGR ~3%): naval plano, comercial estancado y salida de medical
  - Múltiplo de 13x EBITDA, en línea con defense primes de bajo crecimiento
  - Sin conversión de la convertible (fuera del dinero); se repaga con caja/refinanciación
  - Dividendo mantenido
- **contraste_con_calculadoras**: Con 13x sobre $750M y deuda neta terminal ~-$0.5B, el equity vale ~$9.3B, por debajo del market cap de $11.9B (~-20/-25%). El precio actual exige más crecimiento que este bear, pero no mucho más: el downside está acotado por el núcleo de defensa y no llega a cero.
- **evidencia**: []

### catalizadores
- [0]:
  - **descripcion**: Resultados 4Q26/FY2026 y guía formal 2027 (confirmar EBITDA de un dígito alto a dos dígitos bajos tras la salida de medical)
  - **fecha_esperada**: 2027-02-28
  - **tipo**: earnings
- [1]:
  - **descripcion**: Cierre de la venta del negocio medical y uso de los fondos (desapalancamiento/recompra)
  - **fecha_esperada**: 2027-03-31
  - **tipo**: otro
- [2]:
  - **descripcion**: Presupuesto de defensa FY2027/FY2028: cadencia de los submarinos Virginia/Columbia
  - **fecha_esperada**: 2027-03-31
  - **tipo**: regulatorio
- [3]:
  - **descripcion**: Contrato firme Army Janus / Prodigy para microrreactores BANR
  - **fecha_esperada**: 2027-09-30
  - **tipo**: contrato
- [4]:
  - **descripcion**: Órdenes firmes de componentes SMR en EE.UU. (planta PCG)
  - **fecha_esperada**: 2027-12-31
  - **tipo**: contrato

### red_flags
- [0]:
  - **tipo**: brecha_informativa
  - **severidad**: media
  - **cita**:
    - **claim**: La acción cayó 54.5% entre abr y nov 2026 mientras la empresa subía la guía y le ganaba al consenso de EPS. No identifiqué un evento idiosincrático (la búsqueda quedó limitada). Mi explicación de trabajo es la compresión de múltiplo de ~50x a ~27x P/E por de-rating del sector nuclear, pero no está verificada.
    - **source_url**: https://amaltash.com/market/bwxt
    - **source_date**: 2026-11-23
    - **verification**: media_report
- [1]:
  - **tipo**: venta_insiders
  - **severidad**: baja
  - **cita**:
    - **claim**: Insiders vendieron ~$7M en 12 meses, sin compras
    - **source_url**: https://www.gurufocus.com/news/9203194/is-bwx-technologies-inc-bwxt-a-bargain-after-48-drop-gf-value-says-undervalued
    - **source_date**: 2026-11-16
    - **verification**: media_report
- [2]:
  - **tipo**: apalancamiento_convertible
  - **severidad**: baja
  - **cita**:
    - **claim**: Convertible 0% de $1.25B a 2030 más senior notes 2028/2029: deuda bruta ~$2.0B vs caja $0.57B
    - **source_url**: https://www.sec.gov/Archives/edgar/data/1486957/000148695726000007/bwxt-20251231.htm
    - **source_date**: 2026-02-23
    - **verification**: confirmed_by_filing
- [3]:
  - **tipo**: balance_desactualizado
  - **severidad**: baja
  - **cita**:
    - **claim**: El pack marca flag_balance_desactualizado. El último 10-Q es de 3Q26 (2-nov-2026, ~31 días): la evidencia está fresca, pero algunos campos del pack (contract_liability, cash_used_ops) son de FY2025
    - **source_url**: https://www.sec.gov/Archives/edgar/data/0001486957/000148695726000053/bwxt_93026xerexhibit991.htm
    - **source_date**: 2026-11-02
    - **verification**: confirmed_by_filing

### falsador
- **afirmacion**: Si el operating income GAAP de FY2027 (10-K, ~feb-2028) queda por debajo de $480M, el crecimiento sostenible cae por debajo del ~6-6.5% que exige el precio y la tesis de compounder se rompe.
- **fecha_limite**: 2028-03-15
- **que_lo_mataria**: Operating income FY2027 < $480M (≈ sin crecimiento vs el run-rate 2026 de ~$500M), que implica un g realizado menor al g_exigido
- **id**: F-BWXT-OPINC-FY27
- **vara_externa**:
  - **tipo**: economico
  - **metrica**: crecimiento del operating income FY2027 vs FY2026
  - **umbral**: < 6% interanual (≈ operating income < $480M absoluto)
  - **comparador**: g_exigido por el precio (~6-6.5%) y crecimiento de Curtiss-Wright (CW), el comparable de defensa/nuclear
  - **fuente_medicion**: 10-K FY2027 de BWXT en SEC EDGAR (XBRL OperatingIncomeLoss)
  - **accion_si_dispara**: Despertar al PM: recortar 50% y revisar si queda tesis de compounder o pasa a cíclica de defensa
  - **no_aplica**: False
  - **razon_no_aplica**: 
- **metrica**: operating_income_loss
- **operador**: <
- **umbral**: 480000000.0
- **tipo**: DURO
- **consecuencia**: RECORTE_50

### invertibilidad
- **riesgo_remanente**: escala
- **next_value_inflection**: Guía formal 2027 post-medical que confirme crecimiento de EBITDA de un dígito alto a dos dígitos bajos, más el primer contrato firme de microrreactor/componentes SMR en EE.UU.
- **months_to_inflection**: 12
- **fundamental_impact_if_successful**: Valida un g sostenible de 8-11% contra los ~6.5% que exige el precio y abre la recomposición del múltiplo
- **independent_evidence**: Programas navales financiados por el Congreso (Columbia/Virginia), selección de BANR por el U.S. Army (Janus) y Prodigy, FCF 3Q26 de $151M
- **traccion_0_4**: 3
- **milestone_funding_coverage**: Totalmente cubierto: FCF positivo ($350-360M en 2026), caja de $569M y revolver. No necesita capital externo
- **stress_funding_gap**: Ninguno bajo estrés razonable. El único hito de financiamiento es el vencimiento de las senior notes 2028 ($400M), refinanciable o pagable con FCF
- **subsequent_capital_need**: Capex de capacidad comercial/enriquecimiento financiable con FCF. La convertible de 2030 ($1.25B) se paga en efectivo o se refinancia
- **dilution_exposure**: Baja: SBC ~0.2%/año. La convertible solo diluye por encima del precio de conversión (estimado ~$262) y el capped call la neutraliza hasta $396
- **price_implied_requirements**: A ~20x EBITDA / ~2.5-3% FCF yield, el precio requiere ~6-6.5% de CAGR del owner-FCF por largo plazo. Para un contratista con backlog de $8.6B (RPO, ~2.7x revenue) y guía de un dígito alto es exigente pero alcanzable; sostener >10% por 5 años lo logra una minoría (~20-25%)
- **dependencia_politica_publica**: Alta pero estructural: la mayoría del revenue viene del presupuesto naval/DOE (obligado por ley de apropiaciones). El nuclear comercial depende en parte de políticas pro-nuclear (créditos/préstamos DOE) que una administración puede revertir
- **critical_unverified_assumption**: Que la cadencia naval y los contratos DOE sostengan crecimiento de un dígito alto sin un de-rating adicional del múltiplo del sector nuclear
- **test_de_atraso**: Si el comercial/SMR llega dos años tarde, el núcleo naval/DOE sigue generando FCF y creciendo ~6-8%: el retorno cae a ~mercado pero no hay pérdida permanente ni dilución. El atraso cuesta costo de oportunidad, no capital
- **analyst_classification**: core

### escenarios
- [0]:
  - **nombre**: bull
  - **metrica_terminal**: 1150000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 22.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: margin_expand_5y
  - **fcf_cumulative**: 1950000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 420000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [1]:
  - **nombre**: base
  - **metrica_terminal**: 940000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 18.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.5
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1700000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 400000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01
- [2]:
  - **nombre**: bear
  - **metrica_terminal**: 750000000.0
  - **tipo_metrica**: ebitda
  - **multiplo_salida**: 13.0
  - **margen_terminal_pct**: None
  - **anios**: 4
  - **prob**: 0.25
  - **ancla_tasa_base**: None
  - **fcf_cumulative**: 1250000000.0
  - **new_equity_proceeds**: 0.0
  - **new_equity_shares**: 0.0
  - **new_debt**: 0.0
  - **debt_repaid**: 400000000.0
  - **distributions**: 380000000.0
  - **buyback_shares**: 0.0
  - **dilucion_sbc**: 0.01

### factores_carga
- [0]:
  - **factor**: ciclo_defensa
  - **intensidad**: 1.0
- [1]:
  - **factor**: demanda_nuclear
  - **intensidad**: 0.5
- [2]:
  - **factor**: politica_industrial_us
  - **intensidad**: 0.5

### underwriting
- **arquetipo_propuesto**: compounder
- **arquetipo_confirmado**: compounder
- **override_razon**: None
- **metrica_obligatoria_nombre**: crecimiento sostenible del EBITDA ajustado / owner-FCF (CAGR 2026-2030)
- **metrica_obligatoria_bajo**: 0.06
- **metrica_obligatoria_alto**: 0.11
- **banda_inputs**:
  - **g_exigido**: 0.065
  - **g_sost_bajo**: 0.06
  - **g_sost_alto**: 0.11
- **precio_referencia**: 130.13
- **financing_gap**: None
- **permanent_loss_mechanism**: Pérdida o recorte estructural del programa naval (cadencia de submarinos) combinado con un de-rating permanente a múltiplo de defense prime, con el comercial sin capturar margen.
- **status**: COMPLETE


---
## VERIFICADOR

**Veredicto:** pass


### Checks
- [0]:
  - **claim_id**: C1
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (9.53e+08 ≈ 9.53e+08)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (3.198e+09 ≈ 3.198e+09)
- [7]:
  - **claim_id**: C8
  - **procedencia_ok**: True
  - **numeros_ok**: True
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: XBRL: coincide (4.045e+08 ≈ 4.045e+08)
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
  - **es_declaracion_corporativa**: False
  - **dato_vigente**: True
  - **motivo**: procedencia trazable (primaria_regulatoria)

### Flags de supervivencia


### Motivos / notas

- calibración bull (D3): ancla 'margin_expand_5y' no verificada contra la fuente — informa, no gatea