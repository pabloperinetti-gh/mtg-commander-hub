# Reporte Ejecutivo 3 Capas — Sigarda, Host of Herons

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$473.38** ahorra **$571.49** frente a Unlimited **$1044.87** manteniendo Score **80/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (47.4%)** (con protección en mano: **~4 de cada 10 partidas (35.5%)**; turno letal promedio: **T7.52**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.2%)** (retraso medio **0.19 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (76.7%)** (re-cast comandante **83.9%**, sobrevivís wipes **16.2%**).
- **Experiencia en mesa física:** Fricción **61/100** (DFCs=4, Shuffles=10, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$31.12**.
- **Track Budget:** **$473.38** | Score **80/100** | Cierre T7 **45%** | Resiliencia **73.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **90.51 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Sigarda, Host of Herons**) protegiendo el primer motor clave (MVPs de mayor impacto: **Light-Paws, Emperor's Voice, Genji Glove, True Conviction, Return of the Wildspeaker**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **34.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**27** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Hall of Heliod's Generosity | Talon Gates of Madara | +0.49 | Muy alta (>99%) | 99% |
| Pendiente | `SIDEGRADE` | Hall of Heliod's Generosity | Cavern of Souls | +0.29 | Baja / ruido | 80.8% |
| Pendiente | `REGRESSION` | True Conviction | Sterling Grove | -4.35 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Return of the Wildspeaker | Collective Resistance | -6.96 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Return of the Wildspeaker | Final Showdown | -9.00 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | True Conviction | Kenrith's Transformation | -9.95 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | True Conviction | Dog Umbra | -11.15 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | True Conviction | Bear Umbra | -12.25 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `572` vars (97.4 ms) · Corpus `10 Mox + 28 Arch (926 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 16.2 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.74 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.92 s | Upgrades applied -> auto_20270101_210636.txt |
| Final Deep Validation | `OK` | 16.4 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 47.25 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `SKIPPED` | 0 s | CompareForgeAB not requested |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$31.12` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.67` | **U_max:** `3` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.64`, Louvain Q=`0.1973`, Compression=`0.61`, CES=`0.7`
- **Top MVPs (Ablation):** Light-Paws, Emperor's Voice (12.68), Genji Glove (12.28), True Conviction (11.82), Return of the Wildspeaker (11.33), Esper Sentinel (11.11), Kutzil, Malamet Exemplar (9.62)
- **Bottom Proactive Watchlist:** Wrath of God (-1.49), Sage's Reverie (-1.48), Shield of the Oversoul (-1.07), Galadriel's Dismissal (-1.07), Ancestral Mask (-0.97), Shielded by Faith (-0.9)

</details>