# Reporte Ejecutivo 3 Capas — Sythis, Harvest's Hand

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **18.75%** vs Budget **6.25%** en Forge 4v4 por **+$758.68** de diferencia (Score 89/100 vs 87/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **89/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (70.0%)** (con protección en mano: **~6 de cada 10 partidas (63.6%)**; turno letal promedio: **T6.91**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.7%)** (retraso medio **0.18 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (92.9%)** (re-cast comandante **97.9%**, sobrevivís wipes **20.8%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.0 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **6.25%** (1/16) · Δ=-12.5 pp (p=0.5996).
- **Experiencia en mesa física:** Fricción **65.5/100** (DFCs=3, Shuffles=9, Contadores=3) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$40.84**.
- **Track Budget:** **$470.56** | Score **87/100** | Cierre T7 **46.6%** | Resiliencia **89.8%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · **32 partidas Forge 4v4** · **74.36 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Sythis, Harvest's Hand**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Craterhoof Behemoth, Beastmaster Ascension, Brightglass Gearhulk**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **90.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**21** permanentes) · dependencia de cementerio (**3.1%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Rath | Your Temple Is Under Attack | +3.36 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Rath | Return to Nature | +3.23 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Rath | Winds of Abandon | +2.38 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Selfless Spirit | Argothian Enchantress | +1.19 | Muy alta (>99%) | 100% |
| Pendiente | `BRITTLE_SIDEGRADE` | Winds of Rath | Kozilek's Command | +0.69 | Muy alta (>99%) | 71.4% |
| Pendiente | `SIDEGRADE` | Hall of Heliod's Generosity | War Room | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Hall of Heliod's Generosity | Bonders' Enclave | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Hall of Heliod's Generosity | Stardew Valley | +0.00 | Baja / ruido · ⚠️ colisión bucket | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `462` vars (54 ms) · Corpus `10 Mox + 0 Arch (638 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 26.79 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 13.16 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 30.85 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 363.53 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.71 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.98 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$40.84` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `2.11` | **U_max:** `2` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.737`, Louvain Q=`0.1854`, Compression=`0.61`, CES=`0.7`
- **Top MVPs (Ablation):** Finale of Devastation (18.33), Craterhoof Behemoth (14.25), Beastmaster Ascension (12.92), Brightglass Gearhulk (11.34), Elspeth, Storm Slayer (9.45), Idyllic Tutor (8.95)
- **Bottom Proactive Watchlist:** Winds of Rath (-3.56), The Battle of Bywater (-1.04), Seal of Primordium (-0.52), Darksteel Mutation (-0.26), All That Glitters (-0.26), Hall of Heliod's Generosity (-0.2)

</details>