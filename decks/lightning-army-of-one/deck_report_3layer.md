# Reporte Ejecutivo 3 Capas — Lightning, Army of One

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **18.75%** en Forge 4v4 por **+$998.95** de diferencia (Score 84/100 vs 83/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (63.1%)** (con protección en mano: **~6 de cada 10 partidas (55.2%)**; turno letal promedio: **T6.97**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.6%)** (retraso medio **0.12 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (86.5%)** (re-cast comandante **94.2%**, sobrevivís wipes **12.2%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~4.88 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **18.75%** (3/16) · Δ=-12.5 pp (p=0.6851).
- **Experiencia en mesa física:** Fricción **68.5/100** (DFCs=5, Shuffles=10, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$39.52**.
- **Track Budget:** **$468.65** | Score **83/100** | Cierre T7 **67%** | Resiliencia **89.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · **32 partidas Forge 4v4** · **94.41 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.12` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Lightning, Army of One**) protegiendo el primer motor clave (MVPs de mayor impacto: **Aurelia, the Warleader, Karlach, Fury of Avernus, Cloud, Midgar Mercenary, Ragavan, Nimble Pilferer**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **61%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**22** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Kediss, Emberclaw Familiar | Everett K. Ross, Hapless Attaché | +6.63 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Duelist's Heritage | Spiritual Focus | +4.05 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Duelist's Heritage | Gleaming Splendor | +3.80 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Fiery Confluence | Overload | +2.15 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Duelist's Heritage | Convalescent Care | +1.73 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Fiery Confluence | Dismantling Wave | +1.66 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `SIDEGRADE` | Boros Signet | Sword of Fire and Ice | +0.11 | Baja / ruido | 30.6% |
| Pendiente | `REGRESSION` | Fiery Confluence | Kozilek's Command | -0.42 | Alta (>95%) | 7.6% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `714` vars (58.1 ms) · Corpus `10 Mox + 37 Arch (1067 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 20.42 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.87 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.89 s | Upgrades applied -> auto_20270101_210839.txt |
| Final Deep Validation | `OK` | 25.58 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 31.74 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 377.55 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.81 s | Markdown + Chat Summary + Role-Paired Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$39.52` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `1.68` | **U_max:** `4` | **Colorless Headroom:** `4` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.766`, Louvain Q=`0.189`, Compression=`0.63`, CES=`0.7`
- **Top MVPs (Ablation):** Aurelia, the Warleader (18.53), Karlach, Fury of Avernus (11.27), Cloud, Midgar Mercenary (11.25), Ragavan, Nimble Pilferer (10.9), Cid, Freeflier Pilot (9.99), Stoneforge Mystic (9.91)
- **Bottom Proactive Watchlist:** Embercleave (-2.44), Mjölnir, Hammer of Thor (-2), Deflecting Swat (-1.22), The Reaver Cleaver (-0.95), Swiftfoot Boots (-0.87), Sword of Feast and Famine (-0.82)

</details>