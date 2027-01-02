# Reporte Ejecutivo 3 Capas — Oloro, Ageless Ascetic

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **43.75%** vs Unlimited **37.5%**, p=1.0). **Conviene empezar por Budget ($466.29) y ahorrar $2958.20** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **85/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (48.3%)** (con protección en mano: **~5 de cada 10 partidas (47.0%)**; turno letal promedio: **T7.59**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.7%)** (retraso medio **0.16 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.1%)** (re-cast comandante **89.3%**, sobrevivís wipes **41%**).
- **Partidas 4v4 reales en MTG Forge:** **37.5% de victorias** (6/16 vs 25% base · ~5.17 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **37.5%** (6/16) vs Budget **43.75%** (7/16) · Δ=6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **72.5/100** (DFCs=3, Shuffles=10, Contadores=2) | Cartas de alto Salt: **3** | Volatilidad de precio 7d: **±$124.9**.
- **Track Budget:** **$460.32** | Score **83/100** | Cierre T7 **33%** | Resiliencia **83.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · **32 partidas Forge 4v4** · **121.68 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Oloro, Ageless Ascetic**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Enduring Tenacity, Thraben Charm, Vito, Thorn of the Dusk Rose**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **57%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**24** permanentes) · dependencia de cementerio (**1.5%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Test of Endurance | Gleaming Splendor | +0.00 | Baja / ruido | 42.8% |
| Pendiente | `REGRESSION` | Faerie Mastermind | Sky Crier | -0.68 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faerie Mastermind | Storm Fleet Negotiator | -1.56 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faerie Mastermind | Iymrith, Desert Doom | -3.44 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faerie Mastermind | Niv-Mizzet, Ghost Counsel | -6.38 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faerie Mastermind | Dream Trawler | -6.67 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Test of Endurance | Sheltered by Ghosts | -7.63 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Test of Endurance | Lich's Mastery | -9.12 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `735` vars (288.7 ms) · Corpus `10 Mox + 49 Arch (1309 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 16.24 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.03 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 18.08 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 76.03 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 359.19 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.94 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.2 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$124.9` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[18.5, 61.4]`
- **Karsten Delta:** `1.64` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.02%`
- **Grafo de Sinergia:** PPR connected=`0.646`, Louvain Q=`0.2551`, Compression=`0.64`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (16.94), Enduring Tenacity (14.86), Thraben Charm (14.55), Vito, Thorn of the Dusk Rose (13.84), Aetherflux Reservoir (11.84), Test of Endurance (11.04)
- **Bottom Proactive Watchlist:** Supreme Verdict (-0.81), Wrath of God (-0.55), Toxic Deluge (-0.3), Withering Curse (-0.03), Arcane Denial (0.23), Anguished Unmaking (0.24)

</details>