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

## Steps 3–6 — Consolidated guideline evaluation

Judgments follow an adaptation of the procedure in Amershi et al. (2019), which rated each example on a five-point semantic differential. We use a categorical judgment per guideline (Complies, Partially complies, Does not comply, Not applicable), oriented to design decisions. Each partial judgment identifies the satisfied and unsatisfied elements, and each not applicable judgment explains the guideline's irrelevance to the audited feature.

The table follows the repository template from Section 7 of the HAI audit guide. The Judgment and Evidence columns document the initial design. The last two columns link the findings to the error matrix and the final re-audit, including the revised or added screens. The complete [original interfaces](images/radar-hai-before/) and [revised interfaces](images/radar-hai-final/) are provided for reference.

| Guideline | Screen / flow | Judgment | Evidence | Linked error (matrix) | Design change and re-audit |
|---|---|---|---|---|---|
| G1 — Make clear what the system can do | P1 | Complies | Radar's description and five analysis buttons communicate its purpose and available analyses ([P1 original](images/radar-hai-before/P1-menu-radar.png)). | — | The introductory description and five analysis buttons remain available ([P1 final](images/radar-hai-final/P1-menu-radar.png)). **Complies → Complies.** |
| G2 — Make clear how well the system can do what it can do | P3–P7; P8 added | Does not comply | Reports lack information about reliability and uncertainty ([P3 original](images/radar-hai-before/P3-resumen-financiero.png)). | E1, E2 — High | The clarification panel identifies AI-generated results, warns of possible errors and inaccurate estimates, and explains the basis and limitations of the analysis. P8 communicates when available data is insufficient ([P3 modified](images/radar-hai-final/P3-resumen-financiero.png), [P8 added](images/radar-hai-final/P8-informacion-insuficiente.png)). **Does not comply → Complies.** |
| G3 — Time services based on context | — | Not applicable | Radar operates exclusively upon request. | — | Radar continues to operate exclusively upon request. **Not applicable → Not applicable.** |
| G4 — Show contextually relevant information | P3–P7 | Complies | Reports provide information relevant to the requested analysis, including payment figures and incident information ([P4 original](images/radar-hai-before/P4-analisis-de-pagos.png), [P7 original](images/radar-hai-before/P7-diagnostico-operativo.png)). | — | Reports retain their relevant financial and operational data ([P4 final](images/radar-hai-final/P4-analisis-de-pagos.png), [P7 final](images/radar-hai-final/P7-diagnostico-operativo.png)). **Complies → Complies.** |
| G5 — Match relevant social norms | P3–P7 | Complies | Reports use professional and respectful language, including the debt repayment recommendation ([P5 original](images/radar-hai-before/P5-estrategia-de-recaudacion.png)). | — | The recommendations and clarification text retain professional and respectful language ([P5 final](images/radar-hai-final/P5-estrategia-de-recaudacion.png)). **Complies → Complies.** |
| G6 — Mitigate social biases | P5 | Does not comply | Debt collection recommendations do not demonstrate how individual socioeconomic circumstances are considered or explain the criteria applied ([P5 original](images/radar-hai-before/P5-estrategia-de-recaudacion.png)). | E1 — High | The report states that recommendations use only APR records and apply consistent criteria to all members ([P5 modified](images/radar-hai-final/P5-estrategia-de-recaudacion.png)). **Does not comply → Complies.** |
| G7 — Support efficient invocation | P1 | Complies | Each analysis can be requested through a single button ([P1 original](images/radar-hai-before/P1-menu-radar.png)). | — | Each analysis remains accessible through a single button ([P1 final](images/radar-hai-final/P1-menu-radar.png)). **Complies → Complies.** |
| G8 — Support efficient dismissal | P3–P7 | Complies | The return button allows users to dismiss reports and ignore recommendations ([P3 original](images/radar-hai-before/P3-resumen-financiero.png)). | — | The return button remains available, and the new dialogs include a Cancel button ([P3 final](images/radar-hai-final/P3-resumen-financiero.png), [error dialog added](images/radar-hai-final/dialog-reportar-error.png)). **Complies → Complies.** |
| G9 — Support efficient correction | P3–P7 | Does not comply | Users cannot correct inaccurate results ([P5 original](images/radar-hai-before/P5-estrategia-de-recaudacion.png)). | E3 — Medium | The Reportar un error dialog offers correction and regeneration. The updated report displays revised recommendations and retains error reporting controls ([error dialog added](images/radar-hai-final/dialog-reportar-error.png), [correction dialog added](images/radar-hai-final/dialog-corregir-analisis.png), [P5 regenerated](images/radar-hai-final/P5-estrategia-de-recaudacion-corregida.png)). **Does not comply → Complies.** |
| G10 — Scope services when in doubt | P3–P7; P8 added | Does not comply | No response is defined for insufficient or contradictory information ([P3 original](images/radar-hai-before/P3-resumen-financiero.png)). | E1, E2 — High | P8 withholds recommendations and explains why a reliable analysis cannot be generated. A labeled demonstration button lets users simulate this condition ([P3 modified](images/radar-hai-final/P3-resumen-financiero.png), [P8 added](images/radar-hai-final/P8-informacion-insuficiente.png)). **Does not comply → Complies.** |
| G11 — Make clear why the system did what it did | P3–P7 | Partially complies | Reports present supporting data, such as financial figures ([P3 original](images/radar-hai-before/P3-resumen-financiero.png)), but lack explanations for individual recommendations, such as repayment plans and identified anomalies ([P5 original](images/radar-hai-before/P5-estrategia-de-recaudacion.png), [P6 original](images/radar-hai-before/P6-deteccion-de-lecturas-anomalas.png)). | E1 — High, E3 — Medium | Reports explain the basis of their recommendations. The corrected collection strategy explains why the repayment installments were recalculated ([P6 modified](images/radar-hai-final/P6-deteccion-de-lecturas-anomalas.png), [P5 regenerated](images/radar-hai-final/P5-estrategia-de-recaudacion-corregida.png)). **Partially complies → Complies.** |
| G12 — Remember recent interactions | — | Not applicable | Each analysis is independent. | — | Each analysis remains independent. **Not applicable → Not applicable.** |
| G13 — Learn from user behavior | — | Not applicable | Radar does not personalize its behavior. | — | Feedback does not automatically personalize future analyses. **Not applicable → Not applicable.** |
| G14 — Update and adapt cautiously | All | Does not comply | No mechanism is defined for managing changes in AI behavior across the [original interfaces](images/radar-hai-before/). | E4 — Medium | Adaptive AI behavior remains outside the current design scope. **Does not comply → Does not comply.** |
| G15 — Encourage granular feedback | P3–P7 | Does not comply | Users cannot provide feedback on individual recommendations ([P4 original](images/radar-hai-before/P4-analisis-de-pagos.png)). | E5 — Low | The feedback dialog invites users to identify and comment on a specific recommendation ([P4 modified](images/radar-hai-final/P4-analisis-de-pagos.png), [feedback dialog added](images/radar-hai-final/dialog-feedback.png), [confirmation added](images/radar-hai-final/dialog-confirmacion.png)). **Does not comply → Complies.** |
| G16 — Convey the consequences of user actions | — | Not applicable | Analysis requests do not modify future AI behavior. | — | Feedback supports quality evaluation. Corrections are limited to the current analysis and do not automatically modify future AI behavior ([correction dialog](images/radar-hai-final/dialog-corregir-analisis.png), [feedback confirmation](images/radar-hai-final/dialog-confirmacion.png)). **Not applicable → Not applicable.** |
| G17 — Provide global controls | P1 | Partially complies | The five analysis buttons give users control over when and what to request, but Radar lacks dedicated configuration controls ([P1 original](images/radar-hai-before/P1-menu-radar.png)). | E5 — Low | Users retain control over analysis requests. Dedicated Radar configuration remains outside the current scope ([P1 final](images/radar-hai-final/P1-menu-radar.png)). **Partially complies → Partially complies.** |
| G18 — Notify users about changes | All | Does not comply | No mechanism exists to communicate changes in AI capabilities across the [original interfaces](images/radar-hai-before/). | E4 — Medium | AI update notifications remain outside the current design scope. **Does not comply → Does not comply.** |

