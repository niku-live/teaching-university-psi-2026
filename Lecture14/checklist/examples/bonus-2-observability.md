# Bonus 2: an observability tool with meaningful dashboards and alerts

[← Checklist](../checklist.qmd) · [Index](README.md)

> ⚠️ Bonus points only count when **all** the normal requirements are met. This bonus builds on [requirement 8](08-metrics-and-monitoring.md): the metrics have to exist first.

## What it means

Up to **0.2** (all bonus points together are capped at 0.5).

Requirement 8 makes the app **report** metrics. This bonus is about someone **watching** them:

- The metrics go to an observability tool: Prometheus + Grafana (the setup in [theory lecture 13](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd)), Grafana Cloud, Azure Monitor / Application Insights, or similar.
- A **dashboard** answers real questions at a glance.
- At least one **alert** fires when something that matters goes wrong - and you can show it firing.
- 👥 **Every** team member can read the dashboard and explain each panel and alert.

## ✅ Good

**A dashboard with panels that answer questions**

| Panel | Question it answers | Based on |
|-------|---------------------|----------|
| Requests per second | Is anyone using it right now? | `http_server_request_duration_seconds_count` |
| p95 request duration | Is it slow for users? | the request duration histogram |
| 5xx error rate | Is it failing? | request count filtered by status code |
| Ready / not ready | Can it reach the database? | the readiness check |
| Sessions joined per hour | Is the main feature used? | your custom metric |

**An alert that means something**: "5xx responses are more than 5% of requests for 5 minutes", or "the readiness check has failed for 2 minutes". Show it at the presentation: stop the database container, wait, and show the alert.

**The setup is in the repository**: a `docker-compose.monitoring.yml` with Prometheus and Grafana, the Prometheus scrape configuration, and the dashboard exported as JSON (Grafana can load dashboards from files), so anyone in the team can start the same thing.

## ❌ Bad

- The default dashboard that came with the tool, with nothing about your app on it.
- 30 panels of runtime internals and none about your users.
- An alert on "CPU > 1%" that fires all the time, so everyone ignores it.
- The dashboard only exists in one member's Grafana account, and nobody else can open it.

## Questions you may be asked

- What does this panel show? Is the current value good or bad?
- When does your alert fire? Make it fire.
- Where would the alert go in a real team (email, Teams, on-call)?
- Why a histogram for the duration, not an average?

## Further reading

- [Theory lecture 13: Monitoring](https://github.com/smagurauskas/software-engineering/blob/main/13-monitoring.qmd) - the full Grafana, Prometheus and Loki example with `docker-compose.monitoring.yml`.
- [Grafana alerting](https://grafana.com/docs/grafana/latest/alerting/) (Grafana docs)
