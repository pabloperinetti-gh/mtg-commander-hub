# Reporte Ejecutivo 3 Capas — Anikthea, Hand of Erebos

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **31.25%** vs Unlimited **18.75%**, p=0.6851). **Conviene empezar por Budget ($467.63) y ahorrar $2061.32** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (36.2%)** (con protección en mano: **~3 de cada 10 partidas (29.6%)**; turno letal promedio: **T7.83**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.3%)** (retraso medio **0.28 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~6 de cada 10 partidas (64.8%)** (re-cast comandante **74.3%**, sobrevivís wipes **13.4%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.05 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **31.25%** (5/16) · Δ=12.5 pp (p=0.6851).
- **Experiencia en mesa física:** Fricción **80/100** (DFCs=4, Shuffles=10, Contadores=4) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$56.34**.
- **Track Budget:** **$467.63** | Score **81/100** | Cierre T7 **29%** | Resiliencia **61.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · **32 partidas Forge 4v4** · **68.24 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.28` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Anikthea, Hand of Erebos**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Akroma's Will, Sol Ring, Weaver of Harmony**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `14` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **80.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**10.6%**) · respuestas a tierras molestas (**4**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Unmarked Grave | Return to Nature | +0.22 | Baja / ruido | 48% |
| Pendiente | `SIDEGRADE` | Unmarked Grave | Heritage Reclamation | +0.11 | Baja / ruido | 33.8% |
| Pendiente | `SIDEGRADE` | Delighted Halfling | Erebos, Bleak-Hearted | -0.61 | Baja / ruido | 0.2% |
| Pendiente | `REGRESSION` | Delighted Halfling | Loran of the Third Path | -1.45 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Unmarked Grave | Kozilek's Command | -2.16 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delighted Halfling | Aryel, Knight of Windgrace | -2.92 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delighted Halfling | Dion, Bahamut's Dominant // Bahamut, Warden of Light | -5.16 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delighted Halfling | Sauron, the Necromancer | -5.66 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `466` vars (78.2 ms) · Corpus `10 Mox + 0 Arch (647 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.63 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.25 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 16.62 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.34 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 373.93 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.67 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.88 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$56.34` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `0.3` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.767`, Louvain Q=`0.1596`, Compression=`0.52`, CES=`1.41`
- **Top MVPs (Ablation):** Deathrite Shaman (21.07), Akroma's Will (17.41), Sol Ring (13.48), Weaver of Harmony (10.77), Delighted Halfling (7.74), Avacyn's Pilgrim (7.4)
- **Bottom Proactive Watchlist:** Doubling Season (-2.37), Malevolent Rumble (-1.85), Anointed Procession (-0.78), Replenish (-0.74), Renewed Solidarity (-0.69), Parallel Lives (-0.54)

</details>