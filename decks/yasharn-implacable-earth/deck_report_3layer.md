# Reporte Ejecutivo 3 Capas — Yasharn, Implacable Earth

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$475.24** ahorra **$618.28** frente a Unlimited **$1093.52** manteniendo Score **80/100** (Δ +5.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **75/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (73.2%)** (con protección en mano: **~5 de cada 10 partidas (48.4%)**; turno letal promedio: **T6.71**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (82.5%)** (retraso medio **0.25 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (79.7%)** (re-cast comandante **82%**, sobrevivís wipes **12.6%**).
- **Experiencia en mesa física:** Fricción **53/100** (DFCs=4, Shuffles=8, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$29.65**.
- **Track Budget:** **$475.24** | Score **80/100** | Cierre T7 **63.9%** | Resiliencia **76.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,700,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **82.38 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.25` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Yasharn, Implacable Earth**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Esper Sentinel, Finale of Devastation, Fanatic of Rhonas**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`8` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **42.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**7** permanentes) · dependencia de cementerio (**4.6%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Loyal Warhound | +4.48 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Neverwinter Dryad | +3.93 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Ranger-Captain of Eos | +3.34 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Radioactive Spider | +3.21 | Muy alta (>99%) | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Intrepid Paleontologist | +3.19 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Dryad Arbor | Cavern of Souls | +0.12 | Baja / ruido | 22.8% |
| Pendiente | `REGRESSION` | Nature's Lore | Eladamri's Call | -0.88 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Archdruid's Charm | -4.38 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `894` vars (127.1 ms) · Corpus `10 Mox + 54 Arch (1495 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 19.87 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.71 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.48 s | Upgrades applied -> auto_20270101_210532.txt |
| Final Deep Validation | `OK` | 16.53 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.51 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$29.65` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.92` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.618`, Louvain Q=`0.364`, Compression=`0.48`, CES=`2.68`
- **Top MVPs (Ablation):** Return of the Wildspeaker (9.5), Esper Sentinel (8.95), Finale of Devastation (8.88), Fanatic of Rhonas (6.92), Archivist of Oghma (6.89), Fauna Shaman (6.51)
- **Bottom Proactive Watchlist:** Eerie Interlude (-0.73), Stony Silence (-0.01), Dryad Arbor (0.54), Dauntless Dismantler (0.69), Eiganjo, Seat of the Empire (0.69), Aven Interrupter (0.86)

</details>