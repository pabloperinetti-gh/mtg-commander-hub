# Reporte Ejecutivo 3 Capas — Valgavoth, Harrower of Souls

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$473.87** ahorra **$770.23** frente a Unlimited **$1244.10** manteniendo Score **79/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (70.6%)** (con protección en mano: **~6 de cada 10 partidas (60.3%)**; turno letal promedio: **T6.99**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.2%)** (retraso medio **0.18 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.8%)** (re-cast comandante **92.2%**, sobrevivís wipes **8.3%**).
- **Experiencia en mesa física:** Fricción **65/100** (DFCs=10, Shuffles=2, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$41.21**.
- **Track Budget:** **$473.87** | Score **79/100** | Cierre T7 **63.5%** | Resiliencia **88.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **83.52 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Valgavoth, Harrower of Souls**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Ojer Axonil, Deepest Might // Temple of Power, Unholy Annex // Ritual Chamber**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`8` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **45.9%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**17** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Chandra's Ignition | Word of Blasting | +3.17 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Bedevil | -2.20 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Overload | -2.20 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Braids, Arisen Nightmare | Lion Vulture | -2.55 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Feign Death | -2.74 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Fake Your Own Death | -4.07 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Kozilek's Command | -5.08 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Chandra's Ignition | Hela's Arcanum | -6.56 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `527` vars (219.5 ms) · Corpus `10 Mox + 36 Arch (827 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.75 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.43 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.96 s | Upgrades applied -> auto_20270102_033153.txt |
| Final Deep Validation | `OK` | 20.02 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.15 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$41.21` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-2.38` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.581`, Louvain Q=`0.2684`, Compression=`0.59`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (14.89), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (12.19), Ojer Axonil, Deepest Might // Temple of Power (10.88), Unholy Annex // Ritual Chamber (10.1), Mind Stone (9.95), The Lord of Pain (8.49)
- **Bottom Proactive Watchlist:** Vona's Hunger (-0.79), Soul Shatter (-0.71), Tithing Blade // Consuming Sepulcher (-0.26), Sheoldred's Edict (-0.26), Roiling Vortex (-0.19), Nightshade Harvester (0)

</details>