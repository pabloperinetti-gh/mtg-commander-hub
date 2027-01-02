# Reporte Ejecutivo 3 Capas — Yasharn, Implacable Earth

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$475.26** ahorra **$609.05** frente a Unlimited **$1084.31** manteniendo Score **81/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (60.9%)** (con protección en mano: **~4 de cada 10 partidas (44.2%)**; turno letal promedio: **T7.15**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.3%)** (retraso medio **0.25 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (75.8%)** (re-cast comandante **83.4%**, sobrevivís wipes **15.2%**).
- **Experiencia en mesa física:** Fricción **31/100** (DFCs=4, Shuffles=2, Contadores=1) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$28.21**.
- **Track Budget:** **$475.26** | Score **81/100** | Cierre T7 **52.5%** | Resiliencia **73.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,660,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **48.76 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.25` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Yasharn, Implacable Earth**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Outcaster Trailblazer, Akroma's Will, Esper Sentinel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **45.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**3.1%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Eladamri's Call | +5.03 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Arbor Elf | Ranger-Captain of Eos | +2.99 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Arbor Elf | Fauna Shaman | +2.89 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Arbor Elf | Formidable Speaker | +2.54 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Arbor Elf | Recruiter of the Guard | +2.01 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Winds of Abandon | Archdruid's Charm | +1.99 | Muy alta (>99%) | 98.6% |
| Pendiente | `SIDEGRADE` | Winds of Abandon | Bushwhack | +0.05 | Baja / ruido | 21.2% |
| Pendiente | `REGRESSION` | Winds of Abandon | Sylvan Reclamation | -2.53 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `850` vars (78.9 ms) · Corpus `10 Mox + 54 Arch (1495 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.05 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.44 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 26.34 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$28.21` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.52` | **U_max:** `3` | **Colorless Headroom:** `3` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.662`, Louvain Q=`0.3212`, Compression=`0.55`, CES=`2.63`
- **Top MVPs (Ablation):** Finale of Devastation (14.64), Outcaster Trailblazer (13.31), Akroma's Will (12.85), Esper Sentinel (10.58), Archivist of Oghma (9.5), Elesh Norn, Grand Cenobite (9.25)
- **Bottom Proactive Watchlist:** Final Showdown (-1.78), Touch the Spirit Realm (-0.65), Blind Obedience (0), Winds of Abandon (0.17), Eiganjo, Seat of the Empire (0.37), Guardian Project (0.68)

</details>