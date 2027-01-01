# Reporte Ejecutivo 3 Capas — Eriette of the Charmed Apple

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$438.52** ahorra **$504.73** frente a Unlimited **$943.25** manteniendo Score **78/100** (Δ +3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **75/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (18.8%)** (con protección en mano: **~2 de cada 10 partidas (15.5%)**; turno letal promedio: **T8.41**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (81.2%)** (retraso medio **0.26 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (70.9%)** (re-cast comandante **93.7%**, sobrevivís wipes **10.8%**).
- **Experiencia en mesa física:** Fricción **58.5/100** (DFCs=5, Shuffles=8, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$36.68**.
- **Track Budget:** **$438.52** | Score **78/100** | Cierre T7 **15.3%** | Resiliencia **66.7%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **139.73 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.26` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Eriette of the Charmed Apple**) protegiendo el primer motor clave (MVPs de mayor impacto: **Enduring Tenacity, Vito, Thorn of the Dusk Rose, Light-Paws, Emperor's Voice, Land Tax**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`5` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **63.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**27** permanentes) · dependencia de cementerio (**6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Turbulent Moor | +2.81 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Reflecting Pool | +2.33 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Tainted Field | +2.33 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Snow-Covered Swamp | +1.40 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Urborg, Tomb of Yawgmoth | +1.29 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Nykthos, Shrine to Nyx | +0.98 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Castle Locthwain | +0.45 | Muy alta (>99%) | 99% |
| Pendiente | `REGRESSION` | Bojuka Bog | Cabal Coffers | -5.56 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `538` vars (56.2 ms) · Corpus `10 Mox + 35 Arch (956 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 23.41 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 17.44 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.27 s | Upgrades applied -> auto_20270101_010140.txt |
| Final Deep Validation | `OK` | 33.81 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 60.37 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$36.68` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.67` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.684`, Louvain Q=`0.1778`, Compression=`0.51`, CES=`2.63`
- **Top MVPs (Ablation):** Enduring Tenacity (42.21), Vito, Thorn of the Dusk Rose (37.54), Light-Paws, Emperor's Voice (11.83), Land Tax (11.14), Federation Resupply (10.87), Open the Armory (10.79)
- **Bottom Proactive Watchlist:** Mantle of the Ancients (-1.48), Winds of Rath (-1.48), Retether (-1.14), Shadowy Backstreet (-1.07), Sage's Reverie (-0.92), Herald of Amity (-0.7)

</details>