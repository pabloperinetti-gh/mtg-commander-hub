# Reporte Ejecutivo 3 Capas — Auntie Ool, Cursewretch

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$477.56** ahorra **$1833.93** frente a Unlimited **$2311.49** manteniendo Score **84/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (71.7%)** (con protección en mano: **~6 de cada 10 partidas (62.1%)**; turno letal promedio: **T6.88**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.8%)** (retraso medio **0.16 turnos**, **39 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.1%)** (re-cast comandante **88%**, sobrevivís wipes **5.2%**).
- **Experiencia en mesa física:** Fricción **78.5/100** (DFCs=5, Shuffles=9, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$27.18**.
- **Track Budget:** **$477.56** | Score **84/100** | Cierre T7 **60.9%** | Resiliencia **81.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **92.29 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Auntie Ool, Cursewretch**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Finale of Devastation, Sol Ring, Triumph of the Hordes**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`6` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **50%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**5**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Maha, Its Feathers Night | Glissa Sunslayer | +1.19 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Vandalblast | Overload | +1.02 | Muy alta (>99%) | 94.6% |
| Pendiente | `REGRESSION` | Maha, Its Feathers Night | Village Pillagers | -0.58 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Maha, Its Feathers Night | Yawgmoth, Thran Physician | -0.86 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sylvan Library | Blowfly Infestation | -3.30 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Stinging Shot | -7.26 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Smash to Smithereens | -8.30 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Finale of Devastation | Smash to Dust | -9.54 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `537` vars (51.4 ms) · Corpus `10 Mox + 29 Arch (819 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 20.43 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.72 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.11 s | Upgrades applied -> auto_20270101_210840.txt |
| Final Deep Validation | `OK` | 26.16 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 30.94 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$27.18` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.42` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.581`, Louvain Q=`0.1612`, Compression=`0.64`, CES=`0.71`
- **Top MVPs (Ablation):** Deathrite Shaman (15.27), Finale of Devastation (14.78), Sol Ring (12.61), Triumph of the Hordes (9.05), Delighted Halfling (7.86), Moonshadow (7.31)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-5.3), Black Sun's Zenith (-5.04), Nest of Scarabs (-1.31), Kulrath Knight (-0.96), Flourishing Defenses (-0.78), Golgari Charm (-0.43)

</details>