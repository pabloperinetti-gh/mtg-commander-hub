# Reporte Ejecutivo 3 Capas — Vren, the Relentless

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$462.32** ahorra **$1593.18** frente a Unlimited **$2055.50** manteniendo Score **67/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **66/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (18.9%)** (con protección en mano: **~2 de cada 10 partidas (17.9%)**; turno letal promedio: **T8.34**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.7%)** (retraso medio **0.21 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~6 de cada 10 partidas (58.3%)** (re-cast comandante **91%**, sobrevivís wipes **24.3%**).
- **Experiencia en mesa física:** Fricción **68.5/100** (DFCs=5, Shuffles=6, Contadores=3) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$96.1**.
- **Track Budget:** **$462.32** | Score **67/100** | Cierre T7 **16.7%** | Resiliencia **59.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **139.05 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Vren, the Relentless**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Reservoir Kraken, Roaming Throne, Mind Stone**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`9` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **46.9%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**4.5%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Plaza of Heroes | +2.73 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Forbidden Orchard | +2.72 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Susur Secundi, Void Altar | +2.00 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Mudflat Village | +1.97 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Lilypad Village | +1.88 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Castle Locthwain | +1.21 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Talon Gates of Madara | +0.60 | Muy alta (>99%) | 99.4% |
| Pendiente | `REGRESSION` | Bojuka Bog | Cabal Coffers | -5.98 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `722` vars (130 ms) · Corpus `10 Mox + 61 Arch (1199 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.9 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 14.07 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.06 s | Upgrades applied -> auto_20270101_010124.txt |
| Final Deep Validation | `OK` | 29.83 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 70.84 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$96.1` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1` | **U_max:** `0` | **Colorless Headroom:** `-2` | **F2F T7:** `0.03%`
- **Grafo de Sinergia:** PPR connected=`0.543`, Louvain Q=`0.3115`, Compression=`0.72`, CES=`0.7`
- **Top MVPs (Ablation):** Sol Ring (12.89), Reservoir Kraken (10.42), Roaming Throne (10.24), Mind Stone (8.09), Skullclamp (7.65), Lord Skitter, Sewer King (7.37)
- **Bottom Proactive Watchlist:** Undercity Sewers (-3.82), Sunken Hollow (-3), Swarmyard Massacre (-2.52), Kindred Discovery (-2.01), Zero Point Ballad (-1.56), Flare of Malice (-1.3)

</details>