# Reporte Ejecutivo 3 Capas — Zinnia, Valley's Voice

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$459.58** ahorra **$2700.24** frente a Unlimited **$3159.82** manteniendo Score **78/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (55.0%)** (con protección en mano: **~5 de cada 10 partidas (47.3%)**; turno letal promedio: **T7.34**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.7%)** (retraso medio **0.21 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (86.0%)** (re-cast comandante **90.6%**, sobrevivís wipes **17.9%**).
- **Experiencia en mesa física:** Fricción **70.5/100** (DFCs=3, Shuffles=10, Contadores=2) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$42.82**.
- **Track Budget:** **$459.58** | Score **78/100** | Cierre T7 **51.5%** | Resiliencia **87.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **105.59 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Zinnia, Valley's Voice**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Sol Ring, Captain Jean-Luc Picard, Skullclamp**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **64.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Expel the Interlopers | Release to the Wind | +2.69 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Expel the Interlopers | Strix Serenade | +2.68 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Expel the Interlopers | Season of the Burrow | +2.68 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Expel the Interlopers | Vandalblast | +2.20 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Expel the Interlopers | Prismari Command | +1.76 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Expel the Interlopers | Retaliate | +1.27 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Shared Animosity | Sheltered by Ghosts | +0.21 | Baja / ruido | 48.8% |
| Pendiente | `SIDEGRADE` | Mondrak, Glory Dominus | Kitesail Larcenist | -0.26 | Baja / ruido | 8.2% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `804` vars (1551.2 ms) · Corpus `10 Mox + 64 Arch (1348 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.17 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.33 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.03 s | Upgrades applied -> auto_20270102_024627.txt |
| Final Deep Validation | `OK` | 22.74 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 60.29 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$42.82` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.09` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.605`, Louvain Q=`0.2254`, Compression=`0.54`, CES=`0.7`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (14.12), Sol Ring (12.34), Captain Jean-Luc Picard (11.95), Skullclamp (11.91), Esper Sentinel (11.38), Warleader's Call (11.09)
- **Bottom Proactive Watchlist:** Anointed Procession (-2.79), Panharmonicon (-2.47), The Battle of Bywater (-0.53), Galadriel's Dismissal (-0.44), Shared Animosity (-0.08), Sulfur Falls (0.06)

</details>