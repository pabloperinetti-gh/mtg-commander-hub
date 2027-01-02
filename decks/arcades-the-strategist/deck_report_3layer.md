# Reporte Ejecutivo 3 Capas — Arcades, the Strategist

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$469.57** ahorra **$1839.96** frente a Unlimited **$2309.53** manteniendo Score **76/100** (Δ -5.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (37.8%)** (con protección en mano: **~4 de cada 10 partidas (35.3%)**; turno letal promedio: **T7.84**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.4%)** (retraso medio **0.24 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.9%)** (re-cast comandante **87.2%**, sobrevivís wipes **31.2%**).
- **Experiencia en mesa física:** Fricción **57/100** (DFCs=4, Shuffles=9, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$34.94**.
- **Track Budget:** **$469.57** | Score **76/100** | Cierre T7 **34.5%** | Resiliencia **81.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **76.04 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Arcades, the Strategist**) protegiendo el primer motor clave (MVPs de mayor impacto: **Plagon, Lord of the Beach, Walking Bulwark, Akroma's Will, Assault Formation**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`18` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **49.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**5** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Brave the Sands | Gleaming Splendor | +4.40 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Tetsuko Umezawa, Fugitive | Loyal Drake | +3.74 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Clever Concealment | Your Temple Is Under Attack | +2.41 | Muy alta (>99%) | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Tetsuko Umezawa, Fugitive | Orator of Ojutai | +1.24 | Muy alta (>99%) | 99.2% |
| Pendiente | `SIDEGRADE` | Clever Concealment | Arcane Denial | +0.06 | Baja / ruido | 1.6% |
| ✓ Aplicado | `SIDEGRADE` | Clever Concealment | Hindering Light | +0.03 | Baja / ruido | 0% |
| ✓ Aplicado | `SIDEGRADE` | Clever Concealment | Heritage Reclamation | -0.07 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Clever Concealment | Kozilek's Command | -2.17 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `621` vars (65.1 ms) · Corpus `10 Mox + 51 Arch (1137 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 21.26 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 8.35 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.24 s | Upgrades applied -> auto_20270102_023524.txt |
| Final Deep Validation | `OK` | 17.14 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 25.37 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$34.94` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.7` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.562`, Louvain Q=`0.2616`, Compression=`0.66`, CES=`0.71`
- **Top MVPs (Ablation):** Plagon, Lord of the Beach (19.71), Walking Bulwark (19.28), Akroma's Will (18.3), Assault Formation (18.05), Thraben Charm (17.88), High Alert (16.82)
- **Bottom Proactive Watchlist:** The Walls of Ba Sing Se (-1.14), Dusk // Dawn (-0.26), The Pride of Hull Clade (-0.25), Eerie Interlude (-0.03), Wall of Frost (0.07), Heritage Reclamation (0.13)

</details>