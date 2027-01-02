# Reporte Ejecutivo 3 Capas — Yuma, Proud Protector

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$452.48** ahorra **$1624.32** frente a Unlimited **$2076.80** manteniendo Score **84/100** (Δ +4.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **80/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (39.2%)** (con protección en mano: **~3 de cada 10 partidas (34.0%)**; turno letal promedio: **T7.73**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (83.0%)** (retraso medio **0.29 turnos**, **40 tierras efectivas**, **4 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~6 de cada 10 partidas (63.3%)** (re-cast comandante **70.1%**, sobrevivís wipes **14.4%**).
- **Experiencia en mesa física:** Fricción **78.5/100** (DFCs=3, Shuffles=13, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$51.22**.
- **Track Budget:** **$452.48** | Score **84/100** | Cierre T7 **45.5%** | Resiliencia **67.1%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **100.17 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.29` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Yuma, Proud Protector**) protegiendo el primer motor clave (MVPs de mayor impacto: **Exploration Broodship, Sol Ring, Purphoros, God of the Forge, Exploration**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **73.1%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**9** permanentes) · dependencia de cementerio (**28.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Archdruid's Charm | +5.93 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Vigorbloom Charm | +4.51 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Veil of Summer | +4.20 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Valorous Stance | +3.92 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Emergency Eject | +3.91 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Path to Exile | +3.91 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Blasphemous Act | Heritage Reclamation | +3.72 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Blasphemous Act | Kozilek's Command | +1.55 | Muy alta (>99%) | 98.4% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `640` vars (55.5 ms) · Corpus `10 Mox + 61 Arch (1008 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 22.28 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 15.35 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 2.49 s | Upgrades applied -> auto_20270102_024659.txt |
| Final Deep Validation | `OK` | 24.57 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 30.58 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$51.22` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.68` | **U_max:** `0` | **Colorless Headroom:** `-2` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.679`, Louvain Q=`0.1666`, Compression=`0.47`, CES=`4`
- **Top MVPs (Ablation):** Exploration Broodship (20.99), Sol Ring (18.46), Purphoros, God of the Forge (17.03), Exploration (11.39), Sand Scout (8.86), Akroma's Will (8.4)
- **Bottom Proactive Watchlist:** Lumra, Bellow of the Woods (-2.75), Vanquish the Horde (-2.42), Splendid Reclamation (-1.58), Scapeshift (-1.41), Jetmir's Garden (-1.11), Deflecting Swat (-0.6)

</details>