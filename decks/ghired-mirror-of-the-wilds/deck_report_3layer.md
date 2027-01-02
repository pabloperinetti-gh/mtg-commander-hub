# Reporte Ejecutivo 3 Capas — Ghired, Mirror of the Wilds

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$473.90** ahorra **$1965.38** frente a Unlimited **$2439.28** manteniendo Score **80/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (70.1%)** (con protección en mano: **~6 de cada 10 partidas (59.9%)**; turno letal promedio: **T6.9**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.8%)** (retraso medio **0.2 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (81.8%)** (re-cast comandante **86.3%**, sobrevivís wipes **15%**).
- **Experiencia en mesa física:** Fricción **71.5/100** (DFCs=5, Shuffles=8, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$40.4**.
- **Track Budget:** **$473.9** | Score **80/100** | Cierre T7 **65.3%** | Resiliencia **86%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,860,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **114.28 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.2` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Ghired, Mirror of the Wilds**) protegiendo el primer motor clave (MVPs de mayor impacto: **Purphoros, God of the Forge, Finale of Devastation, Skullclamp, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **67.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Enduring Vitality | Jaxis, the Troublemaker | +2.64 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Enduring Vitality | Loran of the Third Path | +0.61 | Muy alta (>99%) | 99% |
| Pendiente | `REGRESSION` | Enduring Vitality | Charming Scoundrel | -1.10 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Veil of Summer | -1.34 | Muy alta (>99%) | 0.2% |
| Pendiente | `REGRESSION` | Nature's Lore | Vigorbloom Charm | -1.51 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Collective Resistance | -1.67 | Muy alta (>99%) | 0.2% |
| Pendiente | `REGRESSION` | Nature's Lore | Heritage Reclamation | -1.87 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Kozilek's Command | -4.26 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `520` vars (408.3 ms) · Corpus `10 Mox + 0 Arch (701 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 30.16 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 16.1 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.39 s | Upgrades applied -> auto_20270101_213732.txt |
| Final Deep Validation | `OK` | 26.77 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.59 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$40.4` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.27` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.532`, Louvain Q=`0.1693`, Compression=`0.49`, CES=`0.71`
- **Top MVPs (Ablation):** Purphoros, God of the Forge (13.6), Finale of Devastation (10.7), Skullclamp (9.19), Sol Ring (9.16), Stone of Erech (9.13), Esper Sentinel (8.09)
- **Bottom Proactive Watchlist:** Anointed Procession (-1.93), Esika's Chariot (-1.75), Parallel Lives (-1.64), Galadriel's Dismissal (-0.82), Deflecting Swat (-0.71), Molten Duplication (0.07)

</details>