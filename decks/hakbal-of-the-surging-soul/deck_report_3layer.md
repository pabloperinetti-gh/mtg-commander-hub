# Reporte Ejecutivo 3 Capas — Hakbal of the Surging Soul

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **37.5%** vs Budget **18.75%** en Forge 4v4 por **+$793.16** de diferencia (Score 86/100 vs 86/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (75.8%)** (con protección en mano: **~7 de cada 10 partidas (73.4%)**; turno letal promedio: **T6.77**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.9%)** (retraso medio **0.21 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.5%)** (re-cast comandante **92.2%**, sobrevivís wipes **22.6%**).
- **Partidas 4v4 reales en MTG Forge:** **37.5% de victorias** (6/16 vs 25% base · ~4.91 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **37.5%** (6/16) vs Budget **18.75%** (3/16) · Δ=-18.75 pp (p=0.4331).
- **Experiencia en mesa física:** Fricción **69/100** (DFCs=4, Shuffles=8, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$36.59**.
- **Track Budget:** **$469.19** | Score **86/100** | Cierre T7 **73.8%** | Resiliencia **87.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · **32 partidas Forge 4v4** · **517.22 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Hakbal of the Surging Soul**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Mindspring Merfolk, Sol Ring, Sage of Fables**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **79.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**0%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Summon: Leviathan | Kiora's Follower | +3.06 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Shapers of Nature | +2.59 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Nakia, Wakandan Operative | +2.42 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Mist Dancer | +2.10 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Tributary Instructor | +1.59 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Zegana, Utopian Speaker | +1.00 | Muy alta (>99%) | 98.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Summon: Leviathan | Merfolk Skydiver | +0.83 | Muy alta (>99%) | 99.4% |
| Pendiente | `REGRESSION` | Summon: Leviathan | Lord of Change | -0.94 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `566` vars (273.5 ms) · Corpus `10 Mox + 80 Arch (922 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 132.76 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 159.74 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.57 s | Upgrades applied -> auto_20270101_205623.txt |
| Final Deep Validation | `OK` | 113.8 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 93.7 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 356.72 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.87 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.1 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$36.59` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[18.5, 61.4]`
- **Karsten Delta:** `2.48` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.649`, Louvain Q=`0.2215`, Compression=`0.54`, CES=`0.71`
- **Top MVPs (Ablation):** Return of the Wildspeaker (12.14), Mindspring Merfolk (11.8), Sol Ring (11.44), Sage of Fables (9.55), Kumena, Tyrant of Orazca (9.03), Daughter of the Deep (8.38)
- **Bottom Proactive Watchlist:** Raise the Palisade (-3.56), Wave Goodbye (-1.82), Sea Gate Restoration // Sea Gate, Reborn (-1.07), Sphere Grid (0.25), Herald of Secret Streams (0.44), Rapid Hybridization (0.48)

</details>