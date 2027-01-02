# Reporte Ejecutivo 3 Capas — Ghave, Guru of Spores

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$469.19** ahorra **$1861.09** frente a Unlimited **$2330.28** manteniendo Score **84/100** (Δ +2.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **82/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~4 de cada 10 partidas (44.2%)** (con protección en mano: **~4 de cada 10 partidas (36.7%)**; turno letal promedio: **T7.67**).
- **Maná y curva:** jugás en curva en **~8 de cada 10 partidas (84.0%)** (retraso medio **0.25 turnos**, **37 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (76.0%)** (re-cast comandante **79.7%**, sobrevivís wipes **15.8%**).
- **Experiencia en mesa física:** Fricción **90.5/100** (DFCs=7, Shuffles=9, Contadores=4) | Cartas de alto Salt: **1** | Volatilidad de precio 7d: **±$43.24**.
- **Track Budget:** **$469.19** | Score **84/100** | Cierre T7 **50.1%** | Resiliencia **75.7%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,840,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **174.35 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.25` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Ghave, Guru of Spores**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Shaile, Dean of Radiance // Embrose, Dean of Shadow, Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel, Beastmaster Ascension**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `11` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **69.2%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**17** permanentes) · dependencia de cementerio (**4.4%**) · respuestas a tierras molestas (**3**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Craterhoof Behemoth | Shaile, Dean of Radiance // Embrose, Dean of Shadow | +4.97 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Toxic Deluge | Veil of Summer | +1.60 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Abzan Charm | +1.30 | Muy alta (>99%) | 97.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Abrupt Decay | +1.13 | Muy alta (>99%) | 99.6% |
| Pendiente | `CONFIRMED_UPGRADE` | Toxic Deluge | Heritage Reclamation | +1.08 | Muy alta (>99%) | 99.6% |
| ✓ Aplicado | `SIDEGRADE` | Bojuka Bog | Phyrexian Tower | +0.36 | Baja / ruido | 87.8% |
| Pendiente | `SIDEGRADE` | Bojuka Bog | Gavony Township | +0.20 | Baja / ruido | 44.8% |
| Pendiente | `SIDEGRADE` | Toxic Deluge | Golgari Charm | +0.01 | Baja / ruido | 8.8% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `723` vars (241.8 ms) · Corpus `10 Mox + 33 Arch (1159 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 37.98 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 20.21 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 3.24 s | Upgrades applied -> auto_20270101_213601.txt |
| Final Deep Validation | `OK` | 50.47 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 58.49 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$43.24` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `1.56` | **U_max:** `0` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.628`, Louvain Q=`0.2068`, Compression=`0.58`, CES=`0.7`
- **Top MVPs (Ablation):** Finale of Devastation (17.68), Shaile, Dean of Radiance // Embrose, Dean of Shadow (14.98), Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel (14.27), Beastmaster Ascension (13.16), Sol Ring (11.91), Diabolic Intent (9.38)
- **Bottom Proactive Watchlist:** Doubling Season (-3.4), Parallel Lives (-2.33), The Meathook Massacre (-2.26), Branching Evolution (-1.22), Cauldron of Essence (-0.72), Indatha Triome (-0.38)

</details>