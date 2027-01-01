# Reporte Ejecutivo 3 Capas — Omnath, Locus of Rage

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$464.48** ahorra **$846.69** frente a Unlimited **$1311.17** manteniendo Score **80/100** (Δ +4.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **76/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (37.9%)** (con protección en mano: **~3 de cada 10 partidas (33.4%)**; turno letal promedio: **T7.83**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (85.0%)** (retraso medio **0.21 turnos**, **39 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~6 de cada 10 partidas (63.5%)** (re-cast comandante **70.1%**, sobrevivís wipes **15.4%**).
- **Experiencia en mesa física:** Fricción **100/100** (DFCs=4, Shuffles=20, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$58.45**.
- **Track Budget:** **$464.48** | Score **80/100** | Cierre T7 **37.6%** | Resiliencia **63.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **79.01 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Omnath, Locus of Rage**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Sol Ring, Champion of the Path, Nissa, Resurgent Animist**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`8` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **69.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**12.3%**) · respuestas a tierras molestas (**6**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bolt Bend | Legolas's Quick Reflexes | +8.35 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bolt Bend | Kamahl's Will | +5.43 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bolt Bend | Archdruid's Charm | +4.85 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bolt Bend | Broken Bond | +1.51 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bolt Bend | Dire-Strain Rampage | +1.51 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bolt Bend | Overload | +1.51 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bolt Bend | Heritage Reclamation | +1.39 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Bolt Bend | Kozilek's Command | -0.59 | Muy alta (>99%) | 0.8% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `593` vars (71.2 ms) · Corpus `10 Mox + 35 Arch (910 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.96 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.99 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.2 s | Upgrades applied -> auto_20270101_010356.txt |
| Final Deep Validation | `OK` | 16.5 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 32.25 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$58.45` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.43` | **U_max:** `0` | **Colorless Headroom:** `-3` | **F2F T7:** `0.08%`
- **Grafo de Sinergia:** PPR connected=`0.684`, Louvain Q=`0.1441`, Compression=`0.52`, CES=`2.72`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (23.91), Sol Ring (15.44), Champion of the Path (14.09), Nissa, Resurgent Animist (10.95), Delighted Halfling (9.75), Exploration (9.22)
- **Bottom Proactive Watchlist:** Lumra, Bellow of the Woods (-2.41), Awaken the Woods (-1.99), Commercial District (-1.71), Dryad Arbor (-1.67), Scapeshift (-1.13), Splendid Reclamation (-0.86)

</details>