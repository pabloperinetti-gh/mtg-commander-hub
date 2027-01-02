# Reporte Ejecutivo 3 Capas — Teval, the Balanced Scale

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **25.0%** en Forge 4v4 por **+$2623.11** de diferencia (Score 85/100 vs 81/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (71.1%)** (con protección en mano: **~7 de cada 10 partidas (65.8%)**; turno letal promedio: **T6.91**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.4%)** (retraso medio **0.19 turnos**, **36 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (86.1%)** (re-cast comandante **90.8%**, sobrevivís wipes **20.7%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.03 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **25.0%** (4/16) · Δ=-6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **64.5/100** (DFCs=1, Shuffles=10, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$114.43**.
- **Track Budget:** **$459.33** | Score **81/100** | Cierre T7 **57.5%** | Resiliencia **81.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · **32 partidas Forge 4v4** · **83.29 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Teval, the Balanced Scale**) protegiendo el primer motor clave (MVPs de mayor impacto: **Insidious Roots, Deathrite Shaman, The Scarab God, Gravecrawler**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **68.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**26.2%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Sylvan Library | Waste Not | +2.47 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Archdruid's Charm | +2.26 | Muy alta (>99%) | 99.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Malakir Rebirth // Malakir Mire | +1.45 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Craterhoof Behemoth | Insidious Fungus | +0.54 | Baja / ruido | 81.6% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Heritage Reclamation | +0.08 | Baja / ruido | 28.4% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.83 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Kheru Goldkeeper | -3.12 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Stinkweed Imp | -3.52 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `594` vars (47.9 ms) · Corpus `10 Mox + 28 Arch (887 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 23.2 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 8.14 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 48.14 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 401.95 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.75 s | Markdown + Chat Summary + Role-Paired Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$114.43` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `2.63` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.658`, Louvain Q=`0.1943`, Compression=`0.54`, CES=`1.39`
- **Top MVPs (Ablation):** Insidious Roots (13.19), Deathrite Shaman (12.95), The Scarab God (10.26), Gravecrawler (9.45), Uro, Titan of Nature's Wrath (9.31), Phyrexian Reclamation (8.06)
- **Bottom Proactive Watchlist:** Victimize (0.25), Toxic Deluge (0.25), Golgari Charm (0.37), Colossal Grave-Reaver (0.67), Abrupt Decay (0.8), Deadly Rollick (0.8)

</details>