# Reporte Ejecutivo 3 Capas — Blech, Loafing Pest

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **31.25%** vs Budget **12.5%** en Forge 4v4 por **+$650.86** de diferencia (Score 86/100 vs 86/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (46.5%)** (con protección en mano: **~3 de cada 10 partidas (32.4%)**; turno letal promedio: **T7.6**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (83.7%)** (retraso medio **0.24 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (71.9%)** (re-cast comandante **91.5%**, sobrevivís wipes **7.5%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.26 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **12.5%** (2/16) · Δ=-18.75 pp (p=0.3944).
- **Experiencia en mesa física:** Fricción **68/100** (DFCs=6, Shuffles=8, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$43.04**.
- **Track Budget:** **$464.28** | Score **86/100** | Cierre T7 **48.8%** | Resiliencia **73.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · **32 partidas Forge 4v4** · **99.96 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Blech, Loafing Pest**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Skullclamp, Enduring Tenacity, Birds of Paradise**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`6` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **74.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**6.1%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Turbulent Fen | +4.06 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Artificial Anomaly | +3.51 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Tainted Wood | +3.51 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Twilight Mire | +1.96 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Study Hall | +1.13 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Three Tree City | +0.96 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | High Market | +0.96 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Swarmyard | +0.96 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `596` vars (60.8 ms) · Corpus `10 Mox + 29 Arch (904 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.88 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 14.94 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.95 s | Upgrades applied -> auto_20270101_004624.txt |
| Final Deep Validation | `OK` | 22.67 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 36.5 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 374.12 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.79 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.97 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$43.04` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `1.46` | **U_max:** `4` | **Colorless Headroom:** `4` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.773`, Louvain Q=`0.1466`, Compression=`0.46`, CES=`2.74`
- **Top MVPs (Ablation):** Sol Ring (15.94), Skullclamp (14.07), Enduring Tenacity (11.35), Birds of Paradise (9.95), Fanatic of Rhonas (9.3), Blex, Vexing Pest // Search for Blex (8.13)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-3.5), Pest Infestation (-2.36), Underground Mortuary (-1.69), Vernal Fen (-0.91), Springleaf Parade (-0.87), The Great Henge (-0.26)

</details>