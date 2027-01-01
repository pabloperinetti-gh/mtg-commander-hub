# Reporte Ejecutivo 3 Capas — Lathril, Blade of the Elves

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$470.40** ahorra **$951.20** frente a Unlimited **$1421.60** manteniendo Score **82/100** (Δ +2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (71.8%)** (con protección en mano: **~4 de cada 10 partidas (40.7%)**; turno letal promedio: **T6.74**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (82.5%)** (retraso medio **0.26 turnos**, **36 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.6%)** (re-cast comandante **78.7%**, sobrevivís wipes **5.7%**).
- **Experiencia en mesa física:** Fricción **82.5/100** (DFCs=7, Shuffles=9, Contadores=4) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$57.67**.
- **Track Budget:** **$470.4** | Score **82/100** | Cierre T7 **64.4%** | Resiliencia **76.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **229.93 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.26` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Lathril, Blade of the Elves**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Sol Ring, Skullclamp, Ezuri, Renegade Leader**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`9` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **75.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**6** permanentes) · dependencia de cementerio (**2.9%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Witherbloom Charm | +2.28 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Collective Resistance | +2.26 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Return to Nature | +2.22 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Heritage Reclamation | +2.16 | Muy alta (>99%) | 99.6% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Tyvar, Jubilant Brawler | Freyalise, Llanowar's Fury | +1.85 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Archdruid's Charm | +1.04 | Muy alta (>99%) | 94.8% |
| ✓ Aplicado | `SIDEGRADE` | Evendo, Waking Haven | Nykthos, Shrine to Nyx | +0.15 | Baja / ruido | 39.6% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.37 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `464` vars (243 ms) · Corpus `10 Mox + 0 Arch (690 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 20.01 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 17.73 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.28 s | Upgrades applied -> auto_20270101_004526.txt |
| Final Deep Validation | `OK` | 25.13 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 163.67 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$57.67` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.94` | **U_max:** `0` | **Colorless Headroom:** `-3` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.769`, Louvain Q=`0.1646`, Compression=`0.54`, CES=`2.36`
- **Top MVPs (Ablation):** Deathrite Shaman (13.18), Sol Ring (9.08), Skullclamp (9.04), Ezuri, Renegade Leader (8.55), Heritage Druid (8.19), Leaf-Crowned Visionary (7.6)
- **Bottom Proactive Watchlist:** Kindred Dominance (-2.1), Elven Ambush (-0.44), Selfless Safewright (-0.07), Wirewood Lodge (0), Pact of the Serpent (0.05), Golgari Charm (0.15)

</details>