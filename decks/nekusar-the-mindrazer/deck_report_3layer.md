# Reporte Ejecutivo 3 Capas — Nekusar, the Mindrazer

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$465.46** ahorra **$3586.76** frente a Unlimited **$4052.22** manteniendo Score **74/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **74/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~2 de cada 10 partidas (18.8%)** (con protección en mano: **~2 de cada 10 partidas (16.9%)**; turno letal promedio: **T8.39**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (85.5%)** (retraso medio **0.24 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~7 de cada 10 partidas (72.6%)** (re-cast comandante **93.3%**, sobrevivís wipes **20.1%**).
- **Experiencia en mesa física:** Fricción **57/100** (DFCs=6, Shuffles=3, Contadores=2) | Cartas de alto Salt: **3** | Volatilidad de precio 7d: **±$56.8**.
- **Track Budget:** **$465.46** | Score **74/100** | Cierre T7 **13.4%** | Resiliencia **66.4%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,880,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **120.1 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Nekusar, the Mindrazer**) protegiendo el primer motor clave (MVPs de mayor impacto: **Warlock Class, Wheel of Misfortune, Aetherflux Reservoir, Torment of Hailfire**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`9` respuestas de stack / `8` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **18.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**23** permanentes) · dependencia de cementerio (**3%**) · respuestas a tierras molestas (**0**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Krang, the All-Powerful | Valgavoth, Harrower of Souls | +2.25 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Krang, the All-Powerful | Nin, the Pain Artist | +1.91 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Krang, the All-Powerful | Rankle, Master of Pranks | +1.83 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Krang, the All-Powerful | Magus of the Wheel | +0.67 | Muy alta (>99%) | 93.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Krang, the All-Powerful | Kefka, Court Mage // Kefka, Ruler of Ruin | +0.58 | Muy alta (>99%) | 98.2% |
| ✓ Aplicado | `SIDEGRADE` | Krang, the All-Powerful | Niv-Mizzet, the Firemind | -0.10 | Baja / ruido | 3.2% |
| Pendiente | `SIDEGRADE` | Krang, the All-Powerful | Dragon Mage | -0.17 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Krang, the All-Powerful | Niv-Mizzet, Parun | -0.48 | Alta (>95%) | 0.2% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `763` vars (247.5 ms) · Corpus `10 Mox + 76 Arch (1266 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 38.57 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 11.11 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.66 s | Upgrades applied -> auto_20270101_212411.txt |
| Final Deep Validation | `OK` | 27.67 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 37.86 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$56.8` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.72` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.653`, Louvain Q=`0.127`, Compression=`0.62`, CES=`2.81`
- **Top MVPs (Ablation):** Warlock Class (15.21), Wheel of Misfortune (14.16), Aetherflux Reservoir (13.08), Torment of Hailfire (12.33), Exsanguinate (11.73), Sol Ring (8.02)
- **Bottom Proactive Watchlist:** Kozilek's Command (-1.54), Spiteful Visions (-0.55), Shark Typhoon (-0.49), Toxic Deluge (-0.04), Fiery Inscription (-0.02), Molten Psyche (-0.02)

</details>