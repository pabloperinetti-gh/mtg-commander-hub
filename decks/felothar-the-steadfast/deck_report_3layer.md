# Reporte Ejecutivo 3 Capas — Felothar the Steadfast

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$434.02** ahorra **$1385.09** frente a Unlimited **$1819.11** manteniendo Score **82/100** (Δ -1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (53.5%)** (con protección en mano: **~4 de cada 10 partidas (41.2%)**; turno letal promedio: **T7.41**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.8%)** (retraso medio **0.2 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (85.5%)** (re-cast comandante **86.5%**, sobrevivís wipes **14%**).
- **Experiencia en mesa física:** Fricción **66.5/100** (DFCs=5, Shuffles=7, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$23.53**.
- **Track Budget:** **$434.02** | Score **82/100** | Cierre T7 **49.7%** | Resiliencia **85.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,860,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **60.82 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.2` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Felothar the Steadfast**) protegiendo el primer motor clave (MVPs de mayor impacto: **Fecund Greenshell, Betor, Kin to All, Akroma's Will, Blight Pile**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **60.8%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**5**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Jaws of Defeat | Arguel's Blood Fast // Temple of Aclazotz | +8.84 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Abzan Charm | -4.66 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Vigorbloom Charm | -5.26 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Veil of Summer | -5.80 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Inspiring Call | -6.19 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Collective Resistance | -6.20 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Heritage Reclamation | -6.25 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Triumph of the Hordes | Kozilek's Command | -8.73 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `606` vars (29.6 ms) · Corpus `10 Mox + 60 Arch (1007 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 11.98 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 5.97 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.85 s | Upgrades applied -> auto_20270102_032258.txt |
| Final Deep Validation | `OK` | 13.43 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.79 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$23.53` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.64` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.514`, Louvain Q=`0.2164`, Compression=`0.57`, CES=`0.71`
- **Top MVPs (Ablation):** Fecund Greenshell (14.25), Betor, Kin to All (13.32), Akroma's Will (10.86), Blight Pile (10.63), Arguel's Blood Fast // Temple of Aclazotz (10.29), Walking Bulwark (9.85)
- **Bottom Proactive Watchlist:** Ikra Shidiqi, the Usurper (-0.44), Isolated Chapel (0.26), Slaughter the Strong (0.51), The Battle of Bywater (0.51), Sidar Kondo of Jamuraa (0.52), Golgari Charm (0.62)

</details>