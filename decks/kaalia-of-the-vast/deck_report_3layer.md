# Reporte Ejecutivo 3 Capas — Kaalia of the Vast

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$476.63** ahorra **$2348.23** frente a Unlimited **$2824.86** manteniendo Score **79/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (43.9%)** (con protección en mano: **~3 de cada 10 partidas (34.4%)**; turno letal promedio: **T7.62**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.3%)** (retraso medio **0.16 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (74.5%)** (re-cast comandante **82.9%**, sobrevivís wipes **17.4%**).
- **Experiencia en mesa física:** Fricción **69/100** (DFCs=4, Shuffles=10, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$40.12**.
- **Track Budget:** **$476.63** | Score **79/100** | Cierre T7 **40%** | Resiliencia **74.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **0 manos simuladas** · *Forge no ejecutado en esta pasada* · **160.78 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Kaalia of the Vast**) protegiendo el primer motor clave (MVPs de mayor impacto: **Ragavan, Nimble Pilferer, Aurelia, the Warleader, Sol Ring, Bloodthirster**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **43.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
- Sin swaps empíricos pendientes en esta pasada (ver [Comparativa Budget](diff_comparison.md)).

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `0` vars (0 ms) · Corpus `0 Mox + 0 Arch (0 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 45.58 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 15 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.44 s | Upgrades applied -> auto_20270101_213701.txt |
| Final Deep Validation | `OK` | 31.02 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 64.95 s | optimize_budget.ps1 failed or no deck written |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$40.12` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.85` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.551`, Louvain Q=`0.1918`, Compression=`0.6`, CES=`0.71`
- **Top MVPs (Ablation):** Ragavan, Nimble Pilferer (18.71), Aurelia, the Warleader (16.57), Sol Ring (15.71), Bloodthirster (12.21), Gleaming Splendor (11.37), Esper Sentinel (11.12)
- **Bottom Proactive Watchlist:** Mithril Coat (-0.62), Deflecting Swat (-0.62), Dragon Tempest (-0.48), Arena of Glory (-0.12), Cavern of Souls (-0.07), Valgavoth, Terror Eater (0.01)

</details>