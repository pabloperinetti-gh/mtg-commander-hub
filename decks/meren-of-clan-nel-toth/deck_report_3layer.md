# Reporte Ejecutivo 3 Capas — Meren of Clan Nel Toth

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$468.41** ahorra **$786.80** frente a Unlimited **$1255.21** manteniendo Score **80/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **82/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (63.6%)** (con protección en mano: **~4 de cada 10 partidas (39.5%)**; turno letal promedio: **T7.05**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (82.1%)** (retraso medio **0.26 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.5%)** (re-cast comandante **83.5%**, sobrevivís wipes **4.8%**).
- **Experiencia en mesa física:** Fricción **100/100** (DFCs=9, Shuffles=15, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$51.06**.
- **Track Budget:** **$468.41** | Score **80/100** | Cierre T7 **58.4%** | Resiliencia **82.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **115.16 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.26` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Meren of Clan Nel Toth**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Finale of Devastation, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Priest of Forgotten Gods**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`5` respuestas de stack / `13` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **75%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**11.6%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Morbid Opportunist | Priest of Forgotten Gods | +6.51 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Living Death | Witherbloom Charm | +4.68 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Heritage Reclamation | +4.27 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Morbid Opportunist | Insidious Fungus | +1.72 | Muy alta (>99%) | 99% |
| Pendiente | `BRITTLE_SIDEGRADE` | Morbid Opportunist | Erebos, Bleak-Hearted | +0.51 | Alta (>95%) | 81.2% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Liliana, Heretical Healer // Liliana, Defiant Necromancer | -1.15 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Species Specialist | -1.31 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Morbid Opportunist | Mikaeus, the Unhallowed | -12.09 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `698` vars (292.8 ms) · Corpus `10 Mox + 59 Arch (1186 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 26.13 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 13.47 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.99 s | Upgrades applied -> auto_20270101_004608.txt |
| Final Deep Validation | `OK` | 28.88 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 42.51 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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
- **Karsten Delta:** `1.23` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.75`, Louvain Q=`0.1532`, Compression=`0.58`, CES=`0.71`
- **Top MVPs (Ablation):** Deathrite Shaman (19.29), Finale of Devastation (14.01), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (12.27), Priest of Forgotten Gods (11.01), Sol Ring (9.04), Skullclamp (7.93)
- **Bottom Proactive Watchlist:** The Meathook Massacre (-4.12), Underground Mortuary (-1.45), Cauldron of Essence (-0.96), Toxic Deluge (-0.78), Victimize (-0.7), Golgari Charm (-0.54)

</details>