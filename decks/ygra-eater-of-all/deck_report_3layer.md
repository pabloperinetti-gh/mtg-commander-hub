# Reporte Ejecutivo 3 Capas — Ygra, Eater of All

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **50.0%** vs Budget **18.75%** en Forge 4v4 por **+$697.01** de diferencia (Score 86/100 vs 83/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (65.0%)** (con protección en mano: **~5 de cada 10 partidas (53.8%)**; turno letal promedio: **T6.89**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.5%)** (retraso medio **0.17 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.1%)** (re-cast comandante **77.7%**, sobrevivís wipes **7.2%**).
- **Partidas 4v4 reales en MTG Forge:** **50.0% de victorias** (8/16 vs 25% base · ~4.91 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **50.0%** (8/16) vs Budget **18.75%** (3/16) · Δ=-31.25 pp (p=0.1351).
- **Experiencia en mesa física:** Fricción **75/100** (DFCs=8, Shuffles=9, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$51.94**.
- **Track Budget:** **$466.91** | Score **83/100** | Cierre T7 **51.9%** | Resiliencia **75%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · **32 partidas Forge 4v4** · **84.37 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Ygra, Eater of All**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Night of the Sweets' Revenge, Return of the Wildspeaker, Thornvault Forager**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `16` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **75.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Jaheira, Friend of the Forest | Ravenous Squirrel | +5.07 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Jaheira, Friend of the Forest | Greta, Sweettooth Scourge | +2.33 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Jaheira, Friend of the Forest | Shard of the Void Dragon | -0.02 | Baja / ruido | 11.6% |
| Pendiente | `REGRESSION` | Jaheira, Friend of the Forest | Chatterfang, Squirrel General | -0.48 | Alta (>95%) | 0% |
| ✓ Aplicado | `REGRESSION` | Culling Ritual | Hela's Arcanum | -1.33 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jaheira, Friend of the Forest | Valgavoth, Terror Eater | -1.75 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jaheira, Friend of the Forest | Pitiless Plunderer | -2.19 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jaheira, Friend of the Forest | Experimental Confectioner | -2.98 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `492` vars (41.5 ms) · Corpus `10 Mox + 0 Arch (716 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.41 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.51 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.53 s | Upgrades applied -> auto_20270101_005042.txt |
| Final Deep Validation | `OK` | 21.27 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 29.85 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 376.7 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.81 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.04 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.94` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[28.0, 72.0]`
- **Karsten Delta:** `2.63` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.718`, Louvain Q=`0.1482`, Compression=`0.76`, CES=`1.4`
- **Top MVPs (Ablation):** Deathrite Shaman (15.99), Night of the Sweets' Revenge (14.67), Return of the Wildspeaker (13.6), Thornvault Forager (13.44), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (13.33), Marionette Apprentice (9.29)
- **Bottom Proactive Watchlist:** Hela's Arcanum (-2.51), Creeping Corrosion (-1.67), Ninja Pizza (-1.41), Season of Gathering (-1.32), Fade from History (-1.23), Pest Infestation (-1.15)

</details>