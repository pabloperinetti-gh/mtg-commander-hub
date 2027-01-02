# Reporte Ejecutivo 3 Capas — Chatterfang, Squirrel General

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **18.75%** vs Budget **6.25%** en Forge 4v4 por **+$885.38** de diferencia (Score 89/100 vs 85/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **89/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (77.4%)** (con protección en mano: **~6 de cada 10 partidas (62.1%)**; turno letal promedio: **T6.57**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.5%)** (retraso medio **0.15 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (91.2%)** (re-cast comandante **93.2%**, sobrevivís wipes **7.8%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.08 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **6.25%** (1/16) · Δ=-12.5 pp (p=0.5996).
- **Experiencia en mesa física:** Fricción **84/100** (DFCs=6, Shuffles=10, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$54.26**.
- **Track Budget:** **$464.92** | Score **85/100** | Cierre T7 **70.3%** | Resiliencia **90.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · **32 partidas Forge 4v4** · **139.65 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.15` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Chatterfang, Squirrel General**) protegiendo el primer motor clave (MVPs de mayor impacto: **Camellia, the Seedmiser, Thornvault Forager, Deathrite Shaman, Finale of Devastation**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **55.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**13** permanentes) · dependencia de cementerio (**7.6%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Morbid Opportunist | Priest of Forgotten Gods | +3.83 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Plumb the Forbidden | Witherbloom Charm | +1.03 | Muy alta (>99%) | 97.2% |
| Pendiente | `BRITTLE_SIDEGRADE` | Plumb the Forbidden | Test of Courage | +0.44 | Alta (>95%) · ⚠️ colisión bucket | 58.6% |
| Pendiente | `BRITTLE_SIDEGRADE` | Plumb the Forbidden | Return to Nature | +0.44 | Alta (>95%) · ⚠️ colisión bucket | 57.8% |
| ✓ Aplicado | `SIDEGRADE` | Plumb the Forbidden | Pawpatch Formation | +0.38 | Baja / ruido | 55.4% |
| ✓ Aplicado | `REGRESSION` | Morbid Opportunist | Skyfisher Spider | -1.43 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Plumb the Forbidden | Force of Vigor | -2.06 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Plumb the Forbidden | Kozilek's Command | -2.84 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `536` vars (82.5 ms) · Corpus `10 Mox + 19 Arch (828 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 22.45 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 19.64 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.39 s | Upgrades applied -> auto_20261231_214840.txt |
| Final Deep Validation | `OK` | 28.45 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 62.36 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 373.94 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.91 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.17 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$54.26` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `3.09` | **U_max:** `1` | **Colorless Headroom:** `1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.711`, Louvain Q=`0.1246`, Compression=`0.63`, CES=`1.39`
- **Top MVPs (Ablation):** Camellia, the Seedmiser (43.42), Thornvault Forager (10.76), Deathrite Shaman (10.75), Finale of Devastation (9.59), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (9.49), Priest of Forgotten Gods (8.59)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-3.32), Culling Ritual (-0.43), Golgari Charm (-0.17), Cauldron of Essence (0.08), Parallel Lives (0.1), Tireless Provisioner (0.16)

</details>