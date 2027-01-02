# Reporte Ejecutivo 3 Capas — The Wandering Minstrel

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$460.20** ahorra **$4801.93** frente a Unlimited **$5262.13** manteniendo Score **78/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **79/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (72.3%)** (con protección en mano: **~6 de cada 10 partidas (62.9%)**; turno letal promedio: **T6.77**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.6%)** (retraso medio **0.17 turnos**, **40 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (91.8%)** (re-cast comandante **94.3%**, sobrevivís wipes **25.1%**).
- **Experiencia en mesa física:** Fricción **100/100** (DFCs=5, Shuffles=16, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$51.75**.
- **Track Budget:** **$460.2** | Score **78/100** | Cierre T7 **64%** | Resiliencia **91.7%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,940,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **80.35 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**The Wandering Minstrel**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Deathrite Shaman, Moraug, Fury of Akoum, Nissa, Resurgent Animist**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **48.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**4.7%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Archdruid's Charm | +3.00 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Pact of Negation | +2.67 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Flusterstorm | +2.40 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Keep Safe | +2.16 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Generous Gift | +2.15 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Path to Exile | +2.15 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Airship Crash | +2.03 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `SIDEGRADE` | Gohn, Town of Ruin | Talon Gates of Madara | +0.00 | Baja / ruido | 4.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `986` vars (88.3 ms) · Corpus `10 Mox + 39 Arch (1824 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.23 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.17 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.2 s | Upgrades applied -> auto_20270102_030142.txt |
| Final Deep Validation | `OK` | 24.12 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.64 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.75` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `3.74` | **U_max:** `0` | **Colorless Headroom:** `-2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.738`, Louvain Q=`0.1665`, Compression=`0.57`, CES=`4.02`
- **Top MVPs (Ablation):** Finale of Devastation (13.29), Deathrite Shaman (12.38), Moraug, Fury of Akoum (11.29), Nissa, Resurgent Animist (10.11), Soul-Guide Lantern (9.51), Craterhoof Behemoth (8.81)
- **Bottom Proactive Watchlist:** Scapeshift (-1.22), Deflecting Swat (0.19), Sacred Foundry (0.25), Golgari Charm (0.38), Capital City (0.89), Heritage Reclamation (0.89)

</details>