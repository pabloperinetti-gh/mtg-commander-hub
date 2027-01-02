# Reporte Ejecutivo 3 Capas — Wilhelt, the Rotcleaver

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **18.75%** vs Unlimited **12.5%**, p=1.0). **Conviene empezar por Budget ($466.43) y ahorrar $1603.48** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (70.6%)** (con protección en mano: **~7 de cada 10 partidas (66.8%)**; turno letal promedio: **T7**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.2%)** (retraso medio **0.18 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.2%)** (re-cast comandante **93.1%**, sobrevivís wipes **16.4%**).
- **Partidas 4v4 reales en MTG Forge:** **12.5% de victorias** (2/16 vs 25% base · ~5.41 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **12.5%** (2/16) vs Budget **18.75%** (3/16) · Δ=6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **80.5/100** (DFCs=7, Shuffles=9, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$119.23**.
- **Track Budget:** **$460.31** | Score **84/100** | Cierre T7 **75.1%** | Resiliencia **91.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · **32 partidas Forge 4v4** · **146.83 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Wilhelt, the Rotcleaver**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, The Scarab God, Gravecrawler**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **70%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**13** permanentes) · dependencia de cementerio (**16.4%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Patriarch's Bidding | Essence Flux | +3.36 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Patriarch's Bidding | Arcane Denial | +3.25 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Lazotep Quarry | +2.42 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Patriarch's Bidding | Fake Your Own Death | +1.78 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Three Tree City | +1.70 | Muy alta (>99%) | 100% |
| Pendiente | `BRITTLE_SIDEGRADE` | Patriarch's Bidding | Kozilek's Command | +1.03 | Muy alta (>99%) | 84.2% |
| Pendiente | `SIDEGRADE` | Patriarch's Bidding | Hela's Arcanum | +0.02 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Sidisi, Undead Vizier | Mikaeus, the Unhallowed | -0.75 | Muy alta (>99%) | 4.6% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `454` vars (105.5 ms) · Corpus `10 Mox + 9 Arch (708 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 33.26 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 16.28 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.23 s | Upgrades applied -> auto_20270101_010151.txt |
| Final Deep Validation | `OK` | 41.49 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 50.57 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 384.6 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.85 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.1 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$119.23` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[3.5, 36.0]`
- **Karsten Delta:** `1.97` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.762`, Louvain Q=`0.1749`, Compression=`0.53`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (18.54), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (11.77), The Scarab God (10.45), Gravecrawler (9.68), Dark Ritual (8.87), Skullclamp (8.33)
- **Bottom Proactive Watchlist:** Undercity Sewers (-4.64), Living Death (-4.42), The Meathook Massacre (-4.34), Sunken Hollow (-2.66), Agadeem's Awakening // Agadeem, the Undercrypt (-1.83), Noxious Ghoul (-1.04)

</details>