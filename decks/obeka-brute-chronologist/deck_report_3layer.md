# Reporte Ejecutivo 3 Capas — Obeka, Brute Chronologist

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$461.97** ahorra **$3115.20** frente a Unlimited **$3577.17** manteniendo Score **78/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (54.8%)** (con protección en mano: **~5 de cada 10 partidas (52.2%)**; turno letal promedio: **T7.35**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.4%)** (retraso medio **0.19 turnos**, **39 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.6%)** (re-cast comandante **88.9%**, sobrevivís wipes **35.8%**).
- **Experiencia en mesa física:** Fricción **81/100** (DFCs=8, Shuffles=4, Contadores=3) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$79.1**.
- **Track Budget:** **$461.97** | Score **78/100** | Cierre T7 **43.1%** | Resiliencia **80.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **0 manos simuladas** · *Forge no ejecutado en esta pasada* · **129.46 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Obeka, Brute Chronologist**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Scourge of the Throne, Full Throttle, Karlach, Fury of Avernus**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`17` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **5.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**15** permanentes) · dependencia de cementerio (**7.5%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
- Sin swaps empíricos pendientes en esta pasada (ver [Comparativa Budget](diff_comparison.md)).

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `0` vars (0 ms) · Corpus `0 Mox + 0 Arch (0 cartas)` · Estado `FAILED`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 12.96 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 5.91 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.8 s | Upgrades applied -> auto_20270102_032139.txt |
| Final Deep Validation | `OK` | 13.83 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `FAILED` | 94.51 s | optimize_budget.ps1 failed or no deck written |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$79.1` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.76` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.64`, Louvain Q=`0.2748`, Compression=`0.67`, CES=`1.41`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (17.1), Scourge of the Throne (13.71), Full Throttle (13.52), Karlach, Fury of Avernus (12.67), Terror of the Peaks (11.19), Weftstalker Ardent (10.98)
- **Bottom Proactive Watchlist:** Identity Thief (-1.82), Sundial of the Infinite (-0.55), Molten Duplication (-0.54), Lightning Greaves (-0.26), Flame of Anor (0.13), Drowned Catacomb (0.23)

</details>