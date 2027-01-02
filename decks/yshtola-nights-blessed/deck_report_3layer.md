# Reporte Ejecutivo 3 Capas — Y'shtola, Night's Blessed

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **18.75%** en Forge 4v4 por **+$2827.88** de diferencia (Score 84/100 vs 88/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (22.2%)** (con protección en mano: **~2 de cada 10 partidas (21.7%)**; turno letal promedio: **T8.29**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.1%)** (retraso medio **0.16 turnos**, **40 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (81.3%)** (re-cast comandante **94.8%**, sobrevivís wipes **51.7%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.25 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **18.75%** (3/16) · Δ=-12.5 pp (p=0.6851).
- **Experiencia en mesa física:** Fricción **61/100** (DFCs=6, Shuffles=6, Contadores=2) | Cartas de alto Salt: **3** | Volatilidad de precio 7d: **±$60.06**.
- **Track Budget:** **$465.9** | Score **88/100** | Cierre T7 **7.3%** | Resiliencia **58.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · **32 partidas Forge 4v4** · **82.21 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Y'shtola, Night's Blessed**) protegiendo el primer motor clave (MVPs de mayor impacto: **Vito, Thorn of the Dusk Rose, Enduring Tenacity, Aetherflux Reservoir, Torment of Hailfire**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **93.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**4.6%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Trouble in Pairs | Curiosity | +4.89 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Sygg, River Cutthroat | Esper Sentinel | +1.56 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Stock Up | Malakir Rebirth // Malakir Mire | +1.29 | Muy alta (>99%) | 99.8% |
| Pendiente | `SIDEGRADE` | Sygg, River Cutthroat | Faerie Mastermind | +0.30 | Baja / ruido | 79.4% |
| ✓ Aplicado | `SIDEGRADE` | Stock Up | Dawn's Truce | +0.01 | Baja / ruido | 4.4% |
| ✓ Aplicado | `REGRESSION` | Sygg, River Cutthroat | Venat, Heart of Hydaelyn // Hydaelyn, the Mothercrystal | -2.50 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sygg, River Cutthroat | Jin-Gitaxias // The Great Synthesis | -2.88 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sygg, River Cutthroat | Wan Shi Tong, Librarian | -3.44 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `486` vars (216.1 ms) · Corpus `10 Mox + 0 Arch (686 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 26.89 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.37 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.86 s | Upgrades applied -> auto_20270102_023233.txt |
| Final Deep Validation | `OK` | 16.97 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.09 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 374.44 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.59 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.81 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$60.06` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `0.53` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.933`, Louvain Q=`0.1706`, Compression=`0.64`, CES=`0.7`
- **Top MVPs (Ablation):** Vito, Thorn of the Dusk Rose (15.74), Enduring Tenacity (14.39), Aetherflux Reservoir (13.87), Torment of Hailfire (12.35), Exsanguinate (12.28), Sol Ring (11.23)
- **Bottom Proactive Watchlist:** Debt to the Deathless (-2.85), Dig Through Time (-2.52), Treasure Cruise (-2.13), Sea Gate Restoration // Sea Gate, Reborn (-0.79), Misdirection (-0.78), Quantum Misalignment (-0.6)

</details>