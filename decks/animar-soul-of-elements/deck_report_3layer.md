# Reporte Ejecutivo 3 Capas — Animar, Soul of Elements

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$475.37** ahorra **$2786.93** frente a Unlimited **$3262.30** manteniendo Score **78/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (43.2%)** (con protección en mano: **~3 de cada 10 partidas (33.5%)**; turno letal promedio: **T7.65**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.4%)** (retraso medio **0.22 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (75.2%)** (re-cast comandante **85.6%**, sobrevivís wipes **15.8%**).
- **Experiencia en mesa física:** Fricción **59/100** (DFCs=4, Shuffles=9, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$45.28**.
- **Track Budget:** **$475.37** | Score **78/100** | Cierre T7 **29.1%** | Resiliencia **78.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **185.16 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.22` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Animar, Soul of Elements**) protegiendo el primer motor clave (MVPs de mayor impacto: **Craterhoof Behemoth, Ragavan, Nimble Pilferer, Sol Ring, Formidable Speaker**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`17` respuestas de stack / `5` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **74.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**8** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Vizier of the Menagerie | Faerie Mastermind | +4.17 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Vizier of the Menagerie | Ornithopter of Paradise | +2.69 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Vizier of the Menagerie | Chasm Skulker | +1.39 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Vizier of the Menagerie | Cloud of Faeries | +1.36 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Apex Devastator | Vision, Synthezoid Avenger | +0.50 | Alta (>95%) | 98.4% |
| Pendiente | `CONFIRMED_UPGRADE` | Vizier of the Menagerie | Stratus Dancer | +0.48 | Muy alta (>99%) | 94.4% |
| Pendiente | `SIDEGRADE` | Vizier of the Menagerie | The Goose Mother | +0.41 | Baja / ruido | 87.4% |
| Pendiente | `REGRESSION` | Vizier of the Menagerie | Zoanthrope | -2.34 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `494` vars (531 ms) · Corpus `10 Mox + 0 Arch (693 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 39.38 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 26.88 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 4.83 s | Upgrades applied -> auto_20270101_211740.txt |
| Final Deep Validation | `OK` | 57.17 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 54.58 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$45.28` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.12` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.659`, Louvain Q=`0.2688`, Compression=`0.63`, CES=`0.71`
- **Top MVPs (Ablation):** Craterhoof Behemoth (26.01), Ragavan, Nimble Pilferer (13.82), Sol Ring (9.46), Formidable Speaker (8.87), Rattleclaw Mystic (8.68), Fierce Empath (7.91)
- **Bottom Proactive Watchlist:** The Great Henge (-2.92), Hydroid Krasis (-1.96), Benevolent Hydra (-1.4), Goldvein Hydra (-1.06), Rhythm of the Wild (-0.54), Deflecting Swat (-0.45)

</details>