# Reporte Ejecutivo 3 Capas — Kalitas, Traitor of Ghet

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **25.0%** en Forge 4v4 por **+$468.93** de diferencia (Score 86/100 vs 85/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (49.8%)** (con protección en mano: **~3 de cada 10 partidas (34.1%)**; turno letal promedio: **T7.51**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.9%)** (retraso medio **0.11 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (81.5%)** (re-cast comandante **90.8%**, sobrevivís wipes **1.6%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.47 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **25.0%** (4/16) · Δ=-6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **54/100** (DFCs=6, Shuffles=2, Contadores=3) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$64.76**.
- **Track Budget:** **$474.79** | Score **85/100** | Cierre T7 **50.9%** | Resiliencia **82.8%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,480,000 manos simuladas** · **32 partidas Forge 4v4** · **88.49 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.11` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Kalitas, Traitor of Ghet**) protegiendo el primer motor clave (MVPs de mayor impacto: **Gravecrawler, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Cemetery Reaper, Priest of Forgotten Gods**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`5` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **73.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**13** permanentes) · dependencia de cementerio (**13.6%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Lake of the Dead | +1.47 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Cabal Stronghold | +1.47 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | War Room | +0.42 | Alta (>95%) · ⚠️ colisión bucket | 97.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Reliquary Tower | +0.42 | Alta (>95%) · ⚠️ colisión bucket | 96.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Hostile Hostel // Creeping Inn | +0.42 | Alta (>95%) · ⚠️ colisión bucket | 97.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | High Market | +0.42 | Alta (>95%) · ⚠️ colisión bucket | 98.4% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Westvale Abbey // Ormendahl, Profane Prince | +0.42 | Alta (>95%) · ⚠️ colisión bucket | 98% |
| Pendiente | `REGRESSION` | Bojuka Bog | Cabal Coffers | -4.28 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `639` vars (74.2 ms) · Corpus `10 Mox + 32 Arch (1104 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.99 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.07 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.5 s | Upgrades applied -> auto_20270101_003247.txt |
| Final Deep Validation | `OK` | 19.49 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 37.06 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 377.8 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.66 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.84 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$64.76` (`parametric_corr_ewma`) | Forge Cobertura=`PARTIAL_SPOILERS` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `0.8` | **U_max:** `2` | **Colorless Headroom:** `1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.722`, Louvain Q=`0.1684`, Compression=`0.66`, CES=`1.41`
- **Top MVPs (Ablation):** Gravecrawler (20.58), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (15.42), Cemetery Reaper (14.71), Priest of Forgotten Gods (12.88), Twilight Prophet (12.68), Sol Ring (10.79)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-2.62), Flare of Malice (-1.4), Damnation (-1.22), Grave Pact (-1.04), Fake Your Own Death (-0.98), Wail of the Nim (-0.72)

</details>