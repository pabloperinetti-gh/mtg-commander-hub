# Reporte Ejecutivo 3 Capas — Giada, Font of Hope

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **18.75%** en Forge 4v4 por **+$337.20** de diferencia (Score 88/100 vs 87/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **88/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (76.8%)** (con protección en mano: **~6 de cada 10 partidas (61.3%)**; turno letal promedio: **T6.72**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (94.4%)** (retraso medio **0.08 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (91.8%)** (re-cast comandante **94.7%**, sobrevivís wipes **20.5%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.22 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **18.75%** (3/16) · Δ=-12.5 pp (p=0.6851).
- **Experiencia en mesa física:** Fricción **49.5/100** (DFCs=5, Shuffles=4, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$48.64**.
- **Track Budget:** **$469.79** | Score **87/100** | Cierre T7 **67.3%** | Resiliencia **89.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,500,000 manos simuladas** · **32 partidas Forge 4v4** · **437.9 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.08` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Giada, Font of Hope**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Esper Sentinel, Archaeomancer's Map, Battle Angels of Tyr**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **59.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**4.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Fateful Absence | +1.06 | Muy alta (>99%) · ⚠️ colisión bucket | 93.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Erode | +1.06 | Muy alta (>99%) · ⚠️ colisión bucket | 92.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Starfield Shepherd | Inspiring Overseer | +0.67 | Muy alta (>99%) | 97.2% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Bonders' Enclave | +0.00 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Starfield Shepherd | Aurelia's Vindicator | -0.31 | Baja / ruido | 0.6% |
| Pendiente | `REGRESSION` | Starfield Shepherd | Metropolis Reformer | -0.37 | Alta (>95%) | 1.2% |
| Pendiente | `REGRESSION` | Starfield Shepherd | Angel of Finality | -0.59 | Muy alta (>99%) | 0.2% |
| Pendiente | `REGRESSION` | Mother of Runes | Sunblast Angel | -1.22 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `525` vars (25 ms) · Corpus `120 Mox + 130 Arch (908 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 12.49 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.22 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 23.34 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 391.03 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.55 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.74 s | Zero-CDN v9.5.0 HTML |
| Publish Static Hub | `OK` | 0.72 s | Local Hub Built |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$48.64` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `-1.1` | **U_max:** `7` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.662`, Louvain Q=`0.1381`, Compression=`0.56`, CES=`5.25`
- **Top MVPs (Ablation):** Sol Ring (10.26), Esper Sentinel (8.03), Archaeomancer's Map (7.26), Battle Angels of Tyr (6.44), Wayfarer's Bauble (5.93), Firemane Commando (5.71)
- **Bottom Proactive Watchlist:** Final Showdown (-1.29), Galadriel's Dismissal (-0.23), Split Up (-0.18), Urza's Incubator (-0.08), Scavenger Grounds (0), War Room (0)

</details>