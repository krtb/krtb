# Kurt Bauer

**Senior Customer Engineer at Pendo** · Brooklyn, NY

[🇺🇸 English](https://kurtbauer.org/en) · [🇵🇪 Español](https://kurtbauer.org/es) · [🇩🇪 Deutsch](https://kurtbauer.org/de)

[Portfolio](https://kurtbauer.org) · [Resume](https://kurtbauer.org/resume) · [LinkedIn](https://www.linkedin.com/in/kurt-bauer)

I’ve built JavaScript integrations and led customer migrations at Pendo. For one customer, I pieced together a workflow with more than 140 undocumented steps and got it down to 14.

Today I work on [Pendo Predict](https://kurtbauer.org/projects/predict-model-delivery). When an account we flagged as likely to leave renews anyway, I check how old the data was and what the customer counted as churn.

Two colleagues wrote the Python tools that generate our SQL. I built a SQL catalog generator and added regression tests. They flag changes like “after day 30” becoming “on or after day 30.”

## [Agent Outcome Harness](https://github.com/krtb/agent-outcome-harness)

I can see one replacement shipment in the database. The AI agent’s final check timed out. **Should it tell the customer the replacement is on its way?**

I’d have it hold off. I designed a Python and SQLite experiment to test what the agent can verify before it replies. AI assistants drafted much of the Python.

In another case, the carrier accepted a second shipment between checks. Checking again before the reply caught it. Across nine simulations, false confirmations fell from one to zero.

[See the shipment diagram](https://kurtbauer.org/projects#agent-outcome-harness) · [Run the demo locally](https://github.com/krtb/agent-outcome-harness#run-the-demo) · [Read the scorecard](https://github.com/krtb/agent-outcome-harness/blob/main/SCORECARD.md)

## More work

- [Data Sync](https://kurtbauer.org/projects/data-sync) · A click from Tuesday arrives on Thursday. Which day do you reload? [Try the demo](https://kurtbauer.org/demos/data-sync.html)
- [Support chat](https://kurtbauer.org/projects/salesforce-embedded-chat) · I kept a blank chat form from covering a conversation that reopened after a refresh.
- [Salesforce Knowledge](https://kurtbauer.org/projects/salesforce-knowledge) · I traced four missing article suggestions to a row limit. The fifth page wasn’t in the spreadsheet.
- [Second Reader](https://github.com/krtb/second-reader) · Will a checklist help an AI code reviewer catch more bugs? So far, my script estimates the cost of a single call to Claude.
