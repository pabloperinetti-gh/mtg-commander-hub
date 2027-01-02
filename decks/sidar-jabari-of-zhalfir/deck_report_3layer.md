# Reporte Ejecutivo 3 Capas — Sidar Jabari of Zhalfir

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$459.19** ahorra **$2750.32** frente a Unlimited **$3209.51** manteniendo Score **80/100** (Δ -6.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **86/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (67.3%)** (con protección en mano: **~6 de cada 10 partidas (62.4%)**; turno letal promedio: **T7.06**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (88.5%)** (retraso medio **0.18 turnos**, **40 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.3%)** (re-cast comandante **92.4%**, sobrevivís wipes **17.1%**).
- **Experiencia en mesa física:** Fricción **63/100** (DFCs=6, Shuffles=7, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$75.48**.
- **Track Budget:** **$459.19** | Score **80/100** | Cierre T7 **64.2%** | Resiliencia **87.2%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,900,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **100.85 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Sidar Jabari of Zhalfir**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Akroma's Will, Kinsbaile Cavalier, Monument to Endurance**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `16` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **66.7%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**14** permanentes) · dependencia de cementerio (**7.8%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Emergency Eject | +3.63 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Living Death | Path to Exile | +3.63 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Arcane Denial | +3.60 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Hindering Light | +3.58 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Living Death | Test of Priorities | +3.54 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Dismantling Wave | +2.75 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Final Showdown | +1.92 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Living Death | Kozilek's Command | +0.90 | Muy alta (>99%) | 85.2% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `681` vars (84.8 ms) · Corpus `10 Mox + 72 Arch (1138 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 25.93 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 10.24 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.01 s | Upgrades applied -> auto_20270102_023041.txt |
| Final Deep Validation | `OK` | 23.82 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 37.69 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$75.48` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.85` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.692`, Louvain Q=`0.1703`, Compression=`0.61`, CES=`0.7`
- **Top MVPs (Ablation):** Sol Ring (17.43), Akroma's Will (13.62), Kinsbaile Cavalier (11.83), Monument to Endurance (11.3), Arcane Signet (8.8), Fellwar Stone (8.78)
- **Bottom Proactive Watchlist:** Raise the Palisade (-4.16), Kindred Discovery (-2.71), Teferi's Ageless Insight (-0.28), Cavalier of Night (-0.09), Cavalier of Dawn (-0.08), Herald of Hoofbeats (0.44)

</details>