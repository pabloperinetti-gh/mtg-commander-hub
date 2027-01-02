# Reporte Ejecutivo 3 Capas — Dina, Essence Brewer

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **18.75%** vs Budget **12.5%** en Forge 4v4 por **+$748.33** de diferencia (Score 88/100 vs 87/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **88/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (78.9%)** (con protección en mano: **~6 de cada 10 partidas (60.7%)**; turno letal promedio: **T6.63**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.7%)** (retraso medio **0.18 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (93.3%)** (re-cast comandante **94.1%**, sobrevivís wipes **5.2%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.22 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **12.5%** (2/16) · Δ=-6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **99.5/100** (DFCs=7, Shuffles=10, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$53.85**.
- **Track Budget:** **$466.14** | Score **87/100** | Cierre T7 **74.5%** | Resiliencia **93%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · **32 partidas Forge 4v4** · **99.6 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Dina, Essence Brewer**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Stensian Sanguinist // Exsanguinate, Blood Artist**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`6` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **80.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**10.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Susur Secundi, Void Altar | +1.41 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Phyrexian Tower | +1.35 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Yargle and Multani | Priest of Forgotten Gods | +1.10 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | High Market | +0.52 | Muy alta (>99%) | 96.8% |
| Pendiente | `REGRESSION` | Yargle and Multani | Rankle, Master of Pranks | -1.85 | Muy alta (>99%) | 0% |
| ✓ Aplicado | `REGRESSION` | Yargle and Multani | Nakia, Wakandan Operative | -1.93 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Yargle and Multani | Skyclave Shadowcat | -2.30 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Yargle and Multani | Yawgmoth, Thran Physician | -2.77 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `401` vars (37.3 ms) · Corpus `10 Mox + 0 Arch (594 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.57 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.21 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.28 s | Upgrades applied -> auto_20270101_004817.txt |
| Final Deep Validation | `OK` | 29.2 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.89 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 368.48 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 1.75 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.75 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$53.85` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `1.61` | **U_max:** `3` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.805`, Louvain Q=`0.1767`, Compression=`0.53`, CES=`0.71`
- **Top MVPs (Ablation):** Deathrite Shaman (14.94), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (9.94), Stensian Sanguinist // Exsanguinate (8.9), Blood Artist (8.12), Defiling Daemogoth (8.1), Blossoming Bogbeast (8.02)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-3.32), Pest Infestation (-1.74), Culling Ritual (-0.96), Kami of Whispered Hopes (-0.76), Cauldron of Essence (-0.7), Underground Mortuary (-0.63)

</details>