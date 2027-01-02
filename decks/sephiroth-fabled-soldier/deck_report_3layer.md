# Reporte Ejecutivo 3 Capas — Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **25.0%** vs Unlimited **18.75%**, p=1.0). **Conviene empezar por Budget ($470.88) y ahorrar $237.46** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (57.2%)** (con protección en mano: **~5 de cada 10 partidas (48.4%)**; turno letal promedio: **T7.29**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (93.2%)** (retraso medio **0.09 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.9%)** (re-cast comandante **95.5%**, sobrevivís wipes **1.9%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.09 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **25.0%** (4/16) · Δ=6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **34/100** (DFCs=4, Shuffles=1, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$62.07**.
- **Track Budget:** **$469.15** | Score **86/100** | Cierre T7 **62.4%** | Resiliencia **89.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,460,000 manos simuladas** · **32 partidas Forge 4v4** · **86.62 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.09` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel**) protegiendo el primer motor clave (MVPs de mayor impacto: **Gravecrawler, Marionette Apprentice, Zulaport Cutthroat, Blood Artist**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`3` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **74.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**13.4%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Nykthos, Shrine to Nyx | +3.00 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Susur Secundi, Void Altar | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Lake of the Dead | +1.25 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | War Room | +0.35 | Baja / ruido · ⚠️ colisión bucket | 88% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Westvale Abbey // Ormendahl, Profane Prince | +0.35 | Baja / ruido · ⚠️ colisión bucket | 90.2% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | High Market | +0.35 | Baja / ruido · ⚠️ colisión bucket | 88.8% |
| Pendiente | `REGRESSION` | Bojuka Bog | Urza's Saga | -3.39 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Bojuka Bog | Cabal Coffers | -3.97 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `486` vars (43.2 ms) · Corpus `10 Mox + 27 Arch (752 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 12.82 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.64 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.78 s | Upgrades applied -> auto_20270101_003436.txt |
| Final Deep Validation | `OK` | 15.54 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 43.9 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 369.96 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 2.21 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.74 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$62.07` (`parametric_corr_ewma`) | Forge Cobertura=`PARTIAL_SPOILERS` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `1.19` | **U_max:** `1` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.761`, Louvain Q=`0.1451`, Compression=`0.59`, CES=`0.71`
- **Top MVPs (Ablation):** Gravecrawler (19.74), Marionette Apprentice (13.86), Zulaport Cutthroat (13.42), Blood Artist (12.9), Gray Merchant of Asphodel (12.64), Sol Ring (12.34)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-4), Grave Pact (-3.22), Flare of Malice (-3.04), Agadeem's Awakening // Agadeem, the Undercrypt (-2.25), Bontu's Monument (-1.74), Fake Your Own Death (-1.71)

</details>