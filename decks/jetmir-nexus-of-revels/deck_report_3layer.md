# Reporte Ejecutivo 3 Capas — Jetmir, Nexus of Revels

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$473.20** ahorra **$1787.59** frente a Unlimited **$2260.79** manteniendo Score **80/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (80.4%)** (con protección en mano: **~7 de cada 10 partidas (69.9%)**; turno letal promedio: **T6.53**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.7%)** (retraso medio **0.19 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (83.9%)** (re-cast comandante **81.9%**, sobrevivís wipes **16.4%**).
- **Experiencia en mesa física:** Fricción **66/100** (DFCs=4, Shuffles=9, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$29.5**.
- **Track Budget:** **$473.2** | Score **80/100** | Cierre T7 **77.9%** | Resiliencia **87.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **64.74 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Jetmir, Nexus of Revels**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Skullclamp, Stadium Headliner, Stone of Erech**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **43.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**8** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Craterhoof Behemoth | King Darien XLVIII | +0.54 | Baja / ruido | 79.8% |
| Pendiente | `SIDEGRADE` | Craterhoof Behemoth | Kamahl, Heart of Krosa | +0.01 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Craterhoof Behemoth | The Queen of Dale | -0.16 | Baja / ruido | 22% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Tadeas, Juniper Ascendant | -1.19 | Muy alta (>99%) | 1.8% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Ajani, Nacatl Pariah // Ajani, Nacatl Avenger | -1.64 | Muy alta (>99%) | 0.2% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Breakneck Rider // Neck Breaker | -1.65 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Aven Interrupter | -1.83 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Three Visits | Vandalblast | -2.42 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `540` vars (47.8 ms) · Corpus `10 Mox + 0 Arch (726 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.9 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.84 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 15.79 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.44 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$29.5` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.05` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.553`, Louvain Q=`0.2189`, Compression=`0.56`, CES=`1.39`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (8.07), Skullclamp (7.72), Stadium Headliner (7.66), Stone of Erech (7.65), Sol Ring (7.43), Captain Jean-Luc Picard (7.23)
- **Bottom Proactive Watchlist:** Galadriel's Dismissal (-0.6), Anointed Procession (-0.52), Adeline, Resplendent Cathar (0.94), Sokenzan, Crucible of Defiance (0.96), Agate Instigator (1.2), Anim Pakal, Thousandth Moon (1.2)

</details>