# Reporte Ejecutivo 3 Capas — Jin Sakai, Ghost of Tsushima

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$465.03** ahorra **$3154.08** frente a Unlimited **$3619.11** manteniendo Score **77/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (49.5%)** (con protección en mano: **~5 de cada 10 partidas (46.5%)**; turno letal promedio: **T7.5**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.3%)** (retraso medio **0.17 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.8%)** (re-cast comandante **95.7%**, sobrevivís wipes **27%**).
- **Experiencia en mesa física:** Fricción **76/100** (DFCs=4, Shuffles=11, Contadores=2) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$78.07**.
- **Track Budget:** **$465.03** | Score **77/100** | Cierre T7 **35.2%** | Resiliencia **76.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **66.83 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Jin Sakai, Ghost of Tsushima**) protegiendo el primer motor clave (MVPs de mayor impacto: **Akroma's Will, Genji Glove, Cloud, Midgar Mercenary, Stoneforge Mystic**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`15` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **48.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**21** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Venat, Heart of Hydaelyn // Hydaelyn, the Mothercrystal | +1.90 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Geordi La Forge, Innovator | +1.83 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Loran of the Third Path | +1.72 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Aerial Extortionist | +1.59 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Snooping Page | +1.45 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Sakashima of a Thousand Faces | Nimble Brigand | +0.83 | Muy alta (>99%) | 99.8% |
| Pendiente | `SIDEGRADE` | Sakashima of a Thousand Faces | Aang, Swift Savior // Aang and La, Ocean's Fury | -0.11 | Baja / ruido | 0% |
| ✓ Aplicado | `REGRESSION` | Sakashima of a Thousand Faces | Wan Shi Tong, Librarian | -2.91 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `736` vars (65.4 ms) · Corpus `10 Mox + 39 Arch (1135 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 13.44 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.72 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.94 s | Upgrades applied -> auto_20270102_023713.txt |
| Final Deep Validation | `OK` | 15.59 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.7 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$78.07` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.26` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.04%`
- **Grafo de Sinergia:** PPR connected=`0.558`, Louvain Q=`0.2392`, Compression=`0.66`, CES=`0.71`
- **Top MVPs (Ablation):** Akroma's Will (53.78), Genji Glove (28.98), Cloud, Midgar Mercenary (17.01), Stoneforge Mystic (13.7), Sol Ring (11.64), Open the Armory (11.23)
- **Bottom Proactive Watchlist:** Austere Command (-6.76), Hammer of Nazahn (-4.32), Wan Shi Tong, Librarian (-2.7), Mithril Coat (-1.54), Sword of Feast and Famine (-1.22), Swiftfoot Boots (-0.71)

</details>