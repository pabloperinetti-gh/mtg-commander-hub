# Reporte Ejecutivo 3 Capas — Doran, Besieged by Time

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$421.51** ahorra **$1398.44** frente a Unlimited **$1819.95** manteniendo Score **78/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (45.8%)** (con protección en mano: **~3 de cada 10 partidas (31.1%)**; turno letal promedio: **T7.64**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.8%)** (retraso medio **0.26 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.6%)** (re-cast comandante **82.7%**, sobrevivís wipes **10.4%**).
- **Experiencia en mesa física:** Fricción **57/100** (DFCs=4, Shuffles=7, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$22.09**.
- **Track Budget:** **$421.51** | Score **78/100** | Cierre T7 **42.3%** | Resiliencia **81.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **53.62 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.26` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Doran, Besieged by Time**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Fecund Greenshell, Rasaad yn Bashir, Walking Bulwark**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`12` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **56.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**4.5%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Slaughter the Strong | Gideon's Triumph | +1.03 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Fell the Mighty | Retaliate | +0.80 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Malakir Rebirth // Malakir Mire | -2.81 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Vigorbloom Charm | -2.96 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Collective Resistance | -3.80 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Return to Nature | -3.81 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Heritage Reclamation | -3.90 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Kozilek's Command | -6.35 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `600` vars (30.5 ms) · Corpus `10 Mox + 19 Arch (971 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 15.27 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.14 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 30.26 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$22.09` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `-1.42` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.568`, Louvain Q=`0.1764`, Compression=`0.58`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (14.93), Fecund Greenshell (10.76), Rasaad yn Bashir (10.52), Walking Bulwark (9.6), Betor, Kin to All (9.56), Birds of Paradise (9.08)
- **Bottom Proactive Watchlist:** Fangorn, Tree Shepherd (-1.13), Fell the Mighty (-0.96), Expel the Interlopers (-0.71), Dusk // Dawn (0), Treebeard, Gracious Host (0.25), Colfenor, the Last Yew (0.48)

</details>