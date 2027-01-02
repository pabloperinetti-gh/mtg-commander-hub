# Reporte Ejecutivo 3 Capas — K'rrik, Son of Yawgmoth

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **25.0%** vs Unlimited **18.75%**, p=1.0). **Conviene empezar por Budget ($476.31) y ahorrar $933.94** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~3 de cada 10 partidas (29.0%)** (con protección en mano: **~2 de cada 10 partidas (23.5%)**; turno letal promedio: **T8.1**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.1%)** (retraso medio **0.18 turnos**, **39 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (72.1%)** (re-cast comandante **86.4%**, sobrevivís wipes **0%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.36 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **25.0%** (4/16) · Δ=6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **59/100** (DFCs=4, Shuffles=8, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$48.41**.
- **Track Budget:** **$472.21** | Score **82/100** | Cierre T7 **33%** | Resiliencia **78%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,440,000 manos simuladas** · **32 partidas Forge 4v4** · **63.67 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**K'rrik, Son of Yawgmoth**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sheoldred, the Apocalypse, Vilis, Broker of Blood, Sol Ring, Insatiable Avarice**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`2` respuestas de stack / `7` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **88.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**10.8%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Beseech the Queen | +4.14 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Cut Down | +0.28 | Baja / ruido | 61.8% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Bile Blight | +0.20 | Baja / ruido · ⚠️ colisión bucket | 46% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Grasp of Darkness | +0.20 | Baja / ruido · ⚠️ colisión bucket | 44.6% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Fade from Memory | +0.20 | Baja / ruido | 45.8% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Invoke Despair | -0.25 | Baja / ruido | 4.8% |
| Pendiente | `REGRESSION` | Toxic Deluge | Hela's Arcanum | -0.93 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.65 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `588` vars (38.5 ms) · Corpus `10 Mox + 68 Arch (1067 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 11.63 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.48 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.89 s | Upgrades applied -> auto_20261231_220542.txt |
| Final Deep Validation | `OK` | 15 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.4 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 374.64 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.62 s | Markdown + Chat Summary + Role-Paired Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$48.41` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `3.31` | **U_max:** `7` | **Colorless Headroom:** `4` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.746`, Louvain Q=`0.2498`, Compression=`0.52`, CES=`5.43`
- **Top MVPs (Ablation):** Sheoldred, the Apocalypse (36.67), Vilis, Broker of Blood (31.67), Sol Ring (16.16), Insatiable Avarice (11.16), Sensei's Divining Top (10.98), Blood Celebrant (10.19)
- **Bottom Proactive Watchlist:** Skirge Familiar (-0.78), The Meathook Massacre (-0.7), Damnation (-0.52), Mithril Coat (-0.1), Sangromancer (-0.08), Crystal Vein (0)

</details>