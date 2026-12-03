# BORJA — Paquete de evaluación independiente

> Snapshot generado el 2026-12-03. Todo lo de acá son **outputs reales** de un sistema
> en vivo (paper trading, capital simulado). Buscamos una crítica honesta y adversarial.

## Qué es BORJA

Sistema **quant multiagente (ADVISORY)** para small/mid caps de "industrias del futuro"
(AI infra, nuclear/energía, defensa, commodities/minerales, espacio, robótica, biotech,
fotónica, semis). Tesis **power-law**: sector de alto riesgo donde un proceso disciplinado
puede generar diferencial. El humano ejecuta; el sistema asesora.

**Paradigma (v2):** *el determinismo informa y limita; la IA decide.*
- **Determinista** (no elige nombres ni tamaños): datos point-in-time (XBRL/EDGAR), calculadoras
  (owner-FCF, dilución, runway, reverse-DCF), detección de eventos, y los **límites del operador**
  (IPS: peso máx 20%/nombre, rango market cap $150M–$60B, caja, presupuesto LLM).
- **Agentes LLM** (deciden): Macro → Triage → **Analista** (Opus+web agéntico, arma el dossier) →
  Bear/Red-team → **Verificador** (contrasta claims vs XBRL/fuente primaria) → **PM** (sizea bajo IPS) →
  **Auditor** (cuestiona al PM).

**Filosofía: PACIENCIA.** Solo se despliega capital en nombres con margen de seguridad (precio en
zona de compra). Lo que no encuentra margen se estaciona en ETFs temáticos. Caja ≠ fracaso.

## Qué contiene este paquete

| Archivo | Contenido |
|---|---|
| `indice_fichas.md` | Las 57 fichas (ticker, estado, tesis). |
| `fichas/<TICKER>.md` | Por nombre: **ficha** (tesis, escenarios, falsadores, gatillos) + **dossier** del Analista (claims, bull/bear, valuación que exige el precio, underwriting, convicción) + **veredicto del Verificador** (checks, flags). |
| `decisiones_pm.md` | Las 77 decisiones del PM: acción, peso objetivo/resultante, convicción, zona al entrar, falsador, **objeciones del Auditor**. |
| `performance.md` | Carteras sombra (28-oct → 3-dic): `pm` (el sistema) vs `opus_solo` (un Opus+web sin comité), `ew_pass` (equal-weight), `spy`, ETFs temáticos. |
| `paper_fills.md` | Operaciones del paper trading. |
| `raw/` | Los JSON crudos (`fichas_v2.json`, `cache_dossiers_v2.json`, `ledger_decisiones_v2.jsonl`, `carteras_sombra_v2.jsonl`). |

## El encargo (qué queremos que critiques)

Sé adversarial. No nos digas lo que queremos oír.

1. **Calidad del análisis (dossiers):** ¿las tesis están ancladas en evidencia primaria o son
   narrativa? ¿La "valuación que exige el precio" (reverse underwriting) está bien hecha?
   Debilidad conocida que queremos confirmar/refutar: *analizamos el RIESGO bien y la
   OPORTUNIDAD mal* (futuro narrativo en vez de económico). ¿Lo ves?
2. **Falsadores:** ¿son económicos, concretos y con fecha límite, o son humo infalsable?
   ¿Se podrían verificar objetivamente?
3. **Calibración:** ¿la convicción (`conviccion_0_1`) y las probabilidades (`prob_bull`)
   son coherentes con la evidencia del dossier? ¿Hay sobre/infra-confianza sistemática?
4. **Decisiones del PM:** ¿el sizing bajo el IPS es sensato? ¿Las entradas fuera de zona
   están justificadas? ¿El Auditor realmente cuestiona o es decorativo?
5. **Construcción de cartera:** concentración, exposición sectorial/por cuello, uso de caja.
   ¿La cartera `pm` se diferencia por buenas razones de `opus_solo`/`ew_pass`, o el comité
   agrega complejidad sin alpha?
6. **Lo que NO estamos viendo:** riesgos de proceso, sesgos, nombres mal clasificados,
   cualquier cosa que un PM worldclass marcaría.

Formato de respuesta libre, pero priorizá los hallazgos por severidad.
