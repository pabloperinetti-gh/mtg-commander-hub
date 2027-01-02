# Reporte Ejecutivo 3 Capas — Obeka, Splitter of Seconds

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$463.12** ahorra **$3419.82** frente a Unlimited **$3882.94** manteniendo Score **74/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **76/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (23.1%)** (con protección en mano: **~2 de cada 10 partidas (21.1%)**; turno letal promedio: **T8.23**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.6%)** (retraso medio **0.2 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (70.7%)** (re-cast comandante **93.8%**, sobrevivís wipes **12.6%**).
- **Experiencia en mesa física:** Fricción **69/100** (DFCs=6, Shuffles=7, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$83.29**.
- **Track Budget:** **$463.12** | Score **74/100** | Cierre T7 **11.9%** | Resiliencia **59.7%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,920,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **146.09 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.2` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Obeka, Splitter of Seconds**) protegiendo el primer motor clave (MVPs de mayor impacto: **Smaug the Magnificent, Ragavan, Nimble Pilferer, Sol Ring, Genji Glove**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **36.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**30** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Toxic Deluge | Circular Logic | +0.26 | Baja / ruido | 62.2% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Overload | +0.24 | Baja / ruido | 59.4% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Countervailing Winds | +0.22 | Baja / ruido | 51% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Prismari Command | -0.07 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Aetherize | -0.40 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Grim Hireling | Shimmer Dragon | -0.95 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Hela's Arcanum | -1.71 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.79 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `790` vars (857.9 ms) · Corpus `10 Mox + 82 Arch (1281 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 34.52 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 22.51 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.09 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 33.58 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 52.45 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$83.29` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.68` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.537`, Louvain Q=`0.2529`, Compression=`0.67`, CES=`0.7`
- **Top MVPs (Ablation):** Smaug the Magnificent (15.11), Ragavan, Nimble Pilferer (12.77), Sol Ring (11.53), Genji Glove (11.4), Twilight Prophet (11.12), Profane Tutor (9.54)
- **Bottom Proactive Watchlist:** Mjölnir, Hammer of Thor (-0.52), Mithril Coat (-0.35), The Reaver Cleaver (-0.27), Toxic Deluge (-0.27), Deflecting Swat (-0.27), Fireshrieker (-0.09)

</details>