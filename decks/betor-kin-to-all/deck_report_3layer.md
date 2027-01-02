# Reporte Ejecutivo 3 Capas — Betor, Kin to All

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$471.15** ahorra **$1537.86** frente a Unlimited **$2009.01** manteniendo Score **80/100** (Δ -3.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **83/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~7 de cada 10 partidas (66.3%)** (con protección en mano: **~6 de cada 10 partidas (55.5%)**; turno letal promedio: **T6.98**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (89.1%)** (retraso medio **0.18 turnos**, **38 tierras efectivas**, **0 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (84.9%)** (re-cast comandante **82.2%**, sobrevivís wipes **13.9%**).
- **Experiencia en mesa física:** Fricción **61.5/100** (DFCs=3, Shuffles=10, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$32.18**.
- **Track Budget:** **$471.15** | Score **80/100** | Cierre T7 **62.2%** | Resiliencia **83.6%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,780,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **68.57 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.18` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Betor, Kin to All**) protegiendo el primer motor clave (MVPs de mayor impacto: **Deathrite Shaman, Fecund Greenshell, Akroma's Will, Felothar the Steadfast**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`11` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **49.3%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**7** permanentes) · dependencia de cementerio (**3.1%**) · respuestas a tierras molestas (**5**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Canopy Gargantuan | Bugenhagen, Wise Elder | +4.93 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Slaughter the Strong | Veil of Summer | +2.09 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Canopy Gargantuan | Firemane Commando | +1.91 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Slaughter the Strong | Dawn's Truce | +1.73 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Canopy Gargantuan | Gluntch, the Bestower | +1.54 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Slaughter the Strong | Heritage Reclamation | +1.50 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Slaughter the Strong | Vigorbloom Charm | +1.46 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Slaughter the Strong | Gideon's Triumph | +0.61 | Muy alta (>99%) | 100% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `724` vars (41.7 ms) · Corpus `10 Mox + 39 Arch (1249 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 14.8 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 6.97 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.07 s | Upgrades applied -> auto_20270101_212708.txt |
| Final Deep Validation | `OK` | 16.26 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 27.58 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$32.18` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.07` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.535`, Louvain Q=`0.2229`, Compression=`0.59`, CES=`0.71`
- **Top MVPs (Ablation):** Deathrite Shaman (16.95), Fecund Greenshell (15.66), Akroma's Will (13.87), Felothar the Steadfast (10.94), Walking Bulwark (10.78), Assault Formation (9.98)
- **Bottom Proactive Watchlist:** The Walls of Ba Sing Se (-2.36), Expel the Interlopers (-1.82), Doran, Besieged by Time (-0.79), Tree of Perdition (-0.54), Tree of Redemption (-0.54), Retaliate (-0.35)

</details>