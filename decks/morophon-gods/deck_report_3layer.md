# Reporte Ejecutivo 3 Capas — Morophon, the Boundless

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$470.46** ahorra **$6715.84** frente a Unlimited **$7186.30** manteniendo Score **80/100** (Δ -4.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (60.7%)** (con protección en mano: **~5 de cada 10 partidas (54.3%)**; turno letal promedio: **T7.25**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.8%)** (retraso medio **0.25 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (74.4%)** (re-cast comandante **64.3%**, sobrevivís wipes **20.1%**).
- **Experiencia en mesa física:** Fricción **68/100** (DFCs=4, Shuffles=9, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$34.51**.
- **Track Budget:** **$470.46** | Score **80/100** | Cierre T7 **53%** | Resiliencia **71.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,920,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **70.41 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.25` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Morophon, the Boundless**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Anzrag, the Quake-Mole, Akroma's Will, Thor, God of Thunder**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`30` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **52%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**8** permanentes) · dependencia de cementerio (**1.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Faeburrow Elder | Magda, Brazen Outlaw | +10.16 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Faeburrow Elder | Purphoros, God of the Forge | +8.14 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Faeburrow Elder | Keranos, God of Storms | +1.00 | Muy alta (>99%) | 97.4% |
| Pendiente | `SIDEGRADE` | Faeburrow Elder | Pharika, God of Affliction | -0.13 | Baja / ruido | 3.8% |
| Pendiente | `SIDEGRADE` | Faeburrow Elder | Heliod, God of the Sun | -0.42 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Faeburrow Elder | Purphoros, Bronze-Blooded | -0.91 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faeburrow Elder | Xenagos, God of Revels | -1.27 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Faeburrow Elder | Kruphix, God of Horizons | -2.10 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `463` vars (56.5 ms) · Corpus `10 Mox + 0 Arch (649 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 28 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.32 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 30.62 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$34.51` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.79` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.667`, Louvain Q=`0.256`, Compression=`0.82`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (17.02), Anzrag, the Quake-Mole (16.08), Akroma's Will (12.42), Thor, God of Thunder (11.31), Jodah, the Unifier (10.06), Thraben Charm (9.53)
- **Bottom Proactive Watchlist:** Final Showdown (-1.75), Wrath of God (-1.09), Badlands (0.75), Underground Sea (0.82), Swan Song (0.96), Reidane, God of the Worthy // Valkmira, Protector's Shield (0.99)

</details>