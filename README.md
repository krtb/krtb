# Kurt Bauer

`Senior Customer Engineer` · `Brooklyn, NY`

[🇺🇸 English](https://kurtbauer.org/en) · [🇵🇪 Español (Perú)](https://kurtbauer.org/es) · [🇩🇪 Deutsch](https://kurtbauer.org/de)

I work with customers on [Pendo Predict](https://www.pendo.io/product/pendo-predict/). Customer success teams use its risk scores to decide who to contact before renewal. I check how customers define churn, test for data leakage and compare predictions with actual renewals.

I built a repository for our customer engineering team around Python query generators written by two colleagues. I added YAML model specifications, a SQL catalog generator and tests that compare generated output with saved examples.

Before Predict, I spent four and a half years in professional services. I worked on the Vue.js interface of our migration tool and added API routes to its Node.js and Express server.

I wrote JavaScript for [support chat integrations](https://kurtbauer.org/projects/salesforce-embedded-chat) that kept the help panel out of the way when a conversation reopened after a refresh. For [Salesforce Knowledge](https://kurtbauer.org/projects/salesforce-knowledge), I traced four missing article suggestions to a row limit. The fifth page was missing from the spreadsheet itself.

I also developed the delivery roadmap for [Pendo Data Sync](https://kurtbauer.org/projects/data-sync). I helped data engineers handle late events without counting the same activity twice in their warehouses.

[Portfolio](https://kurtbauer.org) · [Resume](https://kurtbauer.org/resume) · [LinkedIn](https://www.linkedin.com/in/kurt-bauer)

## Selected Projects

### [Agent Outcome Harness](https://github.com/krtb/agent-outcome-harness)

`Python` `SQLite` `AI evaluation`

**When can an AI agent safely confirm a replacement shipment?**

I designed a harness that checks an agent’s claims against simulated order and carrier records. I replayed nine scenarios using recorded actions from one local Qwen run.

In one case, the carrier accepted a second shipment after the first check. A final read caught the duplicate before the agent could confirm success. In another, the final read timed out, so the harness withheld confirmation even though the shipment was correct.

[Run the demo](https://github.com/krtb/agent-outcome-harness#run-the-demo) · [Evaluation scorecard](https://github.com/krtb/agent-outcome-harness/blob/main/SCORECARD.md) · [Source code](https://github.com/krtb/agent-outcome-harness)

### [Personal Portfolio](https://kurtbauer.org)

`React` `Next.js` `TypeScript` `Tailwind CSS`

The resume uses short contact labels on phones and full URLs in print. I added keyboard focus styles so readers can see which project they’re about to open.

[Source code](https://github.com/krtb/portfolio)

## In Progress

[Second Reader](https://github.com/krtb/second-reader) currently makes a Claude API call and reports token usage and estimated cost. Next I’ll test whether a checklist helps a code reviewer catch defects and how often it raises false alarms.
