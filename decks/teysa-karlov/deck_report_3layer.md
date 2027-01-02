# Reporte Ejecutivo 3 Capas — Teysa Karlov

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$469.18** ahorra **$764.02** frente a Unlimited **$1233.20** manteniendo Score **81/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (36.5%)** (con protección en mano: **~3 de cada 10 partidas (30.4%)**; turno letal promedio: **T7.85**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.3%)** (retraso medio **0.22 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.0%)** (re-cast comandante **88.5%**, sobrevivís wipes **12.8%**).
- **Experiencia en mesa física:** Fricción **64.5/100** (DFCs=7, Shuffles=5, Contadores=2) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$32.91**.
- **Track Budget:** **$473.18** | Score **81/100** | Cierre T7 **35.8%** | Resiliencia **80.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **536.41 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.22` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Teysa Karlov**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Marionette Apprentice, Zulaport Cutthroat, Priest of Forgotten Gods**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`5` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **57.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Jadar, Ghoulcaller of Nephalia | Priest of Forgotten Gods | +7.32 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Living Death | Malakir Rebirth // Malakir Mire | +3.70 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Erode | +3.36 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Dismantling Wave | +3.16 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Damn | +2.22 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Fake Your Own Death | +1.98 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `BRITTLE_SIDEGRADE` | Living Death | Kozilek's Command | +0.85 | Muy alta (>99%) | 83.6% |
| ✓ Aplicado | `SIDEGRADE` | Living Death | Hela's Arcanum | +0.00 | Baja / ruido | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `479` vars (319.5 ms) · Corpus `10 Mox + 19 Arch (778 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 149.1 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 87.46 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.79 s | Upgrades applied -> auto_20270101_205552.txt |
| Final Deep Validation | `OK` | 178.44 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 113.61 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$32.91` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.41` | **U_max:** `1` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.792`, Louvain Q=`0.1001`, Compression=`0.56`, CES=`1.41`
- **Top MVPs (Ablation):** Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (18.99), Marionette Apprentice (12.98), Zulaport Cutthroat (12.45), Priest of Forgotten Gods (12.39), Thraben Charm (12.26), Sol Ring (11.68)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-3.92), Hela's Arcanum (-3.75), Dictate of Erebos (-3.22), Kozilek's Command (-2.36), Elenda, the Dusk Rose (-1.74), Bastion of Remembrance (-1.22)

</details>