# Reporte Ejecutivo 3 Capas — Killian, Decisive Mentor

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$454.33** ahorra **$474.50** frente a Unlimited **$928.83** manteniendo Score **74/100** (Δ +0.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **74/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~0 de cada 10 partidas (3.5%)** (con protección en mano: **~0 de cada 10 partidas (3.2%)**; turno letal promedio: **T8.83**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (82.8%)** (retraso medio **0.24 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (75.6%)** (re-cast comandante **96.7%**, sobrevivís wipes **12.5%**).
- **Experiencia en mesa física:** Fricción **58.5/100** (DFCs=5, Shuffles=8, Contadores=1) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$36.81**.
- **Track Budget:** **$454.33** | Score **74/100** | Cierre T7 **3.3%** | Resiliencia **69.3%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,800,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **137.4 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.24` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Killian, Decisive Mentor**) protegiendo el primer motor clave (MVPs de mayor impacto: **Archon of Sun's Grace, Sol Ring, Flawless Maneuver, Killian, Ink Duelist**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`7` respuestas de stack / `10` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **63.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**28** permanentes) · dependencia de cementerio (**6%**) · respuestas a tierras molestas (**1**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Turbulent Moor | +2.20 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Duelist's Heritage | Gleaming Splendor | +1.98 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Minas Tirith | +1.48 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Lotho, Corrupt Shirriff | Tomik, Wielder of Law | +1.27 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Bojuka Bog | Castle Locthwain | +0.38 | Muy alta (>99%) | 94.8% |
| ✓ Aplicado | `SIDEGRADE` | Bojuka Bog | War Room | +0.25 | Baja / ruido · ⚠️ colisión bucket | 62.4% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Bonders' Enclave | +0.25 | Baja / ruido · ⚠️ colisión bucket | 62.4% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Stardew Valley | +0.25 | Baja / ruido · ⚠️ colisión bucket | 63% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `489` vars (33.9 ms) · Corpus `10 Mox + 33 Arch (804 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 29.6 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 16.76 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 5.87 s | Upgrades applied -> auto_20270101_010145.txt |
| Final Deep Validation | `OK` | 32.44 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 50.3 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$36.81` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `0.9` | **U_max:** `4` | **Colorless Headroom:** `1` | **F2F T7:** `0.01%`
- **Grafo de Sinergia:** PPR connected=`0.658`, Louvain Q=`0.1661`, Compression=`0.54`, CES=`2.72`
- **Top MVPs (Ablation):** Archon of Sun's Grace (4.78), Sol Ring (4.3), Flawless Maneuver (3.26), Killian, Ink Duelist (3), Starfield Mystic (2.71), Light-Paws, Emperor's Voice (2.61)
- **Bottom Proactive Watchlist:** Kozilek's Command (-1.35), Sage's Reverie (-0.88), Mantle of the Ancients (-0.78), Winds of Rath (-0.7), Shadowy Backstreet (-0.58), Retether (-0.52)

</details>