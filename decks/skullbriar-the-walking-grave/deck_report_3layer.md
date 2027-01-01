# Reporte Ejecutivo 3 Capas — Skullbriar, the Walking Grave

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$463.74** ahorra **$947.45** frente a Unlimited **$1411.19** manteniendo Score **72/100** (Δ -6.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (45.1%)** (con protección en mano: **~3 de cada 10 partidas (33.8%)**; turno letal promedio: **T7.56**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.9%)** (retraso medio **0.19 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (79.4%)** (re-cast comandante **94.6%**, sobrevivís wipes **8.1%**).
- **Experiencia en mesa física:** Fricción **81.5/100** (DFCs=7, Shuffles=12, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$57.88**.
- **Track Budget:** **$463.74** | Score **72/100** | Cierre T7 **27.3%** | Resiliencia **65.8%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **87.04 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Skullbriar, the Walking Grave**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Return of the Wildspeaker, Finale of Devastation, Legolas's Quick Reflexes**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`13` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **55.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**18** permanentes) · dependencia de cementerio (**4.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `BRITTLE_SIDEGRADE` | Overwhelming Stampede | Archdruid's Charm | +0.64 | Muy alta (>99%) | 75.2% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Oblivion's Hunger | -3.72 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Inspiring Call | -4.12 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Abrupt Decay | -4.37 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Return to Nature | -4.37 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Wilt | -4.40 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Snakeskin Veil | -5.22 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Kozilek's Command | -6.99 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `785` vars (55.5 ms) · Corpus `10 Mox + 78 Arch (1338 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 18.1 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 15.32 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.02 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 19.88 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 31.73 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$57.88` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.12` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.526`, Louvain Q=`0.2325`, Compression=`0.63`, CES=`2.74`
- **Top MVPs (Ablation):** Deathrite Shaman (22.34), Return of the Wildspeaker (16.46), Finale of Devastation (14.32), Legolas's Quick Reflexes (11.11), Diabolic Intent (10.56), Hornbash Mentor (10.56)
- **Bottom Proactive Watchlist:** Damnation (-1.22), Tyvar's Stand (-1.06), Branching Evolution (-0.46), Toxic Deluge (-0.26), Unexpected Fangs (0), Tamiyo's Safekeeping (0.19)

</details>