# Reporte Ejecutivo 3 Capas — Wolverine, Best There Is

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$470.31** ahorra **$619.58** frente a Unlimited **$1089.89** manteniendo Score **78/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **79/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (58.2%)** (con protección en mano: **~5 de cada 10 partidas (45.8%)**; turno letal promedio: **T7.18**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.8%)** (retraso medio **0.16 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.5%)** (re-cast comandante **94.2%**, sobrevivís wipes **20.7%**).
- **Experiencia en mesa física:** Fricción **54/100** (DFCs=6, Shuffles=5, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$32.12**.
- **Track Budget:** **$470.31** | Score **78/100** | Cierre T7 **57.7%** | Resiliencia **89.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **78.52 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Wolverine, Best There Is**) protegiendo el primer motor clave (MVPs de mayor impacto: **Hunter's Talent, Nibelheim Aflame, Level Up, Legolas's Quick Reflexes**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **41.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**4.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Archdruid's Charm | +7.01 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Inspiring Call | +1.39 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Heritage Reclamation | +1.25 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Fight for the Throne | +0.86 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Vandalblast | +0.71 | Muy alta (>99%) | 97.6% |
| Pendiente | `SIDEGRADE` | Blasphemous Act | Prizefight | +0.05 | Baja / ruido | 11.6% |
| Pendiente | `SIDEGRADE` | Blasphemous Act | Konstrari Charm | -0.47 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Blasphemous Act | Kozilek's Command | -1.03 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `530` vars (121.3 ms) · Corpus `10 Mox + 0 Arch (736 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.75 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.47 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.18 s | Upgrades applied -> auto_20270102_033158.txt |
| Final Deep Validation | `OK` | 19.86 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.49 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$32.12` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.83` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.556`, Louvain Q=`0.2736`, Compression=`0.62`, CES=`2.63`
- **Top MVPs (Ablation):** Hunter's Talent (16.19), Nibelheim Aflame (13.35), Level Up (13.04), Legolas's Quick Reflexes (10.78), Keen Sense (10.2), Return of the Wildspeaker (10.07)
- **Bottom Proactive Watchlist:** Arena of Glory (0.06), Cragcrown Pathway // Timbercrown Pathway (0.41), Force of Vigor (0.44), Gaea's Gift (0.45), Sphere Grid (0.62), Tail Swipe (0.88)

</details>