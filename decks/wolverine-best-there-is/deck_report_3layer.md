# Reporte Ejecutivo 3 Capas — Wolverine, Best There Is

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$462.66** ahorra **$781.21** frente a Unlimited **$1243.87** manteniendo Score **75/100** (Δ +5.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **70/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (47.9%)** (con protección en mano: **~3 de cada 10 partidas (29.0%)**; turno letal promedio: **T7.47**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (83.4%)** (retraso medio **0.22 turnos**, **36 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.5%)** (re-cast comandante **94.8%**, sobrevivís wipes **8.4%**).
- **Experiencia en mesa física:** Fricción **70.5/100** (DFCs=5, Shuffles=10, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$55.33**.
- **Track Budget:** **$462.66** | Score **75/100** | Cierre T7 **35.2%** | Resiliencia **76.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,860,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **63.08 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.22` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Wolverine, Best There Is**) protegiendo el primer motor clave (MVPs de mayor impacto: **Hunter's Talent, Nibelheim Aflame, Legolas's Quick Reflexes, Return of the Wildspeaker**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`15` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **35.9%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**22** permanentes) · dependencia de cementerio (**4.4%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Plaza of Heroes | +2.02 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Avengers Tower | +2.02 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Okina, Temple to the Grandfathers | +1.61 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `SIDEGRADE` | Scavenger Grounds | Opal Palace | +0.36 | Baja / ruido | 90.8% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Cavern of Souls | +0.29 | Baja / ruido | 89.4% |
| ✓ Aplicado | `SIDEGRADE` | Redirect Lightning | Fight for the Throne | +0.03 | Baja / ruido | 10.2% |
| ✓ Aplicado | `SIDEGRADE` | Scavenger Grounds | Tyrite Sanctum | +0.00 | Baja / ruido | 0% |
| ✓ Aplicado | `SIDEGRADE` | Lotus Petal | Ozolith, the Shattered Spire | -0.31 | Baja / ruido | 10.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `539` vars (52.7 ms) · Corpus `10 Mox + 0 Arch (736 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.23 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.8 s | Upgrades applied -> auto_20270101_010007.txt |
| Final Deep Validation | `OK` | 14.45 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.47 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$55.33` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.8` | **U_max:** `1` | **Colorless Headroom:** `-1` | **F2F T7:** `0.03%`
- **Grafo de Sinergia:** PPR connected=`0.615`, Louvain Q=`0.3659`, Compression=`0.66`, CES=`2.76`
- **Top MVPs (Ablation):** Hunter's Talent (17.86), Nibelheim Aflame (14.23), Legolas's Quick Reflexes (14.06), Return of the Wildspeaker (11.74), Bite Down (11.6), Ram Through (11.5)
- **Bottom Proactive Watchlist:** Tyvar's Stand (-0.82), Embercleave (-0.7), Commercial District (-0.57), Cinder Glade (-0.41), Epic Fight (-0.27), Tyrite Sanctum (-0.27)

</details>