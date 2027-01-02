# Kurt Bauer

**Senior Customer Engineer at Pendo** · Brooklyn, NY

[🇺🇸 English](https://kurtbauer.org/en) · [🇵🇪 Español](https://kurtbauer.org/es) · [🇩🇪 Deutsch](https://kurtbauer.org/de)

[Portfolio](https://kurtbauer.org) · [Resume](https://kurtbauer.org/resume) · [LinkedIn](https://www.linkedin.com/in/kurt-bauer)

I started in Professional Services at Pendo, building JavaScript integrations for support chat and knowledge bases. I also worked on the Vue.js interface and Express API our team used to migrate content between subscriptions.

Today I work on [Pendo Predict](https://kurtbauer.org/projects/predict-model-delivery). Two colleagues wrote the Python tools that generate SQL for our models. I added a SQL catalog generator and regression tests.

Changing `> 30` to `>= 30` brings day 30 into the results. Both queries run. My tests flag the difference so we can check which rule matches the customer’s definition of churn.

## [Agent Outcome Harness](https://github.com/krtb/agent-outcome-harness)

**A customer asks for one replacement. When can an AI agent safely confirm it?**

I designed a Python and SQLite experiment that replays nine simulated cases. AI assistants drafted much of the Python.

In one case, the carrier accepted a second shipment between the first check and the reply. A final check caught the duplicate in time to change the answer. Across the nine cases, false confirmations fell from one to zero.

[See the shipment diagram](https://kurtbauer.org/projects#agent-outcome-harness) · [Run the demo locally](https://github.com/krtb/agent-outcome-harness#run-the-demo) · [Read the scorecard](https://github.com/krtb/agent-outcome-harness/blob/main/SCORECARD.md)

## [Report Integrity Toolkit](https://github.com/krtb/report-integrity-toolkit)

**Two reports show 1,200 active users. Do they include the same people?**

In Cohort Diff, swapping one user keeps the total unchanged. Comparing IDs reveals who appears on only one list. The toolkit also checks six SQL changes and traces scores from calculation to display across nine fictional accounts.

[Run Cohort Diff](https://github.com/krtb/report-integrity-toolkit#cohort-diff) · [Trace a score](https://github.com/krtb/report-integrity-toolkit#why-does-a-score-look-old)

## More work

- [Data Sync](https://kurtbauer.org/projects/data-sync) · A click from Tuesday arrives on Thursday. [Load the same export twice](https://kurtbauer.org/demos/data-sync.html) and check the totals.
- [Support chat](https://kurtbauer.org/projects/salesforce-embedded-chat) · [Send a sample message](https://kurtbauer.org/demos/chat.html), then refresh the page. Can you pick up where you left off?
- [Knowledge base integration](https://kurtbauer.org/projects/salesforce-knowledge) · [Search for “manifest”](https://kurtbauer.org/demos/knowledge.html), follow a related article and see what happens when you go back.
