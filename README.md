![David Oyelade · Full-Stack AI Engineer](Drimdave-Blue.png)

I build AI agents and workflow tools. A question I keep coming back to is how an agent should respond when the service it depends on fails.

As the sole engineer at [Nucrox](https://github.com/Drimdave/nucrox-architecture), I built an AI job search platform from scratch and brought it to paying customers. My work included a voice interview coach, a browser extension and Stripe billing.

**[Portfolio](https://davidoyelade.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/oyelade-david/) · [Email](mailto:oyeladedavid1@gmail.com)**

## Try my work

- **DevFlow** · Turn plain English into an editable workflow. Run it and see which steps succeeded, retried, or took the recovery path. [Live demo](https://devflow-delta-ruby.vercel.app/) · [Case study](https://davidoyelade.netlify.app/work/devflow) · [Source](https://github.com/Drimdave/devflow)
- **[Assertly](https://assertly.vercel.app/)** · Test a simulated banking app, report a bug and see which hidden defects you found. [Source](https://github.com/Drimdave/assertly)
- **[Valet](https://valet-quote-service.vercel.app/)** · Try a quote calculator built for an AI agent. The agent handles the conversation. A TypeScript service calculates the price. [Source](https://github.com/Drimdave/valet-quote-service)

## Engineering notes

- **How should a workflow recover when an HTTP request fails?** I added configurable retries for transient failures and separate success and error paths. In production, I verified that a successful request took only the success path and a failed webhook step took only the recovery path. [Engineering case study](https://github.com/Drimdave/devflow/blob/main/CASE_STUDY.md) · [Release CI](https://github.com/Drimdave/devflow/actions/runs/52688823384)
- **[What happens when an AI agent can’t get a price?](https://github.com/Drimdave/valet-quote-service/blob/main/QA_REPORT.md#agent-checks-10-to-11-nov-2026)** I simulated a service outage and a 25-second delay. In both tests, the agent declined to quote a price.
- **[How do you enforce a daily limit when two requests arrive together?](https://github.com/Drimdave/nucrox-architecture#2-how-it-works)** I moved the limit check and credit deduction into one Firestore transaction.

## Open source

- **[AgentBus Cockpit #98](https://github.com/StaysUp/agentbus-cockpit/pull/98)** (merged) · Fixed a dropdown that selected an option when someone pressed Enter to confirm a character while typing.
- **[Dreamshift #1840](https://github.com/dreamshiftdev/dreamshift/pull/1840)** (merged) · Restored the buttons for managing archived chats from the sidebar.
- **[PC Anatomy](https://github.com/Yoosseph/pc-anatomy/discussions/28)** (performance review) · I traced excess JavaScript to Three.js and tested a fix. The maintainer adopted it, cutting the compressed entry bundle from 340 KB to 192 KB.

## Work with me

I’m based in Lagos (UTC+1) and open to remote engineering roles, consulting and sponsored relocation. If you’re building an AI product or troubleshooting an unreliable workflow, [send me the problem](mailto:oyeladedavid1@gmail.com).
