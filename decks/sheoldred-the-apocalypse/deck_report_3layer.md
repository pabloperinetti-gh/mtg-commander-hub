# Reporte Ejecutivo 3 Capas — Sheoldred, the Apocalypse

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$463.48** ahorra **$491.93** frente a Unlimited **$955.41** manteniendo Score **77/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **79/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (58.4%)** (con protección en mano: **~5 de cada 10 partidas (47.8%)**; turno letal promedio: **T7.31**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (90.6%)** (retraso medio **0.15 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.1%)** (re-cast comandante **90.3%**, sobrevivís wipes **0%**).
- **Experiencia en mesa física:** Fricción **36.5/100** (DFCs=3, Shuffles=2, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$90.08**.
- **Track Budget:** **$463.48** | Score **77/100** | Cierre T7 **48.8%** | Resiliencia **86%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,440,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **107.35 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.15` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Sheoldred, the Apocalypse**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Cabal Ritual, Gixian Puppeteer, Doctor Doom, Unrivaled**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **45.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**17** permanentes) · dependencia de cementerio (**7.7%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Edict | Season of Loss | +6.59 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Edict | You Are Already Dead | +3.19 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Edict | Fake Your Own Death | +1.86 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Fate Unraveler | Vilis, Broker of Blood | +1.63 | Muy alta (>99%) | 98% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Edict | Slice from the Shadows | +1.41 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Blasphemous Edict | Kozilek's Command | +0.28 | Baja / ruido | 53.6% |
| Pendiente | `SIDEGRADE` | Blasphemous Edict | Hela's Arcanum | +0.00 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Fate Unraveler | Archon of Cruelty | -1.54 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `515` vars (37.9 ms) · Corpus `10 Mox + 41 Arch (921 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.76 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.16 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.89 s | Upgrades applied -> auto_20270101_003508.txt |
| Final Deep Validation | `OK` | 21.65 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 55.62 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$90.08` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-0.98` | **U_max:** `2` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.515`, Louvain Q=`0.2493`, Compression=`0.57`, CES=`3.39`
- **Top MVPs (Ablation):** Sol Ring (21.8), Cabal Ritual (13.99), Gixian Puppeteer (11.75), Doctor Doom, Unrivaled (10.85), Sensei's Divining Top (10.32), Enduring Tenacity (9.86)
- **Bottom Proactive Watchlist:** Alhammarret's Archive (-0.83), Damnation (-0.6), Dark Deal (-0.52), Toxic Deluge (-0.34), Underworld Dreams (-0.33), Mithril Coat (-0.22)

</details>