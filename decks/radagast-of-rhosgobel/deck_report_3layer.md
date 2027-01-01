# Reporte Ejecutivo 3 Capas — Radagast of Rhosgobel

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$470.90** ahorra **$163.98** frente a Unlimited **$634.88** manteniendo Score **79/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (59.4%)** (con protección en mano: **~4 de cada 10 partidas (40.1%)**; turno letal promedio: **T7.14**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (90.8%)** (retraso medio **0.11 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (77.4%)** (re-cast comandante **85.6%**, sobrevivís wipes **7.2%**).
- **Experiencia en mesa física:** Fricción **54.5/100** (DFCs=5, Shuffles=8, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$41.3**.
- **Track Budget:** **$470.9** | Score **79/100** | Cierre T7 **54.5%** | Resiliencia **74.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,420,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **139.41 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.11` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Radagast of Rhosgobel**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Selvala, Heart of the Wilds, Sol Ring, Outcaster Trailblazer**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **39.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**6.1%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Collective Resistance | +7.35 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Warg Tactics | +7.35 | Muy alta (>99%) · ⚠️ colisión bucket | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Origin of Metalbending | +7.35 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Glorious Decay | +7.21 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Heritage Reclamation | +7.21 | Muy alta (>99%) · ⚠️ colisión bucket | 99.6% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Legolas's Quick Reflexes | +7.15 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Archdruid's Charm | +3.53 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Kozilek's Command | +3.40 | Muy alta (>99%) | 91.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `533` vars (104.7 ms) · Corpus `10 Mox + 31 Arch (886 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.14 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.72 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.29 s | Upgrades applied -> auto_20270101_002940.txt |
| Final Deep Validation | `OK` | 16.66 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 90.48 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$41.3` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.22` | **U_max:** `1` | **Colorless Headroom:** `-1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.603`, Louvain Q=`0.2405`, Compression=`0.6`, CES=`2.72`
- **Top MVPs (Ablation):** Return of the Wildspeaker (15.45), Selvala, Heart of the Wilds (13.78), Sol Ring (12.24), Outcaster Trailblazer (12.15), Craterhoof Behemoth (10.66), Finale of Devastation (9.72)
- **Bottom Proactive Watchlist:** Eye of Ugin (-3.01), The Great Henge (-2.48), Bane of Progress (-2.01), Wilderness Reclamation (-1.58), Karametra's Acolyte (-0.23), Green Sun's Zenith (0)

</details>