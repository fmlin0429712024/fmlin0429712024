# Forest Lin

**AI Transformation Consultant & Builder | Forward Deployed Engineering**

I turn complex, regulated operations into practical, governed Agentic AI workflows — from domain discovery and rapid POC development to evaluation, human controls, and a path to production.

My recent work centers on healthcare operations. My background also includes 25 years across enterprise architecture, industrial IoT, energy, manufacturing, technical consulting, and solution delivery.

## PDLC Lab

**AI can build it fast. The hard part is proving it works, and knowing what to do next.**

One method, end to end: the product development life cycle (PDLC), with the engineering one (SDLC) inside it.

![The product loop, PRD, offline evals, release, online evals, with the engineering loop, issue, PR, CI, merge, inside it](docs/images/flywheel-evals.svg)

It answers three questions about any AI product:

1. **Is quality enforced, or just promised?** Every change goes through a PR, CI and a human sign-off.
2. **Who checks the AI?** Code decides what has one right answer. For the rest, **offline evals** score it against a gold set before release, and a person settles the disputes.
3. **Does it earn its place after launch?** Pass and kill lines are set up front: continue, pivot or retire. **Online evals** go on in real use, where nobody has the answers yet: experts correct the AI in their own words, and each correction comes back as an issue.

**Four projects, chosen to show four ways of building.** In the first two, AI makes the judgment, so the hard part is proving it is good. In the third the answers are exact, so the hard part is delivering them safely, every time. The fourth is a stress test: does the method still hold in a field I had never worked in, when the product is not software but a hardware design?

| The case | What it shows |
|---|---|
| **[Clinical Documentation Audit](https://github.com/fmlin0429712024/clinical-documentation-audit-poc)**<br/>By hand, only a sample of dialysis records ever gets checked. Here **AI thinks like an audit nurse** and reviews every one; the nurse decides. | **Evals, the basic flow**<br/>Offline: a gold set scored in one batch, at a speed no manual QA can match. Online: an expert corrects the AI as she works. Five scripted nurses rehearse it in CI. |
| **[MA Bid Pricing Agent](https://github.com/fmlin0429712024/ma-bid-pricing-agent)**<br/>A Medicare Advantage plan prices next year from past claims. Here **AI thinks like an actuary**, prepares the 2027 data and writes down why; the actuary decides. | **Evals, plus time**<br/>A forecast has two judges. The expert says today whether the reasoning is sound; reality says later whether it came true (actual vs. expected). The first is running, the second is next. |
| **[Supplemental Benefits Scorecard](https://github.com/fmlin0429712024/supplemental-benefits-scorecard)**<br/>Four data feeds, four owners, one question from the executives: is the benefits program working? ([live demo](https://scorecard-web-prod-51058313466.us-central1.run.app)) | **Classic CI/CD, all the way to the cloud**<br/>No AI in the product: tests and data contracts decide. Terraform provisions, one image is promoted from dev to production, a person signs off. AI works on the pipeline: it drafts issues, writes code and reviews it. |
| **[Custom Edge AI Chip](https://github.com/fmlin0429712024/custom-edge-ai-chip-poc)**<br/>**Why a chip?** To test the method, not to change fields. A farm machine has to answer offline, so a small piece of its AI becomes a circuit (a fictional, educational scenario). | **A stress test of the method**<br/>New field, new kind of deliverable: a chip layout file instead of a service. Round one held: with AI, a newcomer went from the product need to a real layout of one very small block. The tools are the judge, so the evals are exact: right answers, area, timing. |

**Start your own:** [AI Product Starter](https://github.com/fmlin0429712024/ai-product-starter) packages the method as a free GitHub template.

## How I work

**Set the lines, let it run, step in at the gates.** Every time a step needs me, I ask whether a check or a second AI could take it. What stays with me is what only a person can do: decide what good looks like, settle what the AIs can't, and sign off the release.

The better the checks, the more one person can direct at once. That is where this is heading: one method, several products, side by side.

**Have a process that is slow, regulated, or only ever spot-checked?** Bring one. We start with a page that says what success looks like, and what would make us stop. [Let's talk](mailto:fmlin429@gmail.com).

---

**Currently building:** LinkHealth — an AI service company for healthcare operations, built as composable plugins on DeepSeek Harness (every capability is a plugin, every product is a profile).

## Earlier work

| | |
| --- | --- |
| [🧠 **Domain Expertise**](docs/domain-expertise/) | How I map a vertical before I build in it — ecosystem roles, how money and data actually move, where Agentic AI has a real opening. Start here to see how I reason about a space. |
| [🚀 **Project Showcase**](docs/project-showcase.md) | What I've actually built — LinkHealth's DSH plugins, POCs across healthcare/industrial/financial, MLOps/LLMOps labs. |

> Public-safe, synthetic showcases for communicating workflow and solution design — client deliverables and production artifacts are protected by confidentiality obligations and are not represented here.

[LinkedIn](https://www.linkedin.com/in/forest-lin-7672186/) · [Email](mailto:fmlin429@gmail.com)
