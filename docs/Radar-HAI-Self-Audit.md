# Radar — HAI Self-Audit

Radar is an AI-powered assistant that generates financial and operational advice. It analyzes APR records and uses its trained knowledge to provide recommendations at the request of administrative users.

The interactions are distributed across the following screens:

- **P1:** [Radar main menu](images/radar-hai-before/P1-menu-radar.png).
- **P2:** [Analysis generation](images/radar-hai-before/P2-carga-resumen-financiero.png).
- **P3:** [Financial overview](images/radar-hai-before/P3-resumen-financiero.png).
- **P4:** [Payment analysis](images/radar-hai-before/P4-analisis-de-pagos.png).
- **P5:** [Debt collection strategy](images/radar-hai-before/P5-estrategia-de-recaudacion.png).
- **P6:** [Abnormal meter reading detection](images/radar-hai-before/P6-deteccion-de-lecturas-anomalas.png).
- **P7:** [Operational diagnosis](images/radar-hai-before/P7-diagnostico-operativo.png).

## Steps 1 and 2 — Scope and applicability

The audit evaluates Radar across P1 to P7. Four guidelines are considered not applicable, **G3**, because the service is activated exclusively upon request; **G12**, because each analysis is independent; **G13**, because Radar does not personalize its behavior based on previous user interactions; and **G16**, because requesting an analysis does not alter the AI's future behavior. Feedback intended for error review does not automatically change subsequent analyses.

## Steps 3 and 4 — Guideline evaluation

The judgments adapt the evaluation procedure in Amershi et al. (2019) to four design-oriented categories (Complies, Partially complies, Does not comply, and Not applicable). The initial interface evidence is available in [the before-redesign captures](images/radar-hai-before/).

| Guideline | Screen | Judgment | Evidence and justification |
|---|---|---|---|
| G1 — Make clear what the system can do | P1 | Complies | Radar's description and five analysis buttons communicate its purpose and available analyses. |
| G2 — Make clear how well the system can do what it can do | P3–P7 | Does not comply | Reports lack information about reliability and uncertainty. |
| G3 — Time services based on context | — | Not applicable | Radar operates exclusively upon request. |
| G4 — Show contextually relevant information | P3–P7 | Complies | Reports provide information relevant to the requested analysis, including payment figures in P4 and incident information in P7. |
| G5 — Match relevant social norms | P3–P7 | Complies | Reports use professional and respectful language, including the debt repayment recommendation in P5. |
| G6 — Mitigate social biases | P5 | Does not comply | Debt collection recommendations do not demonstrate how individual socioeconomic circumstances are considered or explain the criteria applied. |
| G7 — Support efficient invocation | P1 | Complies | Each analysis can be requested through a single button. |
| G8 — Support efficient dismissal | P3–P7 | Complies | The return button allows users to dismiss reports and ignore recommendations. |
| G9 — Support efficient correction | P3–P7 | Does not comply | Users cannot correct inaccurate results. |
| G10 — Scope services when in doubt | P3–P7 | Does not comply | No response is defined for insufficient or contradictory information. |
| G11 — Make clear why the system did what it did | P3–P7 | Partially complies | Reports present supporting data, such as the financial figures in P3, but do not explain every recommendation, such as the proposed repayment plans in P5. |
| G12 — Remember recent interactions | — | Not applicable | Each analysis is independent. |
| G13 — Learn from user behavior | — | Not applicable | Radar does not personalize its behavior. |
| G14 — Update and adapt cautiously | All | Does not comply | No mechanism is defined for managing changes in AI behavior. |
| G15 — Encourage granular feedback | P3–P7 | Does not comply | Users cannot provide feedback on individual recommendations. |
| G16 — Convey the consequences of user actions | — | Not applicable | Analysis requests do not modify future AI behavior. |
| G17 — Provide global controls | P1 | Partially complies | The five analysis buttons give users control over when and what to request, but Radar lacks dedicated configuration controls. |
| G18 — Notify users about changes | All | Does not comply | No mechanism exists to communicate changes in AI capabilities. |

### Evaluation summary

Radar complies with five guidelines (G1, G4, G5, G7, G8), partially complies with two (G11, G17), and does not comply with seven (G2, G6, G9, G10, G14, G15, G18). The remaining four (G3, G12, G13, G16) are not applicable.

While Radar provides a clear and accessible interaction with relevant information, its design requires improvements in how it communicates uncertainty, explains recommendations, and allows users to correct results and provide feedback.

## Step 5 — Prioritization

| Error ID | Guidelines | Potential error | Cost to the user | Priority |
|---|---|---|---|---|---:|
| E1 | G2, G6, G10, G11 | Inappropriate debt collection recommendations based on incomplete information. | High — Financial or social harm to APR members. | 1 |
| E2 | G2, G10 | Inaccurate financial projections presented with excessive certainty. | High — Poor financial planning. | 1 |
| E3 | G9, G11 | Incorrect identification of meter reading anomalies. | Medium — Unnecessary inspections or missed maintenance needs. | 2 |
| E4 | G14, G18 | Changes in AI behavior without notification. | Medium — Inconsistent recommendations and unexpected results. | 2 |
| E5 | G15, G17 | Limited feedback and configuration mechanisms. | Low — Reduced confidence and control over Radar. | 3 |

The error IDs are used consistently across the audit and error matrix. Priority 1 corresponds to high cost, priority 2 to medium cost, and priority 3 to low cost.

## Step 6 — Redesign and re-audit

Following the initial evaluation, Radar's five report interfaces were updated with an AI-generated analysis notice, a section explaining the basis of the recommendations, a Report an error button, and a feedback button. The redesigned prototype also includes dialogs for submitting errors, feedback, and corrections, two shared animated loading screens, and P8, an alternative result screen for insufficient information. Regeneration updates the original report interface and its recommendations while retaining reporting and feedback controls. See the [final interface evidence](images/radar-hai-final/).

