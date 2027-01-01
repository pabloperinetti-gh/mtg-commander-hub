# Reporte Ejecutivo 3 Capas — Omnath, Locus of Mana

## Capa 1 — Resumen Ejecutivo (30 segundos, lenguaje de mesa)
> **¿Unlimited o Budget?** Budget **$472.84** ahorra **$369.11** frente a Unlimited **$841.95** manteniendo Score **74/100** (Δ +1.0 pts vs Unlimited).
- **Veredicto Bracket 3 Clash (0 Game Changers · 0 combos 2 cartas · 0 MLD):** **`PASS`** — Score **73/100**.
- **Ritmo de cierre (Turno 7):** cerrás o dejás mesa letal en **~5 de cada 10 partidas (54.1%)** (con protección en mano: **~3 de cada 10 partidas (34.1%)**; turno letal promedio: **T7.27**).
- **Maná y curva:** jugás en curva en **~9 de cada 10 partidas (91.4%)** (retraso medio **0.1 turnos**, **39 tierras efectivas**, **1 taplands**).
- **Resiliencia 1v3 (Archenemy):** te recuperás tras focus/wipes en **~8 de cada 10 partidas (82.1%)** (re-cast comandante **90.8%**, sobrevivís wipes **8.2%**).
- **Experiencia en mesa física:** Fricción **45/100** (DFCs=4, Shuffles=4, Contadores=3) | Cartas de alto Salt: **0** | Volatilidad de precio 7d: **±$40.55**.
- **Track Budget:** **$472.84** | Score **74/100** | Cierre T7 **54.2%** | Resiliencia **82.5%**.
- **Esfuerzo de Cómputo:** `AMD Ryzen 5 5600X 6-Core Processor` (6C/12T · 31.9 GB) · **2,460,000 manos simuladas** · *Forge no ejecutado en esta pasada* · **81.33 s**.

## Capa 2 — Plan de Juego 4v4 y Cambios Verificados
### Plan de Juego en Mesa (Guía Rápida)
- **Mulligan ideal (London):** priorizá 3+ tierras (o 2 tierras + rampa temprana MV ≤2) y al menos un motor de robo o jugada en T2–T3; evitá manos sin acción temprana (retraso objetivo ≤ `0.1` turnos).
- **Turnos 1–4 (Setup):** desplegá rampa/comandante (**Omnath, Locus of Mana**) protegiendo el primer motor clave (MVPs de mayor impacto: **Finale of Devastation, Craterhoof Behemoth, Return of the Wildspeaker, Tyvar, the Pummeler**).
- **Turnos 5+ (Cierre y Archenemy 1v3):** guardá protección instantánea o interacción (`10` respuestas de stack / `7` spot removal) antes de comprometer la mesa letal; dependencia del comandante: **25.4%**.
- **Riesgos a vigilar:** exposición a wipes de artefactos/encantamientos (**15** permanentes) · dependencia de cementerio (**3.1%**) · respuestas a tierras molestas (**2**).

### Swaps Empíricos Verificados (`Out → In`)
| Estado | Veredicto | Sale (OUT) | Entra (IN) | Mejora | Confianza | Estabilidad |
|---|---|---|---|---:|---|---:|
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Vedalken Orrery | Stone of Erech | +5.62 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Vedalken Orrery | Soul-Guide Lantern | +5.62 | Muy alta (>99%) · ⚠️ colisión bucket | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Overwhelming Stampede | Legolas's Quick Reflexes | +3.22 | Muy alta (>99%) | 100% |
| Pendiente | `CONFIRMED_UPGRADE` | Vedalken Orrery | The Echoverse Fulcrum | +1.21 | Muy alta (>99%) | 100% |
| ✓ Aplicado | `CONFIRMED_UPGRADE` | Wilderness Reclamation | Welcome to . . . // Jurassic Park | +0.69 | Muy alta (>99%) | 100% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Collective Resistance | -3.90 | Muy alta (>99%) | 0.2% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Return to Nature | -3.97 | Muy alta (>99%) | 0% |
| Pendiente | `REGRESSION` | Overwhelming Stampede | Kozilek's Command | -7.02 | Muy alta (>99%) | 0% |

<details><summary>Ver recibo técnico y desglose por etapa (telemetry.json)</summary>

- **Motor:** plugin v`9.5.0` · MILP `582` vars (146.3 ms) · Corpus `10 Mox + 34 Arch (955 cartas)` · Estado `OK`

| Etapa | Estado | Tiempo | Detalle |
|---|---|---:|---|
| Pre-flight Sync | `SKIPPED` | 0 s | -SkipPreflight |
| Baseline Validation | `OK` | 12.11 s | Goldfish + Karsten + Spellbook |
| Suggest & Verify Swaps | `OK` | 9.53 s | Deep-SA + Global SVD + CRN + BY-FDR + Dirichlet |
| Apply Confirmed Swaps | `OK` | 1.13 s | Upgrades applied -> auto_20270101_003241.txt |
| Final Deep Validation | `OK` | 16.49 s | Deep Goldfish + Pressure + Ablation |
| Budget MILP + Gate | `OK` | 40.14 s | HiGHS MILP <= $500 + Portfolio-VaR + Bipartite Diff |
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

- **Calibración & Modelos:** pesos=`canonical_prior_guarded` | VaR95=`$40.55` (`parametric_corr_ewma`) | Forge Cobertura=`N/A` Pod=`N/A` CI95=`N/A`
- **Karsten Delta:** `2.4` | **U_max:** `4` | **Colorless Headroom:** `0` | **F2F T7:** `0%`
- **Grafo de Sinergia:** PPR connected=`0.567`, Louvain Q=`0.3089`, Compression=`0.58`, CES=`2.63`
- **Top MVPs (Ablation):** Finale of Devastation (15.34), Craterhoof Behemoth (14.75), Return of the Wildspeaker (14.43), Tyvar, the Pummeler (11.28), Legolas's Quick Reflexes (11.17), Pathbreaker Ibex (10.16)
- **Bottom Proactive Watchlist:** Rishkar's Expertise (-1.48), Extinguisher Battleship (-1.44), Genesis Wave (-1.4), Mana Reflection (-1.14), The Great Henge (-1.1), Squall Line (-0.7)

</details>