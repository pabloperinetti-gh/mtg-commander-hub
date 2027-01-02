# Reporte Ejecutivo 3 Capas — Atraxa, Praetors' Voice

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **18.75%** vs Unlimited **0.0%**, p=0.2258). **Conviene empezar por Budget ($461.68) y ahorrar $4362.59** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (48.3%)** (con protección en mano: **~4 de cada 10 partidas (39.8%)**; turno letal promedio: **T7.52**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.5%)** (retraso medio **0.27 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (73.5%)** (re-cast comandante **87.7%**, sobrevivís wipes **14.8%**).
- **Partidas 4v4 reales en MTG Forge:** **0.0% de victorias** (0/16 vs 25% base · ~4.97 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **0.0%** (0/16) vs Budget **18.75%** (3/16) · Δ=18.75 pp (p=0.2258).
- **Experiencia en mesa física:** Fricción **89.5/100** (DFCs=3, Shuffles=9, Contadores=5) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$50**.
- **Track Budget:** **$461.68** | Score **81/100** | Cierre T7 **39.1%** | Resiliencia **70.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · **32 partidas Forge 4v4** · **88.48 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.27` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Atraxa, Praetors' Voice**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Akroma's Will, Beastmaster Ascension, Rishkar, Peema Renegade**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **76.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**4**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Vigorbloom Charm | +1.58 | Muy alta (>99%) | 98.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Veil of Summer | +1.38 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Return to Nature | +0.90 | Muy alta (>99%) | 98.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Heritage Reclamation | +0.82 | Muy alta (>99%) | 96.2% |
| Pendiente | `BRITTLE_SIDEGRADE` | Bloom Tender | Liesa, Forgotten Archangel | +0.61 | Alta (>95%) | 83.2% |
| Pendiente | `REGRESSION` | Bloom Tender | Summon: Bahamut | -0.67 | Alta (>95%) | 0.8% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.54 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Bloom Tender | Archon of Cruelty | -2.78 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `538` vars (59.5 ms) · Corpus `10 Mox + 0 Arch (760 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.28 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.29 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.79 s | Upgrades applied -> auto_20270102_025040.txt |
| Final Deep Validation | `OK` | 14.75 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 50.24 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 364.14 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.6 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.82 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$50` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[0.0, 19.4]`
- **Karsten Delta:** `2.06` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.04%`
- **Grafo de Sinergia:** PPR connected=`0.699`, Louvain Q=`0.1707`, Compression=`0.53`, CES=`0.71`
- **Top MVPs (Ablation):** Deathrite Shaman (15.65), Akroma's Will (15.39), Beastmaster Ascension (14.64), Rishkar, Peema Renegade (12.74), Shalai, Voice of Plenty (11.28), Esper Sentinel (10.68)
- **Bottom Proactive Watchlist:** Inexorable Tide (-3.15), Doubling Season (-2.25), Ouroboroid (-0.27), Branching Evolution (-0.25), Winds of Abandon (0.51), Managorger Hydra (0.93)

</details>