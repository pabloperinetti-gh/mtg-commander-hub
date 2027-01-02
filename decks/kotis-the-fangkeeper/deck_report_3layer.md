# Reporte Ejecutivo 3 Capas — Kotis, the Fangkeeper

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$457.95** ahorra **$2641.03** frente a Unlimited **$3098.98** manteniendo Score **79/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (36.1%)** (con protección en mano: **~3 de cada 10 partidas (32.0%)**; turno letal promedio: **T7.84**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (87.5%)** (retraso medio **0.19 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (77.6%)** (re-cast comandante **92.5%**, sobrevivís wipes **26.8%**).
- **Experiencia en mesa física:** Fricción **58/100** (DFCs=2, Shuffles=7, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$49.98**.
- **Track Budget:** **$457.95** | Score **79/100** | Cierre T7 **21.8%** | Resiliencia **66.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **151.97 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.19` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Kotis, the Fangkeeper**) protegiendo el primer motor clave (MVPs de mayor impacto: **Guardian Augmenter, Deathrite Shaman, Legolas's Quick Reflexes, Genji Glove**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`19` respuestas de stack / `6` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **48.6%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**28** permanentes) · dependencia de cementerio (**1.6%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Invigorate | Simic Charm | +0.65 | Muy alta (>99%) | 96% |
| Pendiente | `CONFIRMED_UPGRADE` | Invigorate | Origin of Metalbending | +0.56 | Muy alta (>99%) · ⚠️ colisión bucket | 92.2% |
| Pendiente | `CONFIRMED_UPGRADE` | Invigorate | Collective Resistance | +0.56 | Muy alta (>99%) · ⚠️ colisión bucket | 91.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Invigorate | Heritage Reclamation | +0.51 | Muy alta (>99%) | 89.8% |
| Pendiente | `SIDEGRADE` | Elvish Mystic | Toski, Bearer of Secrets | +0.32 | Baja / ruido | 70.4% |
| Pendiente | `SIDEGRADE` | Invigorate | Golgari Charm | -0.13 | Baja / ruido | 0% |
| Pendiente | `SIDEGRADE` | Elvish Mystic | Hydroelectric Specimen // Hydroelectric Laboratory | -0.41 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Invigorate | Hela's Arcanum | -0.51 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `783` vars (1797.2 ms) · Corpus `10 Mox + 31 Arch (1208 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 21.68 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 14.06 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.49 s | Upgrades applied -> auto_20270101_212239.txt |
| Final Deep Validation | `OK` | 34 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 78.43 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$49.98` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `3.85` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0.04%`
- **Grafo de Sinergia:** PPR connected=`0.486`, Louvain Q=`0.2462`, Compression=`0.57`, CES=`0.71`
- **Top MVPs (Ablation):** Guardian Augmenter (25.45), Deathrite Shaman (24.05), Legolas's Quick Reflexes (21.08), Genji Glove (19.04), Tainted Strike (18.78), Triumph of the Hordes (18.72)
- **Bottom Proactive Watchlist:** Sword of Feast and Famine (-0.62), Damnation (-0.34), Sunken Hollow (-0.34), Leyline Axe (-0.26), Winged Boots (-0.05), Rogue's Passage (-0.01)

</details>