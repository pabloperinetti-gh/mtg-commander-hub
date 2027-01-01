# Reporte Ejecutivo 3 Capas — Fynn, the Fangbearer

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited ya entra en presupuesto (**$495.25**) — 0 recortes necesarios.
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **77/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (52.0%)** (con protección en mano: **~4 de cada 10 partidas (38.5%)**; turno letal promedio: **T7.36**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (94.8%)** (retraso medio **0.07 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (88.0%)** (re-cast comandante **96.4%**, sobrevivís wipes **8.3%**).
- **Experiencia en mesa física:** Fricción **52.5/100** (DFCs=1, Shuffles=8, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$25.9**.
- **Track Budget:** **$495.25** | Score **77/100** | Cierre T7 **52%** | Resiliencia **88.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,400,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **130.19 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.07` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Fynn, the Fangbearer**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Triumph of the Hordes, Radioactive Spider, Legolas's Quick Reflexes**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **54.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**6.2%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `REGRESSION` | Finale of Devastation | Origin of Metalbending | -14.80 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Collective Resistance | -14.80 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Slice in Twain | -14.88 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Wilt | -14.88 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Tail Swipe | -15.39 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Fight for the Throne | -15.63 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Prizefight | -16.57 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Kozilek's Command | -17.37 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `0` vars (0 ms) · Corpus `10 Mox + 27 Arch (905 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.49 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.41 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 14.51 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 90.34 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$25.9` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.9` | **U_max:** `2` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.545`, Louvain Q=`0.3564`, Compression=`0.46`, CES=`1.39`
- **Top MVPs (Ablation):** Finale of Devastation (22.14), Triumph of the Hordes (15.74), Radioactive Spider (13.05), Legolas's Quick Reflexes (11.5), Green Sun's Zenith (10.56), Ram Through (9.8)
- **Bottom Proactive Watchlist:** Contagion Engine (-2.15), Bow of Nylea (-0.69), Smell Fear (0.01), Wrap in Vigor (0.14), Tamiyo's Safekeeping (0.14), Thirsting Roots (0.27)

</details>