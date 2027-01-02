# Reporte Ejecutivo 3 Capas — Cloud, Ex-SOLDIER

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Empate real en mesa 4v4 (Forge: Budget **31.25%** vs Unlimited **31.25%**, p=1.0). **Conviene empezar por Budget ($458.68) y ahorrar $1767.53** (o proxy libre si tu mesa lo permite).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **87/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (72.8%)** (con protección en mano: **~6 de cada 10 partidas (55.0%)**; turno letal promedio: **T6.71**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.2%)** (retraso medio **0.17 turnos**, **38 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.3%)** (re-cast comandante **87.1%**, sobrevivís wipes **13.4%**).
- **Partidas 4v4 reales en MTG Forge:** **31.25% de victorias** (5/16 vs 25% base · ~4.72 rondas/mesa).
- **Comparativo 4v4 Unlimited vs Budget:** Unlimited **31.25%** (5/16) vs Budget **31.25%** (5/16) · Δ=0.0 pp (p=1.0).
- **Experiencia en mesa física:** Fricción **75.5/100** (DFCs=3, Shuffles=14, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$51.46**.
- **Track Budget:** **$458.68** | Score **82/100** | Cierre T7 **65.5%** | Resiliencia **86.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · **32 partidas Forge 4v4** · **56.04 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.17` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Cloud, Ex-SOLDIER**) protegiendo el primer motor clave (MVPs de mayor impacto: **Tifa, Martial Artist, Kellan, the Fae-Blooded // Birthright Boon, Akroma's Will, Cloud, Midgar Mercenary**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **72.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**23** permanentes) · dependencia de cementerio (**6.2%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Sulu, Space Swashbuckler | Mary Jane Watson | +0.26 | Baja / ruido | 82.8% |
| Pendiente | `SIDEGRADE` | Sulu, Space Swashbuckler | Humble Defector | -0.30 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Merry, Esquire of Rohan | -0.42 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Jor Kadeen, First Goldwarden | -0.81 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Loran of the Third Path | -1.04 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Danitha, Sword of Hope | -1.04 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Hermit of the Natterknolls // Lone Wolf of the Natterknolls | -1.16 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Sulu, Space Swashbuckler | Wyleth, Soul of Steel | -1.23 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `454` vars (38 ms) · Corpus `10 Mox + 0 Arch (609 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.84 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.7 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 27.21 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
| Forge 360 A/B Comparison | `OK` | 367.29 s | Single-pass 16 g/deck (Pod both, Fisher Exact) |
| Export 3-Layer Deliverables | `OK` | 0.7 s | Markdown + Chat Summary + Role-Paired Diff |
| Render Studio Dashboard | `OK` | 0.83 s | Zero-CDN v9.5.0 HTML |
</details>

### Entregables Generados
- Lista Unlimited con links Scryfall + bloque Moxfield: [decklist_unlimited.md](decklist_unlimited.md)
- Lista Budget con links Scryfall + bloque Moxfield: [decklist_budget500.md](decklist_budget500.md)
- Comparativa exacta Out/In: [diff_comparison.md](diff_comparison.md)
- Resumen compacto para chat: [chat_summary.md](chat_summary.md)
- Moxfield Primer listo para pegar: [primer_moxfield.md](primer_moxfield.md)

## Capa 3 — Anexo Técnico (Colapsable)
<details><summary>Ver métricas técnicas completas (Calibración, Karsten, PPR, Louvain, Ablation, VaR, Auto-Rulings)</summary>

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.46` (`parametric_corr_ewma`) | Forge Cobertura=`360_CR_FULL` Pod=`both (A+B)` CI95=`[14.2, 55.6]`
- **Karsten Delta:** `3.19` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.616`, Louvain Q=`0.1353`, Compression=`0.48`, CES=`0.71`
- **Top MVPs (Ablation):** Tifa, Martial Artist (12.9), Kellan, the Fae-Blooded // Birthright Boon (11.6), Akroma's Will (10.76), Cloud, Midgar Mercenary (10.62), Genji Glove (9.8), Cid, Freeflier Pilot (8.28)
- **Bottom Proactive Watchlist:** Embercleave (-3.64), Hammer of Nazahn (-2.58), Swordsman's Steel (-2.2), Mjölnir, Hammer of Thor (-2.01), Mithril Coat (-1.36), The Reaver Cleaver (-1.23)

</details>