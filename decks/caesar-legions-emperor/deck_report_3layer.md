# Reporte Ejecutivo 3 Capas — Caesar, Legion's Emperor

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$468.22** ahorra **$2241.39** frente a Unlimited **$2709.61** manteniendo Score **82/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (83.0%)** (con protección en mano: **~7 de cada 10 partidas (70.1%)**; turno letal promedio: **T6.57**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.1%)** (retraso medio **0.15 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (92.4%)** (re-cast comandante **92.7%**, sobrevivís wipes **11.1%**).
- **Experiencia en mesa física:** Fricción **73.5/100** (DFCs=5, Shuffles=9, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$57.34**.
- **Track Budget:** **$468.22** | Score **82/100** | Cierre T7 **78.5%** | Resiliencia **93%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **71.19 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.15` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Caesar, Legion's Emperor**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Skullclamp, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Esper Sentinel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`8` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **67.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Shared Animosity | Gleaming Splendor | +5.19 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Deadly Dispute | +2.03 | Muy alta (>99%) | 99.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Boros Charm | +1.79 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Lethal Scheme | +1.75 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Ophiomancer | Loran of the Third Path | +1.23 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Vandalblast | +0.87 | Muy alta (>99%) | 97.8% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.22 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Ruinous Ultimatum | -1.79 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `497` vars (194.8 ms) · Corpus `10 Mox + 18 Arch (751 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.68 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.52 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.02 s | Upgrades applied -> auto_20270101_213315.txt |
| Final Deep Validation | `OK` | 18.11 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.09 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$57.34` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.45` | **U_max:** `1` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.737`, Louvain Q=`0.1596`, Compression=`0.47`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (10.26), Skullclamp (7.22), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (6.59), Esper Sentinel (6.31), Commissar Severina Raine (5.97), Ocelot Pride (5.65)
- **Bottom Proactive Watchlist:** Multiversal Passage (-2.26), Anointed Procession (-1.58), Pitiless Plunderer (-1.35), Lotho, Corrupt Shirriff (-0.96), Bastion of Remembrance (-0.71), Will of the Mardu (-0.71)

</details>