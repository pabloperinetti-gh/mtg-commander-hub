# Reporte Ejecutivo 3 Capas — Arabella, Abandoned Doll

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$475.55** ahorra **$740.76** frente a Unlimited **$1216.31** manteniendo Score **85/100** (Δ +3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **82/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (53.7%)** (con protección en mano: **~4 de cada 10 partidas (44.7%)**; turno letal promedio: **T7.37**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.6%)** (retraso medio **0.2 turnos**, **36 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.7%)** (re-cast comandante **95.7%**, sobrevivís wipes **11.8%**).
- **Experiencia en mesa física:** Fricción **48/100** (DFCs=4, Shuffles=4, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$24.74**.
- **Track Budget:** **$475.55** | Score **85/100** | Cierre T7 **50.8%** | Resiliencia **88.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **325.12 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.2` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Arabella, Abandoned Doll**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Ragavan, Nimble Pilferer, Warleader's Call, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **70.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Shared Animosity | Dawn of Hope | +4.39 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Mana Confluence | +2.89 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Mirrex | +2.89 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | City of Brass | +2.89 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Scavenger Grounds | Exotic Orchard | +2.89 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Shared Animosity | Sheltered by Ghosts | +0.86 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Scavenger Grounds | Castle Ardenvale | +0.70 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Scavenger Grounds | Fountainport | +0.00 | Baja / ruido | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `567` vars (414.3 ms) · Corpus `10 Mox + 8 Arch (807 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 175.34 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 50.67 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.82 s | Upgrades applied -> auto_20270101_205953.txt |
| Final Deep Validation | `OK` | 48.01 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 44.53 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$24.74` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.67` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.808`, Louvain Q=`0.1458`, Compression=`0.52`, CES=`1.4`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (15.8), Ragavan, Nimble Pilferer (14.23), Warleader's Call (12.5), Sol Ring (11.93), Skullclamp (10.29), Esper Sentinel (10.1)
- **Bottom Proactive Watchlist:** Secure the Wastes (-2.26), Song of Totentanz (-2.18), Dusk // Dawn (-2.18), The Battle of Bywater (-1.22), Will of the Mardu (-1.22), City on Fire (-1.13)

</details>