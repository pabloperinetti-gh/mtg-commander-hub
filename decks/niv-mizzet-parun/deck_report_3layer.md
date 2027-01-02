# Reporte Ejecutivo 3 Capas — Niv-Mizzet, Parun

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Unlimited rinde **18.75%** vs Budget **12.5%** en Forge 4v4 por **+$1820.95** de diferencia (Score 86/100 vs 84/100).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (21.3%)** (con protección en mano: **~2 de cada 10 partidas (21.2%)**; turno letal promedio: **T8.34**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.5%)** (retraso medio **0.15 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (70.5%)** (re-cast comandante **90.6%**, sobrevivís wipes **41.2%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~5.14 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **12.5%** (2/16) · Δ=-6.25 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **69.5/100** (DFCs=7, Shuffles=6, Contadores=3) | Cartas de alto Salt: **2** | Volatilidad de precio 7d: **±$107.29**.
- **Track Budget:** **$454.54** | Score **84/100** | Cierre T7 **11.5%** | Resiliencia **60.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · **32 partidas Forge 4v4** · **99.95 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.15` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Niv-Mizzet, Parun**) protegiendo el primer motor clave (MVPs de mayor impacto: **Monument to Endurance, Jace, Wielder of Mysteries, Wheel of Misfortune, Chandra's Ignition**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **69.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**13** permanentes) · dependencia de cementerio (**4.4%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Delayed Blast Fireball | Overload | +0.83 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Delayed Blast Fireball | Boomerang Basics | +0.79 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Delayed Blast Fireball | Blink of an Eye | +0.79 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `REGRESSION` | Veyran, Voice of Duality | Niv-Mizzet, the Firemind | -1.07 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Delayed Blast Fireball | Kozilek's Command | -1.08 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jace, Wielder of Mysteries | The Theorist, Jace Beleren | -20.90 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jace, Wielder of Mysteries | Teferi, Temporal Pilgrim | -22.03 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Jace, Wielder of Mysteries | Ugin, the Spirit Dragon | -24.16 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `527` vars (307.4 ms) · Corpus `10 Mox + 0 Arch (737 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.89 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.87 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.1 s | Upgrades applied -> auto_20261231_215602.txt |
| Final Deep Validation | `OK` | 17.86 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 44.18 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 376.06 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 3.22 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.63 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$107.29` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `3.73` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.821`, Louvain Q=`0.1503`, Compression=`0.72`, CES=`0.7`
- **Top MVPs (Ablation):** Monument to Endurance (23.94), Jace, Wielder of Mysteries (22.93), Wheel of Misfortune (22.06), Chandra's Ignition (18.86), Ragavan, Nimble Pilferer (7.57), Sol Ring (4.84)
- **Bottom Proactive Watchlist:** Sea Gate Restoration // Sea Gate, Reborn (-0.86), Aetherize (-0.85), Storm-Kiln Artist (-0.42), Prismari Command (-0.33), Strike It Rich (-0.26), Deflecting Swat (-0.08)

</details>