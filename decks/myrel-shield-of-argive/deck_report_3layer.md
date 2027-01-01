# Reporte Ejecutivo 3 Capas — Myrel, Shield of Argive

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$471.29** ahorra **$443.59** frente a Unlimited **$914.88** manteniendo Score **86/100** (Δ +3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (70.6%)** (con protección en mano: **~5 de cada 10 partidas (52.0%)**; turno letal promedio: **T6.94**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (90.5%)** (retraso medio **0.14 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (86.4%)** (re-cast comandante **87.2%**, sobrevivís wipes **19.2%**).
- **Experiencia en mesa física:** Fricción **48/100** (DFCs=4, Shuffles=5, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$47.97**.
- **Track Budget:** **$471.29** | Score **86/100** | Cierre T7 **70%** | Resiliencia **88.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,520,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **76.67 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.14` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Myrel, Shield of Argive**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Mind Stone, Skullclamp, Esper Sentinel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **64.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**20** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Coat of Arms | The Mind Stone | +6.64 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Kjeldoran Outpost | +1.92 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Inventors' Fair | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Strip Mine | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Rogue's Passage | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Fountainport | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `SIDEGRADE` | Moonshaker Cavalry | Aerial Extortionist | +0.39 | Baja / ruido | 63.6% |
| Pendiente | `REGRESSION` | Winds of Abandon | Final Showdown | -0.83 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `518` vars (61.9 ms) · Corpus `10 Mox + 28 Arch (815 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.68 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.28 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.3 s | Upgrades applied -> auto_20270101_004347.txt |
| Final Deep Validation | `OK` | 17.62 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 29.89 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$47.97` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.6` | **U_max:** `7` | **Colorless Headroom:** `3` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.671`, Louvain Q=`0.1814`, Compression=`0.54`, CES=`3.64`
- **Top MVPs (Ablation):** Sol Ring (16.82), Mind Stone (11.99), Skullclamp (9.56), Esper Sentinel (9.55), Bastion Protector (8.3), Haliya, Guided by Light (7.72)
- **Bottom Proactive Watchlist:** Urza's Saga (-7.38), Martial Coup (-2.44), Hour of Reckoning (-2.17), Galadriel's Dismissal (-0.45), Anointed Procession (-0.18), Ojer Taq, Deepest Foundation // Temple of Civilization (-0.14)

</details>