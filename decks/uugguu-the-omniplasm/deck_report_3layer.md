# Reporte Ejecutivo 3 Capas — Uugguu, the Omniplasm

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$471.80** ahorra **$2772.70** frente a Unlimited **$3244.50** manteniendo Score **68/100** (Δ -10.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (66.4%)** (con protección en mano: **~5 de cada 10 partidas (50.7%)**; turno letal promedio: **T6.92**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (83.0%)** (retraso medio **0.26 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.4%)** (re-cast comandante **89.5%**, sobrevivís wipes **10.1%**).
- **Experiencia en mesa física:** Fricción **91/100** (DFCs=6, Shuffles=11, Contadores=4) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$45.71**.
- **Track Budget:** **$471.8** | Score **68/100** | Cierre T7 **42.8%** | Resiliencia **82.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **157.2 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.26` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Uugguu, the Omniplasm**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Return of the Wildspeaker, Skullclamp**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`8` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **61.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**7.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `REGRESSION` | Overwhelming Stampede | Origin of Metalbending | -0.66 | Alta (>95%) | 11.8% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Undying Evil | -1.79 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Supernatural Stamina | -1.79 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Feign Death | -1.79 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Undying Malice | -1.79 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Not Dead After All | -1.79 | Muy alta (>99%) · ⚠️ colisión bucket | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Fake Your Own Death | -2.23 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Hela's Arcanum | -3.31 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `700` vars (179 ms) · Corpus `10 Mox + 36 Arch (1085 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 35.67 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 15.35 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.11 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 49.83 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 53.19 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$45.71` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.62` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.704`, Louvain Q=`0.2375`, Compression=`0.54`, CES=`0.7`
- **Top MVPs (Ablation):** Deathrite Shaman (15.29), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (12.11), Return of the Wildspeaker (11.17), Skullclamp (10.12), Finale of Devastation (9.73), Mystic Remora (8.19)
- **Bottom Proactive Watchlist:** Toxic Deluge (-0.28), Naga Fleshcrafter (-0.27), Cauldron of Essence (-0.27), Cavern of Souls (-0.22), Biowaste Blob (-0.19), Phyrexian Metamorph (-0.1)

</details>