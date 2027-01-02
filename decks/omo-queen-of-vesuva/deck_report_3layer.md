# Reporte Ejecutivo 3 Capas — Omo, Queen of Vesuva

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$464.59** ahorra **$792.59** frente a Unlimited **$1257.18** manteniendo Score **80/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (63.1%)** (con protección en mano: **~6 de cada 10 partidas (55.3%)**; turno letal promedio: **T7.08**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.9%)** (retraso medio **0.21 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.5%)** (re-cast comandante **90.8%**, sobrevivís wipes **15%**).
- **Experiencia en mesa física:** Fricción **63/100** (DFCs=4, Shuffles=7, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$41.38**.
- **Track Budget:** **$464.59** | Score **80/100** | Cierre T7 **49.6%** | Resiliencia **77.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **81.88 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Omo, Queen of Vesuva**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Finale of Devastation, Seshiro the Anointed, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **62.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**8** permanentes) · dependencia de cementerio (**4.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Cloudpost | Urza's Cave | +0.31 | Baja / ruido · ⚠️ colisión bucket | 70.8% |
| Pendiente | `SIDEGRADE` | Cloudpost | Glimmerpost | +0.31 | Baja / ruido · ⚠️ colisión bucket | 70.8% |
| Pendiente | `SIDEGRADE` | Cloudpost | Basilisk Gate | +0.31 | Baja / ruido · ⚠️ colisión bucket | 68.6% |
| Pendiente | `SIDEGRADE` | Cloudpost | Thespian's Stage | +0.31 | Baja / ruido · ⚠️ colisión bucket | 70.2% |
| Pendiente | `SIDEGRADE` | Cloudpost | Urza's Mine | +0.31 | Baja / ruido · ⚠️ colisión bucket | 71.4% |
| Pendiente | `SIDEGRADE` | Cloudpost | Urza's Power Plant | +0.31 | Baja / ruido · ⚠️ colisión bucket | 72.2% |
| Pendiente | `REGRESSION` | Cloudpost | Vesuva | -2.01 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Cloudpost | Dark Depths | -2.01 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `484` vars (50.6 ms) · Corpus `10 Mox + 0 Arch (661 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.81 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.68 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 21.21 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 35.17 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$41.38` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.23` | **U_max:** `5` | **Colorless Headroom:** `1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.76`, Louvain Q=`0.2434`, Compression=`0.53`, CES=`4.02`
- **Top MVPs (Ablation):** Return of the Wildspeaker (14.12), Finale of Devastation (12.45), Seshiro the Anointed (12.23), Sol Ring (10.58), Craterhoof Behemoth (10.1), Beorn the Fierce (9.02)
- **Bottom Proactive Watchlist:** Evacuation (-2.26), Whelming Wave (-1.3), Cloudpost (-1.13), Hydroid Krasis (-1.08), Urza's Tower (0), Planar Genesis (0.35)

</details>