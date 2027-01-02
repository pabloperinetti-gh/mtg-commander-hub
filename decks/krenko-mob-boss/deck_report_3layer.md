# Reporte Ejecutivo 3 Capas — Krenko, Mob Boss

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **25.0%** vs Budget **12.5%** en Forge 4v4 por **+$107.91** de diferencia (Score 85/100 vs 85/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (60.8%)** (con protección en mano: **~4 de cada 10 partidas (40.5%)**; turno letal promedio: **T7.19**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.5%)** (retraso medio **0.14 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.8%)** (re-cast comandante **86.2%**, sobrevivís wipes **9.2%**).
- **Partidas 4v4 reales en MTG Forge:** **25.0% de victorias** (4/16 vs 25% base · ~4.47 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **25.0%** (4/16) vs Budget **12.5%** (2/16) · Δ=-12.5 pp (p=0.6539).
- **Experiencia en mesa física:** Fricción **47/100** (DFCs=6, Shuffles=3, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$34.89**.
- **Track Budget:** **$463.47** | Score **85/100** | Cierre T7 **60.8%** | Resiliencia **81.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,500,000 manos simuladas** · **32 partidas Forge 4v4** · **122.39 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.14` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Krenko, Mob Boss**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Rundvelt Hordemaster, Skirk Prospector, Stone of Erech**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **64.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**4**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Battle Squadron | Goblin Welder | +2.57 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Scavenger Grounds | Barbarian Ring | +1.32 | Muy alta (>99%) | 100% |
| Pendiente | `BRITTLE_SIDEGRADE` | Vandalblast | Overload | +0.88 | Muy alta (>99%) | 82% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Hanweir Battlements | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Fountainport | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Wasteland | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Strip Mine | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Scavenger Grounds | Urza's Saga | -5.36 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `480` vars (54.9 ms) · Corpus `10 Mox + 22 Arch (776 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 20.5 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.55 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.04 s | Upgrades applied -> auto_20261231_215658.txt |
| Final Deep Validation | `OK` | 20.5 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 64.32 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 373.9 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 1.06 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.13 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$34.89` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[10.2, 49.5]`
- **Karsten Delta:** `1.66` | **U_max:** `6` | **Colorless Headroom:** `3` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.658`, Louvain Q=`0.0929`, Compression=`0.56`, CES=`2.78`
- **Top MVPs (Ablation):** Sol Ring (14.96), Rundvelt Hordemaster (13.24), Skirk Prospector (11.23), Stone of Erech (11.18), Skullclamp (10.77), Dark-Dweller Oracle (9.68)
- **Bottom Proactive Watchlist:** Den of the Bugbear (-1.06), Battle Hymn (-0.44), Mithril Coat (-0.14), Deflecting Swat (-0.09), Chaos Warp (-0.01), War Room (0)

</details>