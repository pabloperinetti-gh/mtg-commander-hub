# Reporte Ejecutivo 3 Capas — Killian, Decisive Mentor

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **25.0%** vs Unlimited **6.25%**, p=0.3326). **Conviene empezar por Budget ($464.44) y ahorrar $508.71** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (57.0%)** (con protección en mano: **~5 de cada 10 partidas (52.9%)**; turno letal promedio: **T7.32**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.3%)** (retraso medio **0.14 turnos**, **36 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.7%)** (re-cast comandante **93.1%**, sobrevivís wipes **22.6%**).
- **Partidas 4v4 reales en MTG Forge:** **6.25% de victorias** (1/16 vs 25% base · ~4.67 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **6.25%** (1/16) vs Budget **25.0%** (4/16) · Δ=18.75 pp (p=0.3326).
- **Experiencia en mesa física:** Fricción **71/100** (DFCs=6, Shuffles=7, Contadores=4) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$26.84**.
- **Track Budget:** **$464.44** | Score **86/100** | Cierre T7 **58.2%** | Resiliencia **90.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · **32 partidas Forge 4v4** · **105.14 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.14` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Killian, Decisive Mentor**) protegiendo el primer motor clave (MVPs de mayor impacto: **War of the Last Alliance, Eriette of the Charmed Apple, Enduring Tenacity, Akroma's Will**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **59%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**27** permanentes) · dependencia de cementerio (**1.4%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Thraben Charm | +10.75 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Erode | +0.93 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Scrollshift | +0.51 | Muy alta (>99%) | 92% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Dismantling Wave | +0.45 | Muy alta (>99%) | 92.6% |
| Pendiente | `SIDEGRADE` | Hall of Heliod's Generosity | War Room | +0.00 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.58 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Hela's Arcanum | -1.97 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Enduring Tenacity | South Pole Voyager | -9.65 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `487` vars (24 ms) · Corpus `10 Mox + 33 Arch (804 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 12.98 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.76 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.83 s | Upgrades applied -> auto_20270102_032602.txt |
| Final Deep Validation | `OK` | 19.94 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 60.76 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 358.43 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.88 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.11 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$26.84` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[1.1, 28.3]`
- **Karsten Delta:** `-1.81` | **U_max:** `2` | **Colorless Headroom:** `1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.641`, Louvain Q=`0.2241`, Compression=`0.57`, CES=`1.4`
- **Top MVPs (Ablation):** War of the Last Alliance (19.7), Eriette of the Charmed Apple (13.61), Enduring Tenacity (13.53), Akroma's Will (13.08), Thraben Charm (13.02), Sol Ring (12.8)
- **Bottom Proactive Watchlist:** Winds of Rath (-3.3), Vanquish the Horde (-1.92), Glasswing Grace // Age-Graced Chapel (-1.54), Redemption Arc (-1.29), Galadriel's Dismissal (-1.04), Eidolon of Countless Battles (-0.96)

</details>