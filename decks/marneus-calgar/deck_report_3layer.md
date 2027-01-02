# Reporte Ejecutivo 3 Capas — Marneus Calgar

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **18.75%** vs Budget **6.25%** en Forge 4v4 por **+$3100.23** de diferencia (Score 87/100 vs 79/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **87/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (73.4%)** (con protección en mano: **~7 de cada 10 partidas (70.8%)**; turno letal promedio: **T6.83**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (90.4%)** (retraso medio **0.16 turnos**, **36 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.8%)** (re-cast comandante **92.5%**, sobrevivís wipes **30.8%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.12 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **6.25%** (1/16) · Δ=-12.5 pp (p=0.5996).
- **Experiencia en mesa física:** Fricción **56.5/100** (DFCs=3, Shuffles=6, Contadores=2) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$54.86**.
- **Track Budget:** **$462.01** | Score **79/100** | Cierre T7 **57.6%** | Resiliencia **83.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · **32 partidas Forge 4v4** · **67.13 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Marneus Calgar**) protegiendo el primer motor clave (MVPs de mayor impacto: **Bastion Protector, Sol Ring, Akroma's Will, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **65.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Teysa Karlov | Prince Imrahil the Fair | +4.02 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Teysa Karlov | Loran of the Third Path | +1.33 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Teysa Karlov | The Queen of Dale | +1.33 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Leave No Trace | +0.86 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Teysa Karlov | Vanguard Suppressor | +0.60 | Muy alta (>99%) | 99.8% |
| Pendiente | `SIDEGRADE` | Teysa Karlov | Cybernetica Datasmith | -0.28 | Baja / ruido | 9.6% |
| Pendiente | `REGRESSION` | Teysa Karlov | Oscorp Research Team | -0.60 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Teysa Karlov | Wan Shi Tong, Librarian | -2.24 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `588` vars (249.1 ms) · Corpus `10 Mox + 26 Arch (897 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.82 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.25 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.9 s | Upgrades applied -> auto_20270102_023839.txt |
| Final Deep Validation | `OK` | 15.91 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 25.07 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 388.9 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.61 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.77 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$54.86` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `1.03` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.641`, Louvain Q=`0.2143`, Compression=`0.54`, CES=`0.7`
- **Top MVPs (Ablation):** Bastion Protector (13.28), Sol Ring (12.96), Akroma's Will (11.62), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (10.04), Emrakul's Messenger (8.63), Commissar Severina Raine (8.46)
- **Bottom Proactive Watchlist:** Elspeth, Sun's Champion (-4.77), Martial Coup (-2.78), Kaya's Guile (-0.99), Anointed Procession (-0.91), Mnemonic Betrayal (-0.72), Mirkwood Bats (-0.21)

</details>