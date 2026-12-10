# Sovereignty Decision Studio

A standalone, interactive browser demo adapted from the Microsoft Cloud Adoption Framework sovereignty decision tree.

**Public source repository. GitHub Pages is not enabled; no website deployment is configured by this project.**

## Run locally

Download and extract the repository ZIP, or clone it:

```powershell
git clone https://github.com/nkalayci/sovereignty-decision-studio.git
Set-Location .\sovereignty-decision-studio
Start-Process .\index.html
```

Open `index.html` in a modern browser. No installation, build, server, Azure subscription or sign-in is required to run the downloaded demo.

## Features

- Guided yes/no decisions with a live highlighted tree.
- Planning prerequisite and an explicit demo-only acknowledgement.
- Public, connected-local, disconnected-local, national-operator and unresolved-fit scenarios.
- A deeper control step: L1, L1 + L2, L1 + L2 + L3, or Not determined.
- Expandable implementation guidance, evidence to validate and SLZ references for each selected layer.
- Six operational evidence areas linked directly to Microsoft Learn.
- Editable decision history that clears downstream answers.
- Architecture/governance and operational readiness actions.
- Downloadable plain-text decision brief.
- Print/save-to-PDF layout.
- Responsive layout and keyboard-accessible controls.
- No analytics, backend, cookies, browser storage, external fonts or runtime dependencies.

## Three-minute presentation route

1. Select **Start over** and optionally name the workload.
2. Answer Yes to defining requirements. Explain the planning prerequisite, then acknowledge the demo assumption to continue.
3. Compare **Connected local** and **Disconnected local** scenario presets.
4. Choose **L1 + L2 + L3** at the control step. Expand a layer to inspect implementation and evidence guidance.
5. Answer Yes to architecture and operational work. Show that both remain open actions, not approvals.
6. Expand **Operational evidence across all selected layers** for source-linked monitoring, evidence, access, operational-data, recovery and onboarding guidance.
7. Revisit an earlier decision in the trail. Downstream answers, the selected control profile and the previous model are removed as applicable.
8. Download the decision brief or print/save to PDF. Share the exported workload label, assumptions and control plan deliberately.

Presets contain illustrative assumptions. They are not real customer assessments.

## Source and adaptations

[Microsoft CAF: Planning and organizational readiness for sovereignty](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/sovereignty/planning-readiness?tabs=decisiontree), reviewed 9 December 2026.

This is an independent demo, **not an official Microsoft application**. The design is an original interactive adaptation, not a copy of Microsoft's illustration or product logos.

- The supplied diagram starts with Sovereign Public Cloud as the default. The page's alternative text also mentions standard Azure; this demo follows the supplied diagram and does not add a separate standard-Azure branch.
- If public controls do not fit and neither local infrastructure nor national operation explains the gap, the model remains **unresolved** rather than forcing a recommendation.
- National-operator obligations can coexist with other requirements. Review them independently before committing to any model.
- Continuous connectivity means an acceptable, supported management dependency, not merely an available internet connection.
- Yes to governance or operational work records an **open action**. No records an assertion that approved baselines already exist; the app does not verify them.
- No product availability, hardware, license, qualification, contract, legal obligation or tenant configuration is verified.

This is a facilitated decision aid, not legal advice, compliance certification, eligibility confirmation or production approval.

## L1 / L2 / L3 control profiles

The deeper step is an original demo extension based on [SLZ controls and principles](https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/public/implement-controls-principles), reviewed 9 December 2026. It is not a new branch claimed to be in the original executive diagram.

| Profile | Focus | Interpretation |
|---|---|---|
| L1 | Data residency | Scoped discussion only; not the default Online/Corp SLZ recommendation. Normal encryption and security still apply. |
| L1 + L2 | Residency plus protection at rest and in transit | SLZ Online/Corp reference control pattern, alongside ALZ defaults and organization-specific controls. |
| L1 + L2 + L3 | Add protection in use | SLZ Confidential Online/Corp reference control pattern, dependent on supported confidential-computing configurations. |
| Not determined | Requirements unclear | Control-profile gap remains open in the final summary and export. |

The levels are not maturity tiers, official customer classifications, clearances or EC SEAL scores. L2 does not universally mandate external keys; L3 does not eliminate application or legal risk. Attested secret release must use a supported combination; external-key Managed HSM does not support Secure Key Release.

For private/local/national models these profiles are requirements to translate, **not** proof that public Azure SLZ policies or equivalent implementations are available. No management-group placement is inferred automatically from the deployment choice.

The profile card includes implementation/evidence guidance and six cross-cutting operational areas linked to [Operational standards for sovereignty](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/sovereignty/operational-standards?tabs=conceptualintegration). Linked pages and section anchors are external references, not embedded certification checks or confidential internal content.

## Privacy

Application code, styles and logic are in `index.html`. Answers remain in the current tab and are cleared on reload or Start over. Only an explicit export saves the workload label and answers. Workload text is treated as text, not executable markup.

External Microsoft Learn links open a new tab and make a normal browser request to that destination. The application does not send workload inputs to those links.

## Validation performed

Browser-driven checks on the original deployment-tree version covered:

- All five deployment-fit routes through manual answers.
- All five presets with all four combinations of readiness answers: 20 route/readiness cases.
- Planning acknowledgement, revisiting decisions and clearing stale results.
- Exported model, source reference, workload text and open-action contents.
- Clearing answers and workload label on reload.
- Mobile layout at 390px without horizontal overflow.
- Print-media visibility of summary/model and hiding action buttons.
- No application page errors or HTTP requests during the initial route checks.

These are UI/logic checks, not validation of Azure capabilities or legal applicability. PDF generation itself and every browser/device combination were not tested.

The L1-L3 extension received static syntax and structure checks only. Browser verification of the new profile step, expandable evidence and print expansion is outstanding because permission for that check was denied. Original-version browser results must not be interpreted as verification of the extension.

## Hosting

This repository is public and has no website deployment configured. Download or clone it to run the demo locally. Adding hosting is a separate decision; no Pages setting is changed by this update. Do not commit confidential workload data, exported decision briefs or private research to this public repository.
