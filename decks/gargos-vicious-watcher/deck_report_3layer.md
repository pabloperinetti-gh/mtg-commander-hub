# Reporte Ejecutivo 3 Capas — Gargos, Vicious Watcher

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **37.5%** vs Budget **37.5%** en Forge 4v4 por **+$0.00** de diferencia (Score 84/100 vs 83/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (67.0%)** (con protección en mano: **~5 de cada 10 partidas (49.6%)**; turno letal promedio: **T6.87**).
- **Maná y curva:** jugás en curva en **~10 de cada 10 partidas (95.7%)** (retraso medio **0.05 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (74.6%)** (re-cast comandante **65.1%**, sobrevivís wipes **9.9%**).
- **Partidas 4v4 reales en MTG Forge:** **37.5% de victorias** (6/16 vs 25% base · ~5.08 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **37.5%** (6/16) vs Budget **37.5%** (6/16) · Δ=0.0 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **41.5/100** (DFCs=3, Shuffles=6, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$27.38**.
- **Track Budget:** **$489.63** | Score **83/100** | Cierre T7 **67%** | Resiliencia **74.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,360,000 manos simuladas** · **32 partidas Forge 4v4** · **85.26 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.05` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Gargos, Vicious Watcher**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Return of the Wildspeaker, End-Raze Forerunners, Craterhoof Behemoth**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `7` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **53%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `REGRESSION` | Overwhelming Stampede | Nature's Claim | -2.20 | Muy alta (>99%) · ⚠️ colisión bucket | 0.8% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Test of Courage | -2.20 | Muy alta (>99%) · ⚠️ colisión bucket | 0.8% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Return to Nature | -2.20 | Muy alta (>99%) · ⚠️ colisión bucket | 0.8% |
| Pendiente | `REGRESSION` | Arbor Elf | Summon: Bahamut | -2.39 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Khalni Ambush // Khalni Territory | -2.58 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Prizefight | -4.05 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Arbor Elf | Neverwinter Hydra | -4.74 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Kozilek's Command | -5.27 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `0` vars (0 ms) · Corpus `10 Mox + 27 Arch (776 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.79 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 9 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 24.62 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 28.75 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 369.05 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.8 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.02 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$27.38` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[18.5, 61.4]`
- **Karsten Delta:** `2.65` | **U_max:** `3` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.742`, Louvain Q=`0.1809`, Compression=`0.56`, CES=`3.39`
- **Top MVPs (Ablation):** Finale of Devastation (13.81), Return of the Wildspeaker (13.45), End-Raze Forerunners (10.46), Craterhoof Behemoth (10.06), Herd Heirloom (10.03), Selvala, Heart of the Wilds (9.47)
- **Bottom Proactive Watchlist:** Voracious Hydra (-1.45), Steelbane Hydra (-1.01), Goldvein Hydra (-0.97), Kalonian Hydra (-0.95), Primordial Hydra (-0.66), Nyxborn Hydra (-0.58)

</details>