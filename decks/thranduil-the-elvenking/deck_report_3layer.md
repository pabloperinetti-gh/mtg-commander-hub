# Reporte Ejecutivo 3 Capas — Thranduil, the Elvenking

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **31.25%** vs Unlimited **31.25%**, p=1.0). **Conviene empezar por Budget ($475.63) y ahorrar $2711.61** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **84/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~9 de cada 10 partidas (85.1%)** (con protección en mano: **~8 de cada 10 partidas (77.6%)**; turno letal promedio: **T6.35**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (85.0%)** (retraso medio **0.22 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.1%)** (re-cast comandante **75.9%**, sobrevivís wipes **13.1%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~5.22 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **31.25%** (5/16) · Δ=0.0 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **67.5/100** (DFCs=5, Shuffles=8, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$40.14**.
- **Track Budget:** **$475.63** | Score **87/100** | Cierre T7 **83.3%** | Resiliencia **83%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · **32 partidas Forge 4v4** · **181.73 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.22` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Thranduil, the Elvenking**) protegiendo el primer motor clave (MVPs de mayor impacto: **Devoted Druid, Immaculate Magistrate, Deathrite Shaman, Ezuri, Renegade Leader**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **71.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**3** permanentes) · dependencia de cementerio (**5.9%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Collective Resistance | +1.41 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Origin of Metalbending | +1.41 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Abrupt Decay | +1.36 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Return to Nature | +1.36 | Muy alta (>99%) · ⚠️ colisión bucket | 99.4% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Heritage Reclamation | +1.33 | Muy alta (>99%) | 99.2% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Witherbloom Charm | +1.08 | Muy alta (>99%) | 95.8% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Edric, Spymaster of Trest | Deepwood Denizen | +0.40 | Muy alta (>99%) | 98.4% |
| ✓ Aplicado | `SIDEGRADE` | Edric, Spymaster of Trest | Legolas Greenleaf | +0.19 | Baja / ruido | 36.6% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `692` vars (58.9 ms) · Corpus `10 Mox + 35 Arch (1022 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 26.75 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 22.45 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.75 s | Upgrades applied -> auto_20270101_212256.txt |
| Final Deep Validation | `OK` | 44.08 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 82.79 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 376.24 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.78 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.94 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$40.14` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `3.41` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.7`, Louvain Q=`0.2283`, Compression=`0.67`, CES=`1.51`
- **Top MVPs (Ablation):** Devoted Druid (11.23), Immaculate Magistrate (10.3), Deathrite Shaman (8.3), Ezuri, Renegade Leader (7.38), Sol Ring (7.02), Finale of Devastation (6.17)
- **Bottom Proactive Watchlist:** Harmonized Crescendo (-2.54), Agadeem's Awakening // Agadeem, the Undercrypt (-0.77), Tyvar, Jubilant Brawler (-0.28), Golgari Charm (0.23), Selfless Safewright (0.48), Otawara, Soaring City (0.56)

</details>