# Reporte Ejecutivo 3 Capas — Valgavoth, Harrower of Souls

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$466.59** ahorra **$1044.88** frente a Unlimited **$1511.47** manteniendo Score **70/100** (Δ +3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **67/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (38.2%)** (con protección en mano: **~3 de cada 10 partidas (32.0%)**; turno letal promedio: **T7.84**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.1%)** (retraso medio **0.21 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (76.0%)** (re-cast comandante **89.7%**, sobrevivís wipes **9.6%**).
- **Experiencia en mesa física:** Fricción **69/100** (DFCs=6, Shuffles=6, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$60.57**.
- **Track Budget:** **$466.59** | Score **70/100** | Cierre T7 **35.3%** | Resiliencia **76.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **147.91 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Valgavoth, Harrower of Souls**) protegiendo el primer motor clave (MVPs de mayor impacto: **Ojer Axonil, Deepest Might // Temple of Power, Bloodthirsty Conqueror, The Lord of Pain, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **39.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**22** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Mayhem Devil | Stormfist Crusader | +3.39 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Mayhem Devil | Viv Vision, Teen Synthezoid | +2.20 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Mayhem Devil | Rankle, Master of Pranks | +1.47 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Mayhem Devil | Shelob, Dread Weaver | +0.50 | Alta (>95%) | 90.8% |
| Pendiente | `SIDEGRADE` | Mayhem Devil | Sahir, Visitor in Darkness | -0.11 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Mayhem Devil | Star Athlete | -0.34 | Baja / ruido | 0.2% |
| Pendiente | `REGRESSION` | Mayhem Devil | Lion Vulture | -0.54 | Alta (>95%) | 0.6% |
| Pendiente | `REGRESSION` | Mayhem Devil | Archon of Cruelty | -1.70 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `528` vars (277.7 ms) · Corpus `10 Mox + 36 Arch (827 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.12 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.58 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.91 s | Upgrades applied -> auto_20270101_010102.txt |
| Final Deep Validation | `OK` | 20.08 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 103.95 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$60.57` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.06` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.592`, Louvain Q=`0.3191`, Compression=`0.42`, CES=`1.39`
- **Top MVPs (Ablation):** Ojer Axonil, Deepest Might // Temple of Power (16.74), Bloodthirsty Conqueror (15.36), The Lord of Pain (15.28), Sol Ring (14), Blood Artist (11.5), Gleeful Arsonist (11.49)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-3.56), Smoldering Marsh (-2.92), Bolt Bend (-2.26), Manabarbs (-2), Spiteful Visions (-1.56), Blasphemous Act (-0.95)

</details>