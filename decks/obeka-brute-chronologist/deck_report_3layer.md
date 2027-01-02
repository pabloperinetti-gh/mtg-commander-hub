# Reporte Ejecutivo 3 Capas — Obeka, Brute Chronologist

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$460.66** ahorra **$3010.88** frente a Unlimited **$3471.54** manteniendo Score **72/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **72/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (44.2%)** (con protección en mano: **~4 de cada 10 partidas (35.4%)**; turno letal promedio: **T7.64**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.1%)** (retraso medio **0.24 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (77.4%)** (re-cast comandante **90%**, sobrevivís wipes **15.5%**).
- **Experiencia en mesa física:** Fricción **69/100** (DFCs=6, Shuffles=3, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$49.66**.
- **Track Budget:** **$460.66** | Score **72/100** | Cierre T7 **36.9%** | Resiliencia **74.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **113.3 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Obeka, Brute Chronologist**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Full Throttle, Scourge of the Throne, Karlach, Fury of Avernus**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **8.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**9.1%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Izzet Charm | +3.05 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Pact of Negation | +1.82 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Overload | +1.08 | Muy alta (>99%) | 99.6% |
| Pendiente | `REGRESSION` | Toxic Deluge | Aetherize | -0.47 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.28 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Toxic Deluge | Hela's Arcanum | -1.37 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Will Riker, First in the Field | Summon: Bahamut | -2.09 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Will Riker, First in the Field | Siren Stormtamer | -2.93 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `497` vars (55.7 ms) · Corpus `10 Mox + 0 Arch (705 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 34.08 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 13.68 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.24 s | Upgrades applied -> auto_20270101_212418.txt |
| Final Deep Validation | `OK` | 25.97 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 35.23 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$49.66` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.41` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.595`, Louvain Q=`0.2215`, Compression=`0.55`, CES=`2.78`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (18.42), Full Throttle (14.47), Scourge of the Throne (13.14), Karlach, Fury of Avernus (12.06), Sol Ring (11.15), Soul-Guide Lantern (10.55)
- **Bottom Proactive Watchlist:** Sneak Attack (-1.66), Flameshadow Conjuring (-1.48), Glorious End (-0.8), Electroduplicate (-0.53), Final Fortune (-0.53), Swiftfoot Boots (-0.36)

</details>