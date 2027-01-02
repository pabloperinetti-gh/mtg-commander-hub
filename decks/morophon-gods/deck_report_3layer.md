# Reporte Ejecutivo 3 Capas — Morophon, the Boundless

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$469.77** ahorra **$6900.35** frente a Unlimited **$7370.12** manteniendo Score **74/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **75/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (50.8%)** (con protección en mano: **~4 de cada 10 partidas (38.4%)**; turno letal promedio: **T7.5**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (85.0%)** (retraso medio **0.29 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (66.4%)** (re-cast comandante **59.4%**, sobrevivís wipes **11.7%**).
- **Experiencia en mesa física:** Fricción **88.5/100** (DFCs=3, Shuffles=15, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$34.29**.
- **Track Budget:** **$469.77** | Score **74/100** | Cierre T7 **42%** | Resiliencia **63.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,940,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **73.52 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.29` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Morophon, the Boundless**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Akroma's Will, Jodah, the Unifier, Thor, God of Thunder**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`28` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **47.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**12** permanentes) · dependencia de cementerio (**1.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | God-Eternal Oketra | Purphoros, God of the Forge | +11.47 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Hallowed Fountain | Yavimaya, Cradle of Growth | +2.62 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Fist of Suns | Spear of Heliod | +1.06 | Muy alta (>99%) | 97.4% |
| Pendiente | `SIDEGRADE` | Hallowed Fountain | Nykthos, Shrine to Nyx | -0.26 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Hallowed Fountain | Three Tree City | -0.59 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Counterspell | -4.09 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Vandalblast | -4.27 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Birds of Paradise | Kruphix, God of Horizons | -7.96 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `460` vars (25.3 ms) · Corpus `10 Mox + 0 Arch (649 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 16.19 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.96 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 44.61 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$34.29` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.15` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.577`, Louvain Q=`0.2244`, Compression=`0.8`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (19.34), Akroma's Will (13.41), Jodah, the Unifier (11.68), Thor, God of Thunder (10.77), Delighted Halfling (10.36), Utopia Sprawl (9.59)
- **Bottom Proactive Watchlist:** Leyline Binding (-3.93), Supreme Verdict (-1.09), Underground Sea (0.12), Shared Animosity (0.13), Xenagos, God of Revels (0.21), Deflecting Swat (0.22)

</details>