# Reporte Ejecutivo 3 Capas — Tadeas, Juniper Ascendant

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$472.55** ahorra **$570.36** frente a Unlimited **$1042.91** manteniendo Score **83/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **82/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (74.7%)** (con protección en mano: **~7 de cada 10 partidas (68.9%)**; turno letal promedio: **T6.82**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.2%)** (retraso medio **0.16 turnos**, **37 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~9 de cada 10 partidas (87.8%)** (re-cast comandante **84.6%**, sobrevivís wipes **15%**).
- **Experiencia en mesa física:** Fricción **54.5/100** (DFCs=3, Shuffles=8, Contadores=2) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$24.77**.
- **Track Budget:** **$472.55** | Score **83/100** | Cierre T7 **69.2%** | Resiliencia **88.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,760,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **71.92 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.16` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Tadeas, Juniper Ascendant**) protegiendo el primer motor clave (MVPs de mayor impacto: **Sol Ring, Fecund Greenshell, Bugenhagen, Wise Elder, Beastmaster Ascension**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`14` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **52%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**10** permanentes) · dependencia de cementerio (**4.6%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
*Nota: cambios sugeridos y verificados estadísticamente (pendientes de aprobar/aplicar a tu lista).*
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Nature's Will | Gleaming Splendor | +6.12 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Nature's Will | Norn's Decree | +2.84 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Slaughter the Strong | Gideon's Triumph | +0.88 | Muy alta (>99%) | 100% |
| Pendiente | `SIDEGRADE` | Slaughter the Strong | Final Showdown | -0.22 | Baja / ruido | 0% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Ms. Marvel, Elastic Ally | -1.28 | Muy alta (>99%) | 2.2% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Loran of the Third Path | -1.41 | Muy alta (>99%) | 1% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Valeron Wardens | -1.60 | Muy alta (>99%) | 0.6% |
| Pendiente | `REGRESSION` | Craterhoof Behemoth | Scrapshooter | -2.89 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `476` vars (30.1 ms) · Corpus `10 Mox + 0 Arch (682 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 26.57 s | Deep Goldfish + Pressure + Ablation + Spellbook |
| Suggest & Verify Swaps | `OK` | 12.8 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `SKIPPED` | 0 s | -SkipApplySwaps |
| Final Deep Validation | `SKIPPED` | 0 s | Reused Stage 2 Deep pass (deck unchanged) |
| Budget MILP + Gate | `OK` | 30.63 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$24.77` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.22` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.6`, Louvain Q=`0.2315`, Compression=`0.54`, CES=`0.71`
- **Top MVPs (Ablation):** Sol Ring (12.71), Fecund Greenshell (11.53), Bugenhagen, Wise Elder (9.86), Beastmaster Ascension (8.69), Rasaad yn Bashir (8.54), Finale of Devastation (8.23)
- **Bottom Proactive Watchlist:** Nature's Will (-0.96), Dusk // Dawn (-0.7), The Battle of Bywater (-0.45), Slaughter the Strong (-0.44), Sidar Kondo of Jamuraa (-0.18), Ohran Frostfang (0.42)

</details>