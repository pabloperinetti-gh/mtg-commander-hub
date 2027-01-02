# Reporte Ejecutivo 3 Capas — Felothar the Steadfast

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$421.38** ahorra **$1402.56** frente a Unlimited **$1823.94** manteniendo Score **79/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (38.5%)** (con protección en mano: **~2 de cada 10 partidas (25.0%)**; turno letal promedio: **T7.84**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.3%)** (retraso medio **0.22 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.1%)** (re-cast comandante **82.8%**, sobrevivís wipes **14.3%**).
- **Experiencia en mesa física:** Fricción **63/100** (DFCs=4, Shuffles=7, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$25.05**.
- **Track Budget:** **$421.38** | Score **79/100** | Cierre T7 **32.6%** | Resiliencia **77.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,860,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **45.74 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.22` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Felothar the Steadfast**) protegiendo el primer motor clave (MVPs de mayor impacto: **Fecund Greenshell, Betor, Kin to All, Sol Ring, Walking Bulwark**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `7` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **60.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**4**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `REGRESSION` | Triumph of the Hordes | Abzan Charm | -5.31 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Vigorbloom Charm | -5.77 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Veil of Summer | -6.12 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Collective Resistance | -6.53 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Inspiring Call | -6.53 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Path to Exile | -6.54 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Heritage Reclamation | -6.59 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Golgari Charm | -7.02 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `607` vars (32.9 ms) · Corpus `10 Mox + 60 Arch (1007 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.99 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 6 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 23.94 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$25.05` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.66` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.514`, Louvain Q=`0.1644`, Compression=`0.52`, CES=`0.71`
- **Top MVPs (Ablation):** Fecund Greenshell (13.95), Betor, Kin to All (12.19), Sol Ring (10.96), Walking Bulwark (10.85), Blight Pile (10.49), Akroma's Will (9.31)
- **Bottom Proactive Watchlist:** Fell the Mighty (-1.32), Expel the Interlopers (-1.06), The Walls of Ba Sing Se (-0.28), Dusk // Dawn (0.08), Tree of Redemption (0.08), Doran, Besieged by Time (0.08)

</details>