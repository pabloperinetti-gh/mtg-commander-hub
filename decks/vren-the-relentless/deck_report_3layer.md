# Reporte Ejecutivo 3 Capas — Vren, the Relentless

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$466.73** ahorra **$1317.89** frente a Unlimited **$1784.62** manteniendo Score **81/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (58.8%)** (con protección en mano: **~6 de cada 10 partidas (57.9%)**; turno letal promedio: **T7.34**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.6%)** (retraso medio **0.12 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.9%)** (re-cast comandante **94.3%**, sobrevivís wipes **41%**).
- **Experiencia en mesa física:** Fricción **62/100** (DFCs=8, Shuffles=3, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$34.13**.
- **Track Budget:** **$466.73** | Score **81/100** | Cierre T7 **53.4%** | Resiliencia **86.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **80.53 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.12` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Vren, the Relentless**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Priest of Forgotten Gods, Sol Ring, Mind Stone**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`17` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **45.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**5.9%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Ophiomancer | Rat King, Pale Piper | +1.82 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Ophiomancer | Sphinx of Clear Skies | -1.46 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Aboleth Spawn | -1.64 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Waterfall Aerialist | -2.11 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Archmage of Echoes | -2.19 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Fblthp, Lost on the Range | -2.82 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Marauding Sphinx | -3.22 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Ophiomancer | Marrow-Gnawer | -4.25 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `715` vars (48.5 ms) · Corpus `10 Mox + 61 Arch (1199 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.48 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.6 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.04 s | Upgrades applied -> auto_20270102_033148.txt |
| Final Deep Validation | `OK` | 18.96 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.48 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$34.13` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.36` | **U_max:** `4` | **Colorless Headroom:** `4` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.64`, Louvain Q=`0.2982`, Compression=`0.77`, CES=`1.41`
- **Top MVPs (Ablation):** Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (16.58), Priest of Forgotten Gods (14.93), Sol Ring (13.63), Mind Stone (12.69), Skullclamp (12.54), Mystic Remora (10.65)
- **Bottom Proactive Watchlist:** Darkwater Catacombs (-0.12), Shipwreck Marsh (0.13), Pongify (0.16), Deadly Rollick (0.16), Feed the Swarm (0.16), Swan Song (0.16)

</details>