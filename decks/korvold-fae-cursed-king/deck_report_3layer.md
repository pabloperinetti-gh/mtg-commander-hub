# Reporte Ejecutivo 3 Capas — Korvold, Fae-Cursed King

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **18.75%** vs Unlimited **18.75%**, p=1.0). **Conviene empezar por Budget ($468.76) y ahorrar $2237.35** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **87/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (75.3%)** (con protección en mano: **~6 de cada 10 partidas (59.7%)**; turno letal promedio: **T6.69**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.7%)** (retraso medio **0.18 turnos**, **41 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.2%)** (re-cast comandante **86.5%**, sobrevivís wipes **10.7%**).
- **Partidas 4v4 reales en MTG Forge:** **18.75% de victorias** (3/16 vs 25% base · ~4.95 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **18.75%** (3/16) vs Budget **18.75%** (3/16) · Δ=0.0 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **82.5/100** (DFCs=5, Shuffles=13, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$44.28**.
- **Track Budget:** **$468.76** | Score **86/100** | Cierre T7 **70%** | Resiliencia **89.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · **32 partidas Forge 4v4** · **189.71 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Korvold, Fae-Cursed King**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Finale of Devastation, Smaug the Magnificent, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **67.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**7** permanentes) · dependencia de cementerio (**6.3%**) · respuestas a tierras molestas (**5**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Legolas's Quick Reflexes | +6.83 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bloom Tender | Priest of Forgotten Gods | +4.68 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Red Elemental Blast | +2.70 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Pyroblast | +2.70 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Rakdos Charm | +2.20 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Heritage Reclamation | +2.11 | Muy alta (>99%) | 99.8% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Witherbloom Charm | +2.08 | Muy alta (>99%) | 99.6% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bloom Tender | Valgavoth, Harrower of Souls | +0.82 | Muy alta (>99%) | 95.2% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `774` vars (489.8 ms) · Corpus `10 Mox + 41 Arch (1162 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.02 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.36 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.07 s | Upgrades applied -> auto_20270101_211631.txt |
| Final Deep Validation | `OK` | 36.41 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 114.55 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 380.49 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 1.36 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 1.58 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$44.28` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[6.6, 43.0]`
- **Karsten Delta:** `5.1` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.724`, Louvain Q=`0.1568`, Compression=`0.63`, CES=`2.81`
- **Top MVPs (Ablation):** Deathrite Shaman (14.46), Finale of Devastation (12.19), Smaug the Magnificent (11.32), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (10.75), Sol Ring (9.6), Priest of Forgotten Gods (9.55)
- **Bottom Proactive Watchlist:** Tyvar's Stand (-2.33), Agadeem's Awakening // Agadeem, the Undercrypt (-1.96), Culling Ritual (-0.96), Mithril Coat (-0.86), The Reaver Cleaver (-0.73), Swiftfoot Boots (-0.42)

</details>