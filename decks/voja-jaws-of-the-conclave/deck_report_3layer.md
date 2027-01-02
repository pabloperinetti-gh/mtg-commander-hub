# Reporte Ejecutivo 3 Capas — Voja, Jaws of the Conclave

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$473.94** ahorra **$1769.14** frente a Unlimited **$2243.08** manteniendo Score **76/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **78/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (84.3%)** (con protección en mano: **~7 de cada 10 partidas (73.6%)**; turno letal promedio: **T6.41**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.5%)** (retraso medio **0.16 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (80.5%)** (re-cast comandante **74.3%**, sobrevivís wipes **17.5%**).
- **Experiencia en mesa física:** Fricción **67/100** (DFCs=4, Shuffles=12, Contadores=1) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$30.41**.
- **Track Budget:** **$473.94** | Score **76/100** | Cierre T7 **65.7%** | Resiliencia **78.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **98.02 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Voja, Jaws of the Conclave**) protegiendo el primer motor clave (MVPs de mayor impacto: **Akroma's Will, Finale of Devastation, Torgal, A Fine Hound, Sol Ring**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`15` respuestas de stack / `9` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **34.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**6** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Cleansing Nova | Veil of Summer | +3.93 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Cleansing Nova | Vigorbloom Charm | +2.89 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Llanowar Visionary | -0.61 | Alta (>95%) | 0% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Legolas Greenleaf | -1.15 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Loran of the Third Path | -1.31 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Sunstar Lightsmith | -1.74 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Exemplar of Light | -2.16 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Avacyn's Pilgrim | Werefox Bodyguard | -3.22 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `649` vars (65.9 ms) · Corpus `10 Mox + 33 Arch (1027 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 21.5 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.07 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.02 s | Upgrades applied -> auto_20270102_023447.txt |
| Final Deep Validation | `OK` | 22.43 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 34.84 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$30.41` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.81` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.543`, Louvain Q=`0.2775`, Compression=`0.61`, CES=`0.71`
- **Top MVPs (Ablation):** Akroma's Will (8.31), Finale of Devastation (7.81), Torgal, A Fine Hound (7.7), Sol Ring (7.43), Elvish Archdruid (6.15), Selvala, Explorer Returned (6.12)
- **Bottom Proactive Watchlist:** Rhythm of the Wild (-0.41), Annie Joins Up (-0.35), Deflecting Swat (-0.28), Sacred Foundry (-0.18), Plateau (-0.16), Mirror Entity (0.32)

</details>