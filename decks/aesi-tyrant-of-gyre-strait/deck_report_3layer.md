# Reporte Ejecutivo 3 Capas — Aesi, Tyrant of Gyre Strait

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$456.34** ahorra **$1148.80** frente a Unlimited **$1605.14** manteniendo Score **82/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (61.9%)** (con protección en mano: **~6 de cada 10 partidas (57.7%)**; turno letal promedio: **T7.14**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.0%)** (retraso medio **0.17 turnos**, **40 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (78.2%)** (re-cast comandante **78.2%**, sobrevivís wipes **28.4%**).
- **Experiencia en mesa física:** Fricción **99.5/100** (DFCs=3, Shuffles=20, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$72.35**.
- **Track Budget:** **$456.34** | Score **82/100** | Cierre T7 **50.7%** | Resiliencia **74.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,760,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **131.22 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Aesi, Tyrant of Gyre Strait**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Craterhoof Behemoth, Finale of Devastation, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **69.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**7** permanentes) · dependencia de cementerio (**14.3%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Koma, Cosmos Serpent | Uro, Titan of Nature's Wrath | +6.08 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Planar Engineering | Explore | +3.81 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Planar Engineering | Collective Resistance | +1.67 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Planar Engineering | Broken Bond | +1.65 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Planar Engineering | Heritage Reclamation | +1.52 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Planar Engineering | Edge of Autumn | +1.35 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Koma, Cosmos Serpent | Bonny Pall, Clearcutter | +0.22 | Baja / ruido | 56.6% |
| Pendiente | `REGRESSION` | Koma, Cosmos Serpent | Braulios of Pheres Band | -1.80 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `498` vars (200.9 ms) · Corpus `10 Mox + 0 Arch (677 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 33.19 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 16.95 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 4.74 s | Upgrades applied -> auto_20270101_010205.txt |
| Final Deep Validation | `OK` | 27.67 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 45.41 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$72.35` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.52` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.769`, Louvain Q=`0.1622`, Compression=`0.49`, CES=`2.72`
- **Top MVPs (Ablation):** Return of the Wildspeaker (18.28), Craterhoof Behemoth (15.47), Finale of Devastation (15.43), Sol Ring (13.85), Uro, Titan of Nature's Wrath (11.47), Nissa, Resurgent Animist (9.18)
- **Bottom Proactive Watchlist:** Archdruid's Charm (-4.25), Hedge Maze (-3.33), Lumra, Bellow of the Woods (-1.73), Scapeshift (-1.64), Splendid Reclamation (-1.37), Aetherize (-1.08)

</details>