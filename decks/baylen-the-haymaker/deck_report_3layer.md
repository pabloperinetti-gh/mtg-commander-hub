# Reporte Ejecutivo 3 Capas — Baylen, the Haymaker

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$462.21** ahorra **$1972.29** frente a Unlimited **$2434.50** manteniendo Score **82/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~9 de cada 10 partidas (88.2%)** (con protección en mano: **~8 de cada 10 partidas (75.6%)**; turno letal promedio: **T6.24**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.1%)** (retraso medio **0.16 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (92.3%)** (re-cast comandante **92.7%**, sobrevivís wipes **16.5%**).
- **Experiencia en mesa física:** Fricción **54/100** (DFCs=2, Shuffles=9, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$54.47**.
- **Track Budget:** **$462.21** | Score **82/100** | Cierre T7 **83.9%** | Resiliencia **94.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **201.86 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Baylen, the Haymaker**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Warleader's Call, Finale of Devastation, Exotic Orchard**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **18.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Jaheira, Friend of the Forest | Finneas, Ace Archer | +2.56 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Jaheira, Friend of the Forest | Bugenhagen, Wise Elder | +1.93 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `SIDEGRADE` | Eladamri's Call | Veil of Summer | +0.42 | Baja / ruido | 64.2% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Jaheira, Friend of the Forest | Loran of the Third Path | +0.42 | Alta (>95%) | 93% |
| ✓ Aplicado | `SIDEGRADE` | Jaheira, Friend of the Forest | Legolas Greenleaf | +0.34 | Baja / ruido | 85.8% |
| Pendiente | `SIDEGRADE` | Jaheira, Friend of the Forest | Sunstar Lightsmith | +0.33 | Baja / ruido | 79.8% |
| Pendiente | `SIDEGRADE` | Jaheira, Friend of the Forest | Okoye, Mighty and Adored | +0.29 | Baja / ruido | 73.6% |
| Pendiente | `SIDEGRADE` | Jaheira, Friend of the Forest | Setessan Champion | +0.14 | Baja / ruido | 22.6% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `580` vars (156.7 ms) · Corpus `10 Mox + 0 Arch (766 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 46.76 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.04 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.13 s | Upgrades applied -> auto_20270101_213546.txt |
| Final Deep Validation | `OK` | 50.91 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 89.99 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `SKIPPED` | 0 s | CompareForgeAB not requested |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$54.47` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.22` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.618`, Louvain Q=`0.1623`, Compression=`0.44`, CES=`0.71`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (7.08), Warleader's Call (5.84), Finale of Devastation (5.81), Exotic Orchard (5.25), Savannah (5.08), Flawless Maneuver (5)
- **Bottom Proactive Watchlist:** Anointed Procession (-1.77), Parallel Lives (-1.77), Second Harvest (-1.49), Farmer Cotton (-1.22), Wildfire Awakener (-0.76), Springleaf Parade (-0.6)

</details>