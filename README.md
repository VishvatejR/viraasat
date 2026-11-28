# Virasat - Family Financial Readiness

**Know what you own. Resolve the gaps. Prepare your family.**

Virasat is an interactive fintech product prototype designed to help Indian families organise financial assets, identify nomination-related gaps and prepare for future inheritance claims. It brings account inventory, readiness tracking and family handoff into one guided experience.

Built as a Product Manager assignment (Option B: a new financial product), the project focuses on user trust, practical product design, commercial feasibility and responsible use of financial data.

## The problem

Financial assets are often spread across bank accounts, fixed deposits, mutual funds, demat accounts, insurance policies and provident funds. Family members may not know where these assets are held, whether nominations are current or what documents institutions require for claims.

Virasat proposes a proactive approach: identify gaps while the account holder can address them, record evidence of corrections and prepare a clear handoff for family members.

## Key features

| Feature | Description |
| --- | --- |
| Financial inventory | Explore a sample household and manually add fictional financial items. |
| Readiness dashboard | Track the proportion of listed items with evidence recorded and prioritise unresolved gaps. |
| Guided resolution | View institution-specific guidance, record pending requests and document completed corrections. |
| Family handoff | Export an institution-only account map without balances after opting in. |
| Claim playbook | Review indicative document requirements, update sample claim statuses and download a checklist. |
| Financial clarity | Distinguish existing assets from contingent insurance cover. |
| Product strategy | Explore market sizing, competitors, monetisation, design choices, acquisition, risk and success metrics. |
| Local demo state | Save progress in browser storage where available, with a reset option. |

## How it works

1. **Discover:** load a sample family inventory or add fictional financial items manually.
2. **Identify:** inspect missing, outdated or unverified nomination records.
3. **Resolve:** follow the proposed institution-specific correction steps.
4. **Record:** enter a sample acknowledgement and evidence note; a pending request alone does not improve the score.
5. **Prepare:** export the institution-only family map and review the claim playbook.

### Readiness score

```text
Readiness (%) = 100 × items marked ready with evidence recorded / total listed items
```

The sample family starts with 2 of 8 items ready (25%). Recording evidence for an additional item raises the score to 38% (3 of 8, rounded). Adding an unverified ninth item lowers it to 33%.

The score measures recorded preparation progress, not the probability of a successful claim or a guarantee of legal entitlement.

## Try the prototype

Open `index.html` in Chrome, Edge or another modern browser. No installation, backend, API key or build step is required.

For a quick demo:

- Select **Explore sample family** and **Load sample account map**.
- Open the HDFC Bank item and mark its request pending. Observe that readiness stays at 25%.
- Reopen the item, select a sample acknowledgement, enter a fictional evidence note and confirm the review. Readiness increases to 38%.
- Add a fictional financial item, export the family map and download the claim checklist.
- Open **Product strategy** to explore the business case.

## Product and business strategy

The proposed target audience is Indian working adults with dependants and financial assets across multiple institutions. The initial launch hypothesis is a free readiness experience, a ₹999/year family subscription and a future assisted-claim service.

The [two-page product strategy](./Virasat_Product_Strategy.pdf) covers all eight assignment requirements:

1. Product-market fit
2. Market study and sizing (TAM, SAM, SOM)
3. Competitor analysis
4. Revenue roadmap and unit economics
5. Design choices and prioritisation
6. Go-to-market strategy for the first 1,000 users
7. Regulatory and risk considerations
8. North-star metric and supporting KPIs

Market estimates, pricing, acquisition costs and customer retention targets are hypotheses, not achieved business results. Research sources and assumptions are distinguished in the strategy document.

## Technology stack

- **HTML5** — application structure
- **CSS3** — responsive interface and visual design
- **Vanilla JavaScript** — navigation, readiness calculation, form handling and exports
- **Web Storage API** — browser-local demonstration state

## Repository structure

```text
Virasat/
├── index.html                     # Interactive application
├── Virasat_Product_Strategy.pdf   # Two-page product case
└── README.md                      # Project documentation
```

## Deploy on Vercel

1. Upload the repository files to GitHub, keeping `index.html` at the root.
2. Import the repository at [vercel.com/new](https://vercel.com/new).
3. Select the **Other** framework preset, repository root `./`, no build or install command, and output directory `.`.
4. Deploy and test the resulting public URL in a private browser window.

No environment variables are required.

## Scope, privacy and limitations

This is a product prototype, not a live financial service. It does not connect to banks or Account Aggregators, independently verify nominees, change nominations, submit claims, process payments or implement production-grade family access. Sample discovery and claim workflows use fictional data. Evidence recording is a user action, not external verification.

Use fictional entries only; browser storage is not a secure document vault. A production release would require appropriate regulated partnerships, consent controls, security review and institution-specific verification. Customer discovery and willingness-to-pay testing remain proposed activities.

## Project provenance

This version builds on the supplied Virasat concept and prototype materials, with an expanded implementation and revised product strategy. It does not claim independent authorship of the underlying concept. Any third-party materials should be reused in accordance with the applicable permissions.
