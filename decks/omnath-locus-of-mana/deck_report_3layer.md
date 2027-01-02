# Reporte Ejecutivo 3 Capas — Omnath, Locus of Mana

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$479.10** ahorra **$279.79** frente a Unlimited **$758.89** manteniendo Score **80/100** (Δ -2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **82/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~8 de cada 10 partidas (80.0%)** (con protección en mano: **~6 de cada 10 partidas (58.5%)**; turno letal promedio: **T6.43**).
- **Maná y curva:** jugás en curva en **~10 de cada 10 partidas (95.1%)** (retraso medio **0.06 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (89.5%)** (re-cast comandante **89.9%**, sobrevivís wipes **12%**).
- **Experiencia en mesa física:** Fricción **44.5/100** (DFCs=3, Shuffles=6, Contadores=2) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$30.04**.
- **Track Budget:** **$479.1** | Score **80/100** | Cierre T7 **75.4%** | Resiliencia **88.9%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,380,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **67.26 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.06` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Omnath, Locus of Mana**) protegiendo el primer motor clave (MVPs de mayor impacto: **Return of the Wildspeaker, Finale of Devastation, Tyvar, the Pummeler, Craterhoof Behemoth**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `5` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **33.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**11** permanentes) · dependencia de cementerio (**3.1%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Collective Resistance | +0.22 | Baja / ruido · ⚠️ colisión bucket | 47.8% |
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Origin of Metalbending | +0.22 | Baja / ruido · ⚠️ colisión bucket | 48% |
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Broken Bond | +0.16 | Baja / ruido · ⚠️ colisión bucket | 45.6% |
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Return to Nature | +0.16 | Baja / ruido · ⚠️ colisión bucket | 44.8% |
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Wilt | +0.07 | Baja / ruido · ⚠️ colisión bucket | 41.8% |
| Pendiente | `SIDEGRADE` | Overwhelming Stampede | Heritage Reclamation | +0.07 | Baja / ruido · ⚠️ colisión bucket | 40.4% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Khalni Ambush // Khalni Territory | -0.73 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Kozilek's Command | -3.47 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `590` vars (32.8 ms) · Corpus `10 Mox + 34 Arch (955 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.73 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 7.78 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 0.01 s | 0 confirmed upgrades (deck already local optimum) |
| Final Deep Validation | `OK` | 12.89 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 29.84 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$30.04` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.18` | **U_max:** `2` | **Colorless Headroom:** `1` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.652`, Louvain Q=`0.2088`, Compression=`0.59`, CES=`1.52`
- **Top MVPs (Ablation):** Return of the Wildspeaker (9.68), Finale of Devastation (9.04), Tyvar, the Pummeler (7.92), Craterhoof Behemoth (7.8), Bugenhagen, Wise Elder (7.19), Herd Heirloom (7.05)
- **Bottom Proactive Watchlist:** The Great Henge (-0.94), Bane of Progress (-0.08), Shifting Woodland (0.62), Castle Garenbrig (0.7), Yavimaya, Cradle of Growth (0.8), Tireless Provisioner (0.95)

</details>