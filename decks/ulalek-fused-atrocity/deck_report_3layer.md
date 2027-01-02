# Reporte Ejecutivo 3 Capas — Ulalek, Fused Atrocity

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **18.75%** vs Unlimited **18.75%**, p=1.0). **Conviene empezar por Budget ($477.40) y ahorrar $2128.92** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **87/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (35.3%)** (con protección en mano: **~3 de cada 10 partidas (28.8%)**; turno letal promedio: **T7.87**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.8%)** (retraso medio **0.17 turnos**, **40 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (73.6%)** (re-cast comandante **92.8%**, sobrevivís wipes **19.8%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~4.78 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **18.75%** (3/16) · Δ=0.0 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **50.5/100** (DFCs=3, Shuffles=6, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$116.89**.
- **Track Budget:** **$477.4** | Score **82/100** | Cierre T7 **33.4%** | Resiliencia **72.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,980,000 manos simuladas** · **32 partidas Forge 4v4** · **61.66 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Ulalek, Fused Atrocity**) protegiendo el primer motor clave (MVPs de mayor impacto: **Azlask, the Swelling Scourge, It That Heralds the End, Sol Ring, Emrakul's Messenger**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`15` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **68.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**19** permanentes) · dependencia de cementerio (**3.2%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `REGRESSION` | Farseek | Eldrazi Confluence | -1.58 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Farseek | Resculpt | -1.58 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Farseek | Path to Exile | -1.58 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Farseek | Vandalblast | -2.07 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Farseek | Warping Wail | -2.53 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Anticausal Vestige | Ulamog's Nullifier | -2.78 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delighted Halfling | Emrakul, the Exigent Doom | -5.56 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delighted Halfling | Ulamog, the Infinite Gyre | -6.14 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `559` vars (35.8 ms) · Corpus `10 Mox + 34 Arch (884 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.23 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.12 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 14.52 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 24.55 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 372.11 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.6 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.78 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$116.89` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `1.41` | **U_max:** `7` | **Colorless Headroom:** `5` | **F2F T7:** `0.02%`
- **Grafo de Sinergia:** PPR connected=`0.734`, Louvain Q=`0.1814`, Compression=`0.75`, CES=`1.39`
- **Top MVPs (Ablation):** Azlask, the Swelling Scourge (15.13), It That Heralds the End (14.52), Sol Ring (14.06), Emrakul's Messenger (12.72), Akroma's Will (12.23), Forsaken Monument (10.71)
- **Bottom Proactive Watchlist:** All Is Dust (-2.87), Ugin, Eye of the Storms (-2.66), Cascade Bluffs (-1.87), Sulfurous Springs (-1.67), Secluded Courtyard (-1.66), Unclaimed Territory (-1.66)

</details>