# Reporte Ejecutivo 3 Capas — Ghalta, Primal Hunger

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$470.22** ahorra **$139.46** frente a Unlimited **$609.68** manteniendo Score **79/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (69.1%)** (con protección en mano: **~5 de cada 10 partidas (53.5%)**; turno letal promedio: **T6.89**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (94.2%)** (retraso medio **0.07 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~5 de cada 10 partidas (54.2%)** (re-cast comandante **30.4%**, sobrevivís wipes **11.6%**).
- **Experiencia en mesa física:** Fricción **38/100** (DFCs=2, Shuffles=4, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$36.38**.
- **Track Budget:** **$470.22** | Score **79/100** | Cierre T7 **64.2%** | Resiliencia **50.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,360,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **128.27 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.07` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Ghalta, Primal Hunger**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Outcaster Trailblazer, Bugenhagen, Wise Elder, Herd Heirloom**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **56.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**8** permanentes) · dependencia de cementerio (**1.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Last March of the Ents | Collective Resistance | +3.86 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Last March of the Ents | Heritage Reclamation | +3.79 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Last March of the Ents | Fight for the Throne | +2.24 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Last March of the Ents | Force of Vigor | +1.11 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Last March of the Ents | Kozilek's Command | +0.31 | Baja / ruido | 55.8% |
| Pendiente | `REGRESSION` | Evendo, Waking Haven | Yavimaya Hollow | -0.57 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Evendo, Waking Haven | War Room | -0.57 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Evendo, Waking Haven | Bonders' Enclave | -0.57 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `546` vars (28.9 ms) · Corpus `10 Mox + 36 Arch (957 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.98 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.54 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.08 s | Upgrades applied -> auto_20270101_003552.txt |
| Final Deep Validation | `OK` | 14.27 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 88.34 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$36.38` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.53` | **U_max:** `3` | **Colorless Headroom:** `2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.652`, Louvain Q=`0.2099`, Compression=`0.63`, CES=`3.39`
- **Top MVPs (Ablation):** Sol Ring (13.46), Outcaster Trailblazer (12.65), Bugenhagen, Wise Elder (11.54), Herd Heirloom (10.88), Finale of Devastation (10.28), Fanatic of Rhonas (9.42)
- **Bottom Proactive Watchlist:** Monstrous Onslaught (-2.47), Rishkar's Expertise (-2.25), The Great Henge (-1.67), Whiptongue Hydra (-0.03), Wrap in Vigor (0.17), Evendo, Waking Haven (0.49)

</details>