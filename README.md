<div align="center">

# Sovereignty Decision Studio

### Sovereignty starts with the right questions.

A requirements-first decision companion for sovereignty conversations.<br>
Explore deployment choices, discuss control layers, and leave with a reasoned next step.

**Offline-capable &nbsp; / &nbsp; No sign-in &nbsp; / &nbsp; No runtime dependencies**

[Open the studio](https://nkalayci.github.io/sovereignty-decision-studio/) · [Run locally](#run-locally) · [Explore the workflow](#what-it-does) · [Sources & references](#sources--references)

![Sovereignty Decision Studio showing the guided questions and live decision tree](docs/studio-preview.png)

</div>

> **A facilitated decision aid, not a compliance score.** Answers are assumptions, not verified evidence. This independent demo is not a Microsoft product, legal advice, compliance certification, eligibility confirmation or production approval.

## Why this exists

Sovereignty conversations often jump from a legal or business concern straight to a deployment product. Studio creates space for the questions in between:

1. **What is required?** Start with documented obligations, accountable owners and risk.
2. **Which direction fits?** Explore public, connected-local, disconnected-local and national-operator options without forcing an answer when the fit remains unresolved.
3. **Which controls need validation?** Discuss residency, protection at rest and in transit, and protection in use.
4. **What happens next?** Surface architecture and operational work, then export a brief for the next conversation.

Built for architects, platform teams and workshop facilitators. The current app supports the conversation; it does not collect a requirements catalog, inspect Azure or approve a deployment.

## Run locally

Download and extract the [repository ZIP](https://github.com/nkalayci/sovereignty-decision-studio/archive/refs/heads/main.zip), or clone it:

```powershell
git clone https://github.com/nkalayci/sovereignty-decision-studio.git
Set-Location .\sovereignty-decision-studio
Start-Process .\index.html
```

Open [index.html](index.html) in a modern browser. No installation, build, server, Azure subscription or sign-in is required. Once downloaded, the interactive app works without an internet connection; opening external references requires connectivity.

Prefer a browser link? Open the [GitHub Pages demo](https://nkalayci.github.io/sovereignty-decision-studio/). The hosted app uses the same standalone source as the local version. GitHub serves the website and may process normal request metadata; the application does not transmit workload inputs or answers.

## What it does

| In the studio | What you get |
|---|---|
| Guided decisions | Yes/no questions, an explicit planning acknowledgement and a live highlighted tree |
| Five scenario presets | Public cloud, connected local, disconnected local, national operator and unresolved fit |
| Control profiles | L1, L1 + L2, L1 + L2 + L3, or Not determined |
| Engineering guidance | Expandable implementation questions, evidence to validate and Microsoft Learn links |
| Operational considerations | Monitoring, evidence retention, access, operational data, recovery and onboarding |
| Editable decision trail | Revisit any answer; dependent answers and stale results are cleared |
| Decision brief | Download plain text or print/save to PDF, including the workload label |
| Reading room | Source references and eight planning conversations to take beyond the demo |

Responsive layouts, keyboard controls, visible focus, live status announcements and reduced-motion support are included. No analytics, backend, cookies, browser storage, external fonts or runtime dependencies are used.

## Three-minute presentation route

1. Select **Start over** and optionally name the workload. Use a synthetic label for a shared demo.
2. Answer Yes to defining requirements. Explain the planning prerequisite, then acknowledge the demo assumption to continue.
3. Compare **Connected local** and **Disconnected local** scenario presets.
4. Choose **L1 + L2 + L3**. Expand a layer to inspect implementation and evidence guidance.
5. Answer Yes to architecture and operational work. Both remain **open actions**, not approvals.
6. Expand **Operational evidence across all selected layers** for source-linked discussion prompts.
7. Revisit an earlier decision in the trail. Downstream answers, control profiles and the previous model are removed as applicable.
8. Download the brief or print/save to PDF. Share its workload label, assumptions and control plan deliberately.
9. Open **Grounded in the source** to connect the conversation to organizational readiness beyond deployment.

Presets contain illustrative assumptions. They are not real customer assessments.

## Sources & references

### Primary source: Microsoft Cloud Adoption Framework

[Planning and organizational readiness for sovereignty](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness?tabs=decisiontree) is the main conceptual reference. The following is an original summary of how its planning topics relate to this demo, not a reproduction of the article.

| Planning topic | Conversation to take forward | Coverage in Studio today |
|---|---|---|
| [1. Requirements](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#1-requirements) | Establish drivers, owners, risks, reusable classifications and a workload inventory | Planning prerequisite and discussion prompts; no catalog or inventory collection |
| [2. Controls](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#2-controls) | Trace requirements to control baselines, enforcement and evidence | L1-L3 discussion profiles and evidence guidance; no enforcement or verification |
| [3. Deployment model](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#3-deployment-model) | Evaluate deployment fit and supported capabilities | Guided model direction, including an explicit unresolved result |
| [4. Operating model](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#4-operating-model) | Assign platform operations and operational risk | Readiness questions and deployment-specific validation prompts |
| [5. Roles and responsibilities](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#5-roles-and-responsibilities) | Involve the sponsor, legal, risk, security and platform teams | Reading-room prompts only; no owner assignment or approvals |
| [6. Skilling](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#6-skilling) | Prepare teams for the selected deployment and operating model | Reading-room prompts only; no skills assessment |
| [7. Cost management and FinOps](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#7-cost-management-and-finops) | Plan lifecycle cost, staffing, support and procurement | Reading-room prompts only; no estimates or cost analysis |
| [8. Workload prioritization](https://learn.microsoft.com/en-gb/azure/cloud-adoption-framework/sovereignty/planning-readiness#8-workload-prioritization) | Prioritize gaps by sovereignty risk and business criticality | Reading-room prompts only; no prioritization engine |

### Supporting references and source repositories

- [Implement controls and principles in SLZ](https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/public/implement-controls-principles): the basis for the deeper L1-L3 discussion and management-group context.
- [Operational standards for sovereignty](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/sovereignty/operational-standards?tabs=conceptualintegration): monitoring, evidence, access, operational data, recovery and onboarding.
- [MicrosoftDocs / cloud-adoption-framework](https://github.com/MicrosoftDocs/cloud-adoption-framework): upstream documentation repository; [planning/readiness Markdown source](https://github.com/MicrosoftDocs/cloud-adoption-framework/blob/main/docs/sovereignty/planning-readiness.md).
- [Azure / ALZ-Bicep](https://github.com/Azure/ALZ-Bicep): Azure landing zone implementation reference, not a component bundled or executed by Studio.
- [Azure / azure-policy](https://github.com/Azure/azure-policy): Azure Policy source reference, not a guarantee of workload compliance or a policy deployment performed by this app.

The three Microsoft Learn reference pages were reviewed on **15 December 2026**. Guidance and product capabilities can change; consult the current sources before making a real decision. Microsoft retains ownership of its documentation and illustrations. This repository links to the guidance and uses original explanatory copy and an independently drawn interactive tree; it does not redistribute the source article, official diagrams or product logos.

### Deliberate adaptations and limits

- The current Learn guidance includes standard Azure Public Cloud. This demo scopes its public branch to **Sovereign Public Cloud** and does not implement a separate standard-Azure route. It is not a verbatim or exhaustive implementation of the source tree.
- If public controls do not fit and neither local infrastructure nor national operation explains the gap, the result stays **unresolved** rather than forcing a recommendation.
- National-operator obligations can coexist with other requirements. Review them independently before committing to any model.
- Continuous connectivity means an acceptable, supported management dependency, not merely an available internet connection.
- Yes to governance or operational work records an **open action**. No records an assertion that approved baselines already exist; the app does not verify them.
- Product availability, hardware, licenses, qualifications, contracts, legal obligations and tenant configurations are not verified.

## Understanding L1 / L2 / L3

The deeper step is an original demo extension based on the SLZ reference, not an additional branch claimed to be in the source decision tree.

| Profile | Focus | Interpretation |
|---|---|---|
| L1 | Data residency | Scoped discussion only; not the default Online/Corp SLZ recommendation. Normal encryption and security still apply. |
| L1 + L2 | Residency plus protection at rest and in transit | SLZ Online/Corp reference control pattern, alongside ALZ defaults and organization-specific controls. |
| L1 + L2 + L3 | Add protection in use | SLZ Confidential Online/Corp reference control pattern, dependent on supported confidential-computing configurations. |
| Not determined | Requirements unclear | Control-profile gap remains open in the final summary and export. |

These are not maturity tiers, official customer classifications, clearances or EC SEAL scores. L2 does not universally mandate external keys; L3 does not eliminate application or legal risk. Attested secret release requires a supported combination; external-key Managed HSM does not support Secure Key Release.

For private/local/national models, profiles are requirements to translate, **not** proof that public Azure SLZ policies or equivalent implementations are available. No management-group placement is inferred automatically from the deployment choice.

## Source code & development

The complete application source is included in this repository:

```text
index.html                 Standalone HTML, CSS, SVG tree and JavaScript
README.md                  Positioning, presenter guide, sources and limitations
docs/studio-preview.png    Screenshot of the actual application
.nojekyll                  Serve the source directly on GitHub Pages
```

Edit [index.html](index.html) and reload it in a browser. There is no dependency installation or build step. Preserve offline operation and explicit exports when contributing; do not introduce runtime services or copy Microsoft illustrations into the app.

## Privacy & sharing

Answers remain in the current tab and are cleared on reload or **Start over**. Only an explicit export or print saves the workload label and answers. Workload text is rendered as text, not executable markup.

External reference and repository links make normal browser requests when opened. The app does not send workload inputs to those links. Opening the source guide requires internet access; the local decision flow does not. On GitHub Pages, the initial page request is served by GitHub; use the downloaded version when you need to run without website hosting requests.

This repository is public. Do not commit confidential workload data, exported customer briefs, tenant evidence or private research. Review downloaded and printed briefs before sharing them.

## Validation

Browser checks for the UI refresh on **15 December 2026**, using headless Microsoft Edge, covered:

- All five manually answered deployment routes.
- All five presets, four control profiles and four readiness-answer combinations: **80 cases**.
- Planning acknowledgement, expandable L1-L3 guidance, six operational evidence areas and clearing downstream state when revisiting answers.
- Plain-text export contents, including workload text, selected layers, source references and open actions.
- Responsive layouts at **320, 390, 768, 1024 and 1440px**, with no horizontal overflow in the checked states.
- Keyboard skip navigation, reload/reset clearing, direct local-file execution and no application page errors.
- Print-only workload labels, expansion/restoration of control details, hidden print actions and generation of an A4 PDF.
- No external requests during the initial local page load, plus all eight planning-topic reference anchors.

These are UI and logic checks, not validation of Azure capabilities, legal applicability or compliance. The checks do not establish full accessibility conformance or coverage of every browser, device and printer. No automated test runner or test CI pipeline is configured in this repository.

## Publishing

GitHub Pages serves the `main` branch from the repository root. The empty [.nojekyll](.nojekyll) marker bypasses Jekyll processing; there is no application build or package installation. Publishing changes to `main` updates the public demo after GitHub's Pages deployment completes.