### Evaluation summary

Radar complies with five guidelines (G1, G4, G5, G7, G8), partially complies with two (G11, G17), and does not comply with seven (G2, G6, G9, G10, G14, G15, G18). The remaining four (G3, G12, G13, G16) are not applicable.

While Radar provides a clear and accessible interaction with relevant information, its design requires improvements in how it communicates uncertainty, explains recommendations, and allows users to correct results and provide feedback.

## Step 5 — Prioritization and error matrix

| Error ID | Guidelines | Potential error | Cost to the user | Priority | Designed response and screen |
| --- | --- | --- | --- | ---: | --- |
| E1 | G2, G6, G10, G11 | Inappropriate debt collection recommendations based on incomplete information. | High — Financial or social harm to APR members. | 1 | Explain the criteria applied to APR records and withhold recommendations if information is insufficient ([P5](images/radar-hai-final/P5-estrategia-de-recaudacion.png), [P8](images/radar-hai-final/P8-informacion-insuficiente.png)). |
| E2 | G2, G10 | Inaccurate financial projections presented with excessive certainty. | High — Poor financial planning. | 1 | Identify estimates as AI-generated, communicate uncertainty and withhold analysis when the available information is insufficient ([P3](images/radar-hai-final/P3-resumen-financiero.png), [P8](images/radar-hai-final/P8-informacion-insuficiente.png)). |
| E3 | G9, G11 | Incorrect identification of meter reading anomalies. | Medium — Unnecessary inspections or missed maintenance needs. | 2 | Explain findings and allow users to report errors, correct information and request regeneration ([P6](images/radar-hai-final/P6-deteccion-de-lecturas-anomalas.png), [error dialog](images/radar-hai-final/dialog-reportar-error.png), [correction dialog](images/radar-hai-final/dialog-corregir-analisis.png)). |
| E4 | G14, G18 | Changes in AI behavior without notification. | Medium — Inconsistent recommendations and unexpected results. | 2 | Deferred because the current design does not include adaptive behavior or AI update notifications. |
| E5 | G15, G17 | Limited feedback and configuration mechanisms. | Low — Reduced confidence and control over Radar. | 3 | Enable feedback on individual recommendations ([feedback dialog](images/radar-hai-final/dialog-feedback.png)). Dedicated configuration remains outside the current scope. |

The error IDs are used consistently across the audit and error matrix. Priority 1 corresponds to high cost, priority 2 to medium cost, and priority 3 to low cost.

## Step 6 — Redesign and re-audit

Following the initial evaluation, Radar's five report interfaces were updated with an AI-generated analysis notice, a section explaining the basis of the recommendations, a Report an error button, and a feedback button. The redesigned prototype also includes dialogs for submitting errors, feedback, and corrections, two shared animated loading screens, and P8, an alternative result screen for insufficient information. Regeneration updates the original report interface and its recommendations while retaining reporting and feedback controls. See the [final interface evidence](images/radar-hai-final/).

The re-audit evaluates the designed interaction using the current [high-fidelity Figma prototype](https://www.figma.com/design/tZlwdmhtDT9m3WLjeJsZVi/Hi-Fi?node-id=404-2953) as evidence. Report submission, feedback, and regeneration are simulated. Each report has a predefined correction and revised result for demonstration purposes.

### Re-audit summary

Radar now complies with eleven guidelines (G1, G2, G4, G5, G6, G7, G8, G9, G10, G11, G15), partially complies with one (G17), and does not comply with two (G14, G18). Four guidelines (G3, G12, G13, G16) remain not applicable.

The redesign improves transparency by identifying AI-generated results and explaining the criteria behind recommendations. Users can report inaccurate results, provide feedback, and regenerate the requested analysis with a correction. Radar also provides a specific state for insufficient information. Adaptive behavior, update notifications, and dedicated configuration remain outside the current design scope.

## Autonomy contract

Radar operates as a decision-support assistant. Administrative users retain authority over financial and operational decisions, especially those with significant consequences for APR members.

| Autonomy level | Radar's behavior | Justification |
| --- | --- | --- |
| Acts independently | Analyzes available records after a user request. | Analysis alone is reversible and does not alter APR records. |
| Acts and notifies | Presents findings, recommendations and their limitations. | Administrators can review or dismiss results before taking action. |
| Requires permission | Regenerates an analysis using a user-provided correction after the user selects Regenerate analysis. | The user confirms the correction and controls when a revised report is generated. |
| Never acts | Modifies APR records, issues fines, suspends water services or executes financial transactions. | These actions can have significant financial and social consequences and remain under administrative control. |

## AI evaluation plan

Radar's intended interaction can be evaluated through a Wizard of Oz simulation with users who perform APR administrative tasks. The high-fidelity prototype uses simulated records and predefined AI responses, including a corrected analysis and an insufficient-information scenario. Participants will be informed that the AI behavior is simulated.

| Task | Evaluation criteria |
| --- | --- |
| Generate and interpret a financial or operational analysis. | Task completion, clarity of the findings and usefulness of recommendations. |
| Identify the limitations of a recommendation. | Understanding of uncertainty and ability to distinguish an estimate from a recorded figure. |
| Report an inaccurate result and request a correction. | Successful use of the correction flow and understanding of the revised recommendation. |
| Respond to an insufficient-information scenario. | Recognition of why an analysis is unavailable and understanding of the next step. |

Task completion and errors will be recorded through observation, followed by a short interview about comprehension, perceived usefulness and control over AI-generated recommendations. This is a proposed evaluation protocol; no participant results have been collected yet.