The re-audit evaluates the designed interaction using the current [high-fidelity Figma prototype](https://www.figma.com/design/tZlwdmhtDT9m3WLjeJsZVi/Hi-Fi?node-id=404-2953) as evidence. Report submission, feedback, and regeneration are simulated. Each report has a predefined correction and revised result for demonstration purposes.

| Guideline | Screen / flow | Initial judgment | Error ID and cost | Interface change | Before → after evidence | Re-audit judgment |
|---|---|---|---|---|---|---|
| G1 — Make clear what the system can do | P1 | Complies | — | The introductory description and five analysis buttons remain available. | [P1 before](images/radar-hai-before/P1-menu-radar.png) → [P1 after](images/radar-hai-final/P1-menu-radar.png) | Complies |
| G2 — Make clear how well the system can do what it can do | P3–P8 | Does not comply | E1, E2 — High | The new clarification panel identifies results as AI-generated, warns of possible errors and inaccurate estimates, and explains the basis and limitations of the analysis. P8 communicates when the available data is insufficient for a reliable result. | [P3 before](images/radar-hai-before/P3-resumen-financiero.png) → [P3 modified](images/radar-hai-final/P3-resumen-financiero.png), [P8 added](images/radar-hai-final/P8-informacion-insuficiente.png) | Complies |
| G3 — Time services based on context | — | Not applicable | — | Radar continues to operate exclusively upon request. | — | Not applicable |
| G4 — Show contextually relevant information | P3–P7 | Complies | — | Reports retain their relevant financial and operational data. | [P4 before](images/radar-hai-before/P4-analisis-de-pagos.png) → [P4 after](images/radar-hai-final/P4-analisis-de-pagos.png); [P7 before](images/radar-hai-before/P7-diagnostico-operativo.png) → [P7 after](images/radar-hai-final/P7-diagnostico-operativo.png) | Complies |
| G5 — Match relevant social norms | P3–P7 | Complies | — | The recommendations and new clarification text retain professional and respectful language. | [P5 before](images/radar-hai-before/P5-estrategia-de-recaudacion.png) → [P5 after](images/radar-hai-final/P5-estrategia-de-recaudacion.png) | Complies |
| G6 — Mitigate social biases | P5 | Does not comply | E1 — High | The debt collection report states that recommendations use only APR records and apply consistent criteria to all members. | [P5 before](images/radar-hai-before/P5-estrategia-de-recaudacion.png) → [P5 modified](images/radar-hai-final/P5-estrategia-de-recaudacion.png) | Complies |
| G7 — Support efficient invocation | P1 | Complies | — | Each analysis remains accessible through a single button. | [P1 before](images/radar-hai-before/P1-menu-radar.png) → [P1 after](images/radar-hai-final/P1-menu-radar.png) | Complies |
| G8 — Support efficient dismissal | P3–P7 | Complies | — | The return button remains available, and the new dialogs include a Cancel button. | [P3 before](images/radar-hai-before/P3-resumen-financiero.png) → [P3 after](images/radar-hai-final/P3-resumen-financiero.png), [error dialog added](images/radar-hai-final/dialog-reportar-error.png) | Complies |
| G9 — Support efficient correction | P3–P7 | Does not comply | E3 — Medium | The Reportar un error dialog offers a correction and regeneration flow. The updated report displays revised recommendations and retains the error reporting controls. | [P5 before](images/radar-hai-before/P5-estrategia-de-recaudacion.png) → [error dialog added](images/radar-hai-final/dialog-reportar-error.png), [correction dialog added](images/radar-hai-final/dialog-corregir-analisis.png), [P5 regenerated](images/radar-hai-final/P5-estrategia-de-recaudacion-corregida.png) | Complies |
| G10 — Scope services when in doubt | P3–P8 | Does not comply | E1, E2 — High | The insufficient-information screen withholds recommendations and explains why no reliable analysis can be generated. A labeled demonstration button in each report allows this condition to be simulated. | [P3 before](images/radar-hai-before/P3-resumen-financiero.png) → [P3 modified](images/radar-hai-final/P3-resumen-financiero.png), [P8 added](images/radar-hai-final/P8-informacion-insuficiente.png) | Complies |
| G11 — Make clear why the system did what it did | P3–P7 | Partially complies | E1 — High, E3 — Medium | Reports explain the basis of their recommendations. The corrected collection strategy also explains why the repayment installments were recalculated. | [P6 before](images/radar-hai-before/P6-deteccion-de-lecturas-anomalas.png) → [P6 modified](images/radar-hai-final/P6-deteccion-de-lecturas-anomalas.png), [P5 regenerated](images/radar-hai-final/P5-estrategia-de-recaudacion-corregida.png) | Complies |
| G12 — Remember recent interactions | — | Not applicable | — | Each analysis remains independent. | — | Not applicable |
| G13 — Learn from user behavior | — | Not applicable | — | Feedback does not automatically personalize future analyses. | — | Not applicable |
| G14 — Update and adapt cautiously | All | Does not comply | E4 — Medium | Adaptive AI behavior remains outside the current design scope. | — | Does not comply |
| G15 — Encourage granular feedback | P3–P7 | Does not comply | E5 — Low | The feedback dialog explicitly invites users to identify and comment on a specific recommendation. | [P4 before](images/radar-hai-before/P4-analisis-de-pagos.png) → [P4 modified](images/radar-hai-final/P4-analisis-de-pagos.png), [feedback dialog added](images/radar-hai-final/dialog-feedback.png), [confirmation added](images/radar-hai-final/dialog-confirmacion.png) | Complies |
| G16 — Convey the consequences of user actions | — | Not applicable | — | Feedback supports quality evaluation. The correction is limited to the current analysis and does not automatically modify future AI behavior. | [Correction dialog](images/radar-hai-final/dialog-corregir-analisis.png), [feedback confirmation](images/radar-hai-final/dialog-confirmacion.png) | Not applicable |
| G17 — Provide global controls | P1 | Partially complies | E5 — Low | Users retain control over analysis requests, but dedicated Radar configuration remains outside the current scope. | [P1 before](images/radar-hai-before/P1-menu-radar.png) → [P1 after](images/radar-hai-final/P1-menu-radar.png) | Partially complies |
| G18 — Notify users about changes | All | Does not comply | E4 — Medium | AI update notifications remain outside the current design scope. | — | Does not comply |

### Additional interface evidence

The original loading flow used a separate loading pair for every report. All analyses now share two loading states with a dynamically selected report title.

| Screen | Original | Final |
|---|---|---|
| P2 — Analysis generation | [Loading start](images/radar-hai-before/P2-carga-resumen-financiero.png), [loading complete](images/radar-hai-before/P2-carga-resumen-financiero-completa.png) | [Shared loading start](images/radar-hai-final/P2-carga-radar-inicio.png), [shared loading complete](images/radar-hai-final/P2-carga-radar-completa.png) |
### Re-audit summary

Radar now complies with eleven guidelines (G1, G2, G4, G5, G6, G7, G8, G9, G10, G11, G15), partially complies with one (G17), and does not comply with two (G14, G18). Four guidelines (G3, G12, G13, G16) remain not applicable.

The redesign improves transparency by identifying AI-generated results and explaining the criteria behind recommendations. Users can report inaccurate results, provide feedback, and regenerate the requested analysis with a correction. Radar also provides a specific state for insufficient information. Adaptive behavior, update notifications, and dedicated configuration remain outside the current design scope.
