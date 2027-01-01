# Reporte Ejecutivo 3 Capas — Kona, Rescue Beastie

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$471.11** ahorra **$675.00** frente a Unlimited **$1146.11** manteniendo Score **81/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **81/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (63.2%)** (con protección en mano: **~4 de cada 10 partidas (42.4%)**; turno letal promedio: **T6.94**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (93.3%)** (retraso medio **0.07 turnos**, **39 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (76.6%)** (re-cast comandante **85.2%**, sobrevivís wipes **8.4%**).
- **Experiencia en mesa física:** Fricción **45/100** (DFCs=4, Shuffles=4, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$52.19**.
- **Track Budget:** **$471.11** | Score **81/100** | Cierre T7 **55.9%** | Resiliencia **71.7%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,480,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **129.79 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.07` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Kona, Rescue Beastie**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Finale of Devastation, Exploration Broodship, Craterhoof Behemoth**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **38.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**16** permanentes) · dependencia de cementerio (**7.7%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Eladamri, Korvecdal | Bugenhagen, Wise Elder | +5.74 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Eladamri, Korvecdal | Citanul Stalwart | +2.57 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Eladamri, Korvecdal | Arbor Elf | +2.54 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Nature's Lore | Archdruid's Charm | +1.19 | Muy alta (>99%) | 87.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Eladamri, Korvecdal | Armored Scrapgorger | +0.79 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Nature's Lore | Khalni Ambush // Khalni Territory | -1.29 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Earthcraft | Welcome to . . . // Jurassic Park | -1.70 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Nature's Lore | Kozilek's Command | -4.58 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `512` vars (54.9 ms) · Corpus `10 Mox + 34 Arch (803 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 17.54 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.07 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.03 s | Upgrades applied -> auto_20270101_002440.txt |
| Final Deep Validation | `OK` | 19.81 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 82.24 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$52.19` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.42` | **U_max:** `3` | **Colorless Headroom:** `1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.588`, Louvain Q=`0.168`, Compression=`0.63`, CES=`1.51`
- **Top MVPs (Ablation):** Return of the Wildspeaker (15.12), Finale of Devastation (13.48), Exploration Broodship (13.22), Craterhoof Behemoth (12.25), Tyvar, the Pummeler (10.49), Bugenhagen, Wise Elder (10.24)
- **Bottom Proactive Watchlist:** Extinguisher Battleship (-1.4), Portal to Phyrexia (-1.21), Rishkar's Expertise (-1.18), The Ten Rings (-0.9), Season of Gathering (-0.62), The Great Henge (-0.36)

</details>