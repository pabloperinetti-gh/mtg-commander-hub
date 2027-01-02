# Reporte Ejecutivo 3 Capas — Toph, the First Metalbender

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$467.24** ahorra **$2043.21** frente a Unlimited **$2510.45** manteniendo Score **74/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **76/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (58.5%)** (con protección en mano: **~5 de cada 10 partidas (49.4%)**; turno letal promedio: **T7.19**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.6%)** (retraso medio **0.15 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.0%)** (re-cast comandante **88.4%**, sobrevivís wipes **21.3%**).
- **Experiencia en mesa física:** Fricción **100/100** (DFCs=3, Shuffles=18, Contadores=4) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$49.02**.
- **Track Budget:** **$467.24** | Score **74/100** | Cierre T7 **55%** | Resiliencia **83.8%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **96.11 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.15` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Toph, the First Metalbender**) protegiendo el primer motor clave (MVPs de mayor impacto: **Bumi, Unleashed, Liquimetal Torque, Brightglass Gearhulk, Finale of Devastation**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `7` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **29.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**17** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Jetmir, Nexus of Revels | Dal R'El, Augment Orphan | +0.01 | Baja / ruido | 30.6% |
| Pendiente | `SIDEGRADE` | Jetmir, Nexus of Revels | Walking Ballista | -0.43 | Baja / ruido | 21.2% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Black Panther, Wakandan King | -2.58 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Loran of the Third Path | -3.04 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Magus of the Candelabra | -4.83 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Tireless Tracker | -5.94 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Survey Mechan | -6.42 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jetmir, Nexus of Revels | Sylvan Safekeeper | -6.76 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `786` vars (58.8 ms) · Corpus `10 Mox + 42 Arch (1190 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.4 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.06 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 22.19 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 41.27 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$49.02` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `3.85` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.04%`
- **Grafo de Sinergia:** PPR connected=`0.615`, Louvain Q=`0.2337`, Compression=`0.49`, CES=`1.41`
- **Top MVPs (Ablation):** Bumi, Unleashed (70.05), Liquimetal Torque (18.17), Brightglass Gearhulk (14.02), Finale of Devastation (13.82), Eladamri's Call (11.71), Mishra's Bauble (11.31)
- **Bottom Proactive Watchlist:** Planar Outburst (-1.74), Deflecting Swat (-0.53), Toph, the Blind Bandit (-0.28), Redirect Lightning (-0.01), Amulet of Vigor (0.17), Hardened Scales (0.17)

</details>