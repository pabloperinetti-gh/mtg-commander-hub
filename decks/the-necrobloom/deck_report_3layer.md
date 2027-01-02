# Reporte Ejecutivo 3 Capas — The Necrobloom

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$462.60** ahorra **$1925.27** frente a Unlimited **$2387.87** manteniendo Score **85/100** (Δ +2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (60.3%)** (con protección en mano: **~5 de cada 10 partidas (47.8%)**; turno letal promedio: **T7.16**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (86.3%)** (retraso medio **0.21 turnos**, **42 tierras efectivas**, **3 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.0%)** (re-cast comandante **93.4%**, sobrevivís wipes **12.3%**).
- **Experiencia en mesa física:** Fricción **98.5/100** (DFCs=5, Shuffles=17, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$46.72**.
- **Track Budget:** **$462.6** | Score **85/100** | Cierre T7 **49.2%** | Resiliencia **85%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,860,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **197.69 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.21` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**The Necrobloom**) protegiendo el primer motor clave (MVPs de mayor impacto: **Akroma's Will, Craterhoof Behemoth, Finale of Devastation, Skullclamp**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`5` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **82.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**24.2%**) · respuestas a tierras molestas (**4**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Archdruid's Charm | +3.05 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Yavimaya, Cradle of Growth | +2.88 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Bojuka Bog | Argoth, Sanctum of Nature | +2.88 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Veil of Summer | +1.52 | Muy alta (>99%) | 99.8% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Phyrexian Tower | +0.06 | Baja / ruido | 11.4% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Urza's Cave | -0.31 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Strip Mine | -0.31 | Baja / ruido · ⚠️ colisión bucket | 0% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Fountainport | -0.31 | Baja / ruido · ⚠️ colisión bucket | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `701` vars (87 ms) · Corpus `10 Mox + 37 Arch (1094 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 38.77 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 18.78 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.66 s | Upgrades applied -> auto_20270101_213603.txt |
| Final Deep Validation | `OK` | 49.46 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 83.1 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$46.72` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `4.01` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.795`, Louvain Q=`0.1471`, Compression=`0.43`, CES=`4`
- **Top MVPs (Ablation):** Akroma's Will (13), Craterhoof Behemoth (12), Finale of Devastation (11.13), Skullclamp (9.99), Sol Ring (9.73), Nissa, Resurgent Animist (9.7)
- **Bottom Proactive Watchlist:** Lumra, Bellow of the Woods (-4.7), The Meathook Massacre (-3.48), Splendid Reclamation (-2.19), Scapeshift (-2.18), Indatha Triome (-1.75), Hedge Shredder (-0.49)

</details>