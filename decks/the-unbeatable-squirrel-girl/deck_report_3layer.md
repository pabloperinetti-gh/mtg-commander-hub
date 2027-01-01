# Reporte Ejecutivo 3 Capas — The Unbeatable Squirrel Girl

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$469.03** ahorra **$408.48** frente a Unlimited **$877.51** manteniendo Score **85/100** (Δ +2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (79.9%)** (con protección en mano: **~5 de cada 10 partidas (54.6%)**; turno letal promedio: **T6.52**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.3%)** (retraso medio **0.16 turnos**, **36 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (83.1%)** (re-cast comandante **81.9%**, sobrevivís wipes **6.6%**).
- **Experiencia en mesa física:** Fricción **71.5/100** (DFCs=5, Shuffles=8, Contadores=4) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$58.53**.
- **Track Budget:** **$469.03** | Score **85/100** | Cierre T7 **77.1%** | Resiliencia **85.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,560,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **92.9 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**The Unbeatable Squirrel Girl**) protegiendo el primer motor clave (MVPs de mayor impacto: **Shang-Chi, Master of Kung Fu, Enduring Vitality, Skullclamp, Thornvault Forager**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`9` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **70.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**5.9%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Dryad Arbor | Lotus Vale | +1.53 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Dryad Arbor | Lazotep Quarry | +1.53 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Sylvan Safekeeper | Walking Ballista | +0.70 | Muy alta (>99%) | 96.6% |
| Pendiente | `SIDEGRADE` | Sylvan Safekeeper | Village Elder | +0.03 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Dryad Arbor | Fountainport | -0.17 | Baja / ruido | 2% |
| Pendiente | `SIDEGRADE` | Sylvan Safekeeper | Masked Vandal | -0.29 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Sylvan Safekeeper | Steel Hellkite | -0.42 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Pawpatch Formation | -1.26 | Muy alta (>99%) | 10.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `478` vars (156.3 ms) · Corpus `10 Mox + 26 Arch (721 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.03 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.6 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.02 s | Upgrades applied -> auto_20270101_002517.txt |
| Final Deep Validation | `OK` | 15.27 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 50.07 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$58.53` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.29` | **U_max:** `0` | **Colorless Headroom:** `-3` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.76`, Louvain Q=`0.2243`, Compression=`0.52`, CES=`1.64`
- **Top MVPs (Ablation):** Shang-Chi, Master of Kung Fu (16.56), Enduring Vitality (15.56), Skullclamp (7.71), Thornvault Forager (7.06), Sol Ring (6.72), Return of the Wildspeaker (6.26)
- **Bottom Proactive Watchlist:** Banner of Kinship (-1.22), Force of Vigor (-0.96), Deep Forest Hermit (-0.71), Shamanic Revelation (-0.64), Season of Gathering (-0.63), Doubling Season (-0.43)

</details>