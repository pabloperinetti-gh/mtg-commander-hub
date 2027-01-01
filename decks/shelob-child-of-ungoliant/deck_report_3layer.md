# Reporte Ejecutivo 3 Capas — Shelob, Child of Ungoliant

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$466.69** ahorra **$814.11** frente a Unlimited **$1280.80** manteniendo Score **78/100** (Δ -5.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (65.8%)** (con protección en mano: **~4 de cada 10 partidas (44.8%)**; turno letal promedio: **T7.01**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.5%)** (retraso medio **0.24 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (75.6%)** (re-cast comandante **65.5%**, sobrevivís wipes **6.8%**).
- **Experiencia en mesa física:** Fricción **82.5/100** (DFCs=7, Shuffles=9, Contadores=4) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$42.94**.
- **Track Budget:** **$470.69** | Score **78/100** | Cierre T7 **54%** | Resiliencia **71.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **97.43 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Shelob, Child of Ungoliant**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Night of the Sweets' Revenge, Spinner of Souls, Llanowar Elves**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`9` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **74.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**8.7%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Plaza of Heroes | +3.12 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | The Shire | +2.69 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Twilight Mire | +2.20 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Castle Garenbrig | +1.72 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Talon Gates of Madara | +1.11 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `SIDEGRADE` | Craterhoof Behemoth | Sporeweb Weaver | +0.45 | Baja / ruido | 78.8% |
| ✓ Aplicado | `SIDEGRADE` | Overwhelming Stampede | Collective Resistance | +0.28 | Baja / ruido | 48.8% |
| ✓ Aplicado | `SIDEGRADE` | Overwhelming Stampede | Heritage Reclamation | +0.24 | Baja / ruido | 48.6% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `604` vars (47.7 ms) · Corpus `10 Mox + 20 Arch (1026 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 16.74 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.67 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.32 s | Upgrades applied -> auto_20270101_004815.txt |
| Final Deep Validation | `OK` | 29.59 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.92 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$42.94` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.97` | **U_max:** `2` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.667`, Louvain Q=`0.1675`, Compression=`0.66`, CES=`1.4`
- **Top MVPs (Ablation):** Sol Ring (13.69), Night of the Sweets' Revenge (11.41), Spinner of Souls (8.95), Llanowar Elves (8.55), Delighted Halfling (8.51), Birds of Paradise (8.01)
- **Bottom Proactive Watchlist:** Underground Mortuary (-1.97), Swarmyard Massacre (-1.69), Hela's Arcanum (-1.58), The Great Henge (-0.36), Swarmyard (0), Three Tree City (0.02)

</details>