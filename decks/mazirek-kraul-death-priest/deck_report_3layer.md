# Reporte Ejecutivo 3 Capas — Mazirek, Kraul Death Priest

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$467.83** ahorra **$804.64** frente a Unlimited **$1272.47** manteniendo Score **82/100** (Δ +2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~9 de cada 10 partidas (85.2%)** (con protección en mano: **~6 de cada 10 partidas (63.8%)**; turno letal promedio: **T6.34**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.4%)** (retraso medio **0.2 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.2%)** (re-cast comandante **80%**, sobrevivís wipes **7.7%**).
- **Experiencia en mesa física:** Fricción **100/100** (DFCs=7, Shuffles=16, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$51.06**.
- **Track Budget:** **$467.83** | Score **82/100** | Cierre T7 **78.2%** | Resiliencia **83.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,820,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **67.48 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.2` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Mazirek, Kraul Death Priest**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Priest of Forgotten Gods, Sol Ring, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `12` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **46.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**7** permanentes) · dependencia de cementerio (**7.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Morbid Opportunist | Insidious Fungus | +1.82 | Muy alta (>99%) | 99.8% |
| Pendiente | `SIDEGRADE` | Morbid Opportunist | Rankle, Master of Pranks | +0.06 | Baja / ruido | 17.2% |
| Pendiente | `REGRESSION` | Toxic Deluge | Kozilek's Command | -1.04 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Archfiend of Ifnir | -1.25 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Archfiend of Depravity | -2.10 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Summon: Bahamut | -2.20 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Steel Hellkite | -2.40 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Archon of Cruelty | -2.57 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `471` vars (51.3 ms) · Corpus `10 Mox + 0 Arch (678 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.12 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 8.23 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.8 s | Upgrades applied -> auto_20270101_005401.txt |
| Final Deep Validation | `OK` | 16.07 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 26.55 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.06` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `3.1` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.65`, Louvain Q=`0.171`, Compression=`0.66`, CES=`4.16`
- **Top MVPs (Ablation):** Deathrite Shaman (9.77), Priest of Forgotten Gods (8.46), Sol Ring (7.3), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (6.94), Skullclamp (6.11), Insidious Fungus (5.53)
- **Bottom Proactive Watchlist:** Culling Ritual (-0.36), Toxic Deluge (-0.36), Deadly Brew (0), Golgari Charm (0.19), Greater Good (0.66), Duskshell Crawler (0.94)

</details>