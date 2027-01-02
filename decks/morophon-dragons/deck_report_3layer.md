# Reporte Ejecutivo 3 Capas — Morophon, the Boundless

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **37.5%** vs Budget **25.0%** en Forge 4v4 por **+$7086.80** de diferencia (Score 85/100 vs 84/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~3 de cada 10 partidas (32.2%)** (con protección en mano: **~3 de cada 10 partidas (28.5%)**; turno letal promedio: **T7.96**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.2%)** (retraso medio **0.25 turnos**, **39 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~6 de cada 10 partidas (61.0%)** (re-cast comandante **67.4%**, sobrevivís wipes **16.2%**).
- **Partidas 4v4 reales en MTG Forge:** **37.5% de victorias** (6/16 vs 25% base · ~4.92 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **37.5%** (6/16) vs Budget **25.0%** (4/16) · Δ=-12.5 pp (p=0.7043).
- **Experiencia en mesa física:** Fricción **77.5/100** (DFCs=3, Shuffles=14, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$154.92**.
- **Track Budget:** **$468.38** | Score **84/100** | Cierre T7 **26.5%** | Resiliencia **57%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,960,000 manos simuladas** · **32 partidas Forge 4v4** · **102.13 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.25` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Morophon, the Boundless**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Betor, Kin to All, Mox Jasper, Dragon's Hoard**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **55.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**3.2%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Twinflame Tyrant | Nicol Bolas, the Ravager // Nicol Bolas, the Arisen | +3.93 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Hallowed Fountain | Bloodstained Mire | +1.37 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Hallowed Fountain | Mountain | +0.15 | Baja / ruido | 35.2% |
| Pendiente | `REGRESSION` | Nature's Lore | Overload | -5.64 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Path to Exile | -5.66 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Glorious Decay | -5.86 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Retaliate | -6.22 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Klauth's Will | -7.15 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `605` vars (314.6 ms) · Corpus `10 Mox + 0 Arch (856 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 27.7 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 8.26 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.13 s | Upgrades applied -> auto_20261231_215752.txt |
| Final Deep Validation | `OK` | 28.36 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 33.12 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 373.77 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.63 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$154.92` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[18.5, 61.4]`
- **Karsten Delta:** `-0.15` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.605`, Louvain Q=`0.1788`, Compression=`0.67`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (18.35), Betor, Kin to All (15.37), Mox Jasper (14.54), Dragon's Hoard (11.9), Terror of the Peaks (11.87), Rivaz of the Claw (11.24)
- **Bottom Proactive Watchlist:** The Ur-Dragon (-1.16), Crux of Fate (-0.78), Old Gnawbone (-0.45), Ureni of the Unwritten (-0.19), Atarka, World Render (-0.18), Feral Deathgorger // Dusk Sight (0)

</details>