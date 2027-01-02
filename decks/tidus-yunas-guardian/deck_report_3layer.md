# Reporte Ejecutivo 3 Capas — Tidus, Yuna's Guardian

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$460.77** ahorra **$2090.04** frente a Unlimited **$2550.81** manteniendo Score **82/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (55.3%)** (con protección en mano: **~5 de cada 10 partidas (53.5%)**; turno letal promedio: **T7.37**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.5%)** (retraso medio **0.21 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (85.4%)** (re-cast comandante **95.5%**, sobrevivís wipes **29.2%**).
- **Experiencia en mesa física:** Fricción **81/100** (DFCs=4, Shuffles=9, Contadores=3) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$46.36**.
- **Track Budget:** **$460.77** | Score **82/100** | Cierre T7 **50.4%** | Resiliencia **83.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **96.04 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Tidus, Yuna's Guardian**) protegiendo el primer motor clave (MVPs de mayor impacto: **Akroma's Will, Generous Pup, Wakka, Devoted Guardian, Tromell, Seymour's Butler**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`16` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **54.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**15** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Chocobo Knights | Wakka, Devoted Guardian | +9.68 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Chocobo Knights | O'aka, Traveling Merchant | +3.01 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Chocobo Knights | Loran of the Third Path | +2.05 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Chocobo Knights | Dion, Bahamut's Dominant // Bahamut, Warden of Light | +0.00 | Baja / ruido | 0% |
| ✓ Aplicado | `SIDEGRADE` | Chocobo Knights | Tadeas, Juniper Ascendant | -0.28 | Baja / ruido | 2.2% |
| Pendiente | `REGRESSION` | Chocobo Knights | Pensive Professor | -0.57 | Alta (>95%) | 0.6% |
| Pendiente | `REGRESSION` | Chocobo Knights | Ingenious Prodigy | -1.27 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Chocobo Knights | Wan Shi Tong, Librarian | -2.01 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `562` vars (78.3 ms) · Corpus `10 Mox + 26 Arch (837 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 20.69 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 8.32 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.69 s | Upgrades applied -> auto_20270102_023202.txt |
| Final Deep Validation | `OK` | 27.35 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 35.09 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$46.36` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.19` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.603`, Louvain Q=`0.1803`, Compression=`0.54`, CES=`0.71`
- **Top MVPs (Ablation):** Akroma's Will (17.19), Generous Pup (16.65), Wakka, Devoted Guardian (15.88), Tromell, Seymour's Butler (15.61), Guiding Hydra (12.05), Sol Ring (9.68)
- **Bottom Proactive Watchlist:** Inexorable Tide (-5.72), Wave Goodbye (-1.82), The Earth Crystal (-1.52), Ouroboroid (-0.52), Swan Song (0.24), Clever Concealment (0.24)

</details>