# Reporte Ejecutivo 3 Capas — Anti-Venom, Horrifying Healer

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$462.33** ahorra **$281.17** frente a Unlimited **$743.50** manteniendo Score **78/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **77/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~6 de cada 10 partidas (59.1%)** (con protección en mano: **~4 de cada 10 partidas (44.7%)**; turno letal promedio: **T7.2**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.5%)** (retraso medio **0.14 turnos**, **39 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (83.1%)** (re-cast comandante **85.2%**, sobrevivís wipes **20.4%**).
- **Experiencia en mesa física:** Fricción **57.5/100** (DFCs=3, Shuffles=10, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$51.43**.
- **Track Budget:** **$462.33** | Score **78/100** | Cierre T7 **60.7%** | Resiliencia **83.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,400,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **103.12 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.14` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Anti-Venom, Horrifying Healer**) protegiendo el primer motor clave (MVPs de mayor impacto: **Bastion Protector, Esper Sentinel, Cloud, Midgar Mercenary, Akroma's Will**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`17` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **48.5%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**23** permanentes) · dependencia de cementerio (**1.6%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Single Combat | Dawn's Truce | +2.91 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Single Combat | Erode | +2.78 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Single Combat | Winds of Abandon | +1.51 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Emeria, the Sky Ruin | Nykthos, Shrine to Nyx | +1.36 | Muy alta (>99%) | 99% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Single Combat | Final Showdown | +0.62 | Muy alta (>99%) | 99.8% |
| Pendiente | `CONFIRMED_UPGRADE` | Single Combat | Entrapment Maneuver | +0.55 | Muy alta (>99%) | 98.6% |
| ✓ Aplicado | `SIDEGRADE` | Spider-Bot | Hopeful Initiate | -0.14 | Baja / ruido | 0% |
| ✓ Aplicado | `SIDEGRADE` | Single Combat | Kozilek's Command | -0.16 | Baja / ruido | 28.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `553` vars (46.8 ms) · Corpus `10 Mox + 37 Arch (919 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 16.24 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.75 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.88 s | Upgrades applied -> auto_20270101_003512.txt |
| Final Deep Validation | `OK` | 20.05 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 52.17 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.43` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `3.73` | **U_max:** `0` | **Colorless Headroom:** `-1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.676`, Louvain Q=`0.1975`, Compression=`0.59`, CES=`2.63`
- **Top MVPs (Ablation):** Bastion Protector (17.12), Esper Sentinel (10.98), Cloud, Midgar Mercenary (10.05), Akroma's Will (9.53), Archaeomancer's Map (9.49), Puresteel Paladin (9.36)
- **Bottom Proactive Watchlist:** Kozilek's Command (-2.03), Final Showdown (-1.05), Hammer of Nazahn (-0.98), Celestial Armor (-0.75), Nemesis Mask (-0.72), Champion's Helm (-0.44)

</details>