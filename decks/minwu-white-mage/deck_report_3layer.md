# Reporte Ejecutivo 3 Capas — Minwu, White Mage

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **31.25%** vs Unlimited **25.0%**, p=1.0). **Conviene empezar por Budget ($467.53) y ahorrar $226.12** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **87/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (68.9%)** (con protección en mano: **~6 de cada 10 partidas (55.3%)**; turno letal promedio: **T6.93**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.0%)** (retraso medio **0.12 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (85.6%)** (re-cast comandante **88.1%**, sobrevivís wipes **22.6%**).
- **Partidas 4v4 reales en MTG Forge:** **25.0% de victorias** (4/16 vs 25% base · ~5.09 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **25.0%** (4/16) vs Budget **31.25%** (5/16) · Δ=6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **51.5/100** (DFCs=5, Shuffles=3, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$49.1**.
- **Track Budget:** **$464.61** | Score **87/100** | Cierre T7 **64.7%** | Resiliencia **81.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,500,000 manos simuladas** · **32 partidas Forge 4v4** · **178.37 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.12` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Minwu, White Mage**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Mind Stone, Esper Sentinel, Haliya, Guided by Light**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **69.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Winds of Abandon | Your Temple Is Under Attack | +2.47 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Sejiri Shelter // Sejiri Glacier | +1.37 | Muy alta (>99%) | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Emergency Eject | +1.00 | Muy alta (>99%) · ⚠️ colisión bucket | 94.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Fateful Absence | +1.00 | Muy alta (>99%) · ⚠️ colisión bucket | 94.4% |
| Pendiente | `SIDEGRADE` | Weathered Wayfarer | Unflinching Hortimancer | +0.13 | Baja / ruido | 23.6% |
| Pendiente | `REGRESSION` | Winds of Abandon | Final Showdown | -1.07 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Winds of Abandon | Retaliate | -1.08 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Winds of Abandon | Kozilek's Command | -1.65 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `520` vars (199.1 ms) · Corpus `10 Mox + 35 Arch (834 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 19.39 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.57 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.12 s | Upgrades applied -> auto_20270101_004621.txt |
| Final Deep Validation | `OK` | 23.85 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 114.96 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 371.39 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.9 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.07 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$49.1` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[10.2, 49.5]`
- **Karsten Delta:** `0.72` | **U_max:** `7` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.72`, Louvain Q=`0.1571`, Compression=`0.53`, CES=`3.64`
- **Top MVPs (Ablation):** Sol Ring (11.92), Mind Stone (11.91), Esper Sentinel (10.98), Haliya, Guided by Light (10.72), Righteous Valkyrie (10.58), Archivist of Oghma (9.68)
- **Bottom Proactive Watchlist:** The Wind Crystal (-1.49), Fumigate (-1.48), Galadriel's Dismissal (-0.79), Split Up (-0.53), Radiant Fountain (0), War Room (0)

</details>