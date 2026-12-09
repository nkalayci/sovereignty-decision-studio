# Sovereignty Decision Studio

A standalone, interactive browser demo adapted from the Microsoft Cloud Adoption Framework sovereignty decision tree.

**Private source repository. GitHub Pages and public hosting are not enabled.**

## Run locally

Download and extract the repository ZIP, or clone it:

```powershell
git clone https://github.com/nkalayci/sovereignty-decision-studio.git
Set-Location .\sovereignty-decision-studio
Start-Process .\index.html
```

Open `index.html` in a modern browser. No installation, build, server, Azure subscription or sign-in is required to run the downloaded demo. Accessing this private repository requires GitHub authorization.

## Features

- Guided yes/no decisions with a live highlighted tree.
- Planning prerequisite and an explicit demo-only acknowledgement.
- Public, connected-local, disconnected-local, national-operator and unresolved-fit scenarios.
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
4. Answer Yes to architecture and operational work. Show that both remain open actions, not approvals.
5. Revisit an earlier decision in the trail. Downstream answers and the previous model are removed.
6. Download the decision brief or print/save to PDF. Share the exported workload label and assumptions deliberately.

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

## Privacy

Application code, styles and logic are in `index.html`. Answers remain in the current tab and are cleared on reload or Start over. Only an explicit export saves the workload label and answers. Workload text is treated as text, not executable markup.

External Microsoft Learn links open a new tab and make a normal browser request to that destination. The application does not send workload inputs to those links.

## Validation performed

Browser-driven checks covered:

- All five deployment-fit routes through manual answers.
- All five presets with all four combinations of readiness answers: 20 route/readiness cases.
- Planning acknowledgement, revisiting decisions and clearing stale results.
- Exported model, source reference, workload text and open-action contents.
- Clearing answers and workload label on reload.
- Mobile layout at 390px without horizontal overflow.
- Print-media visibility of summary/model and hiding action buttons.
- No application page errors or HTTP requests during the initial route checks.

These are UI/logic checks, not validation of Azure capabilities or legal applicability. PDF generation itself and every browser/device combination were not tested.

## Hosting

This repository is private and has no deployment configured. Adding hosting is a separate decision: verify the hosting service's access controls before using it with private material. A private GitHub repository does not automatically make a hosted website private.
