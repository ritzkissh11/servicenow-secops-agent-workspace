# SecOps agent workspace

An interactive prototype of a security incident response workspace, built around an AI agent called Otto. Analysts triage alerts, escalate them into incidents and take each incident from Draft to Closed. Otto proposes the work, and the analyst approves it.

![Incident page with Otto's plan on the right](docs/incident.png)

## Run it

Download or clone the repository and open `index.html` in a browser. There is nothing to install or build.

## Workflow

```mermaid
flowchart LR
  A[Alert list] -->|Select and summarize| B[Otto groups connected alerts]
  A -->|Open| C[Alert details]
  B -->|Approve| D[Security incident]
  C -->|Approve and escalate| D
  I[Incident list] -->|Hover the info icon| P[Incident preview]
  I -->|Open| D
  P -->|Open incident| D
  D --> E[Otto proposes a plan]
  E -->|Analyst approves| F[Otto runs the actions]
  F -->|Next stage| E
  F --> G[Closed]
```

Every incident moves through seven stages: Draft, Analysis, Contain, Eradicate, Recover, Review and Closed. At each stage:

1. Otto proposes actions. Nothing runs until the analyst approves.
2. The analyst can leave actions out before approving.
3. While Otto works, the analyst can pause it or undo a finished action.
4. Messages to users wait for the analyst to send, edit or skip them.

## Screens

| Screen | What you can do |
|---|---|
| Dashboard | See urgent and overdue work, and open incidents |
| Alert triage | Filter, search, sort, select several alerts, escalate, change the verdict or close |
| Alert details | Use the section menu: overview, AI investigation, related alerts, observables, CIs, users and SLA tasks |
| Security incidents | Opens on **My Incidents: Critical**. Switch views in the side menu, then search, sort, select or create incidents. Assign unassigned incidents to yourself |
| Incident preview | Hover the info icon before the checkbox to see details, observables and activity without leaving the list. Edit fields, post a comment or open the incident |
| Incident details | Use the tabs: details, investigation, response tasks, related records, reports, review, threat intelligence, relationship graph and MITRE mapping |
| Otto | Work with it on the right, or expand it to a large window |

![Incident preview open over the incident list](docs/preview.png)

![Alert triage with three alerts selected](docs/alerts.png)

![Otto in the expanded view](docs/otto-expanded.png)

## Try this

1. In Alert triage, tick `ALRT10011000`, `ALRT10010997` and `ALRT10010993`, then choose **Summarize**.
2. Open `ALRT10010947` and choose **Approve and escalate**.
3. In Security incidents, hover the info icon beside `SIR0200126` to preview it, then choose **Open incident**.
4. Choose **Approve and start analysis**, and approve each stage until it closes.

## Good to know

- All data is sample data. Nothing is sent, and nothing leaves the page.
- Otto's answers are scripted. No AI model is connected.
- Reloading the page restarts the demo.
- The green dot is a logo placeholder. Select it to add a logo, which is saved in your browser only.
- The Hanken Grotesk font loads from Google Fonts. Offline, the page uses a system font.
- This is a design concept. It is not an official ServiceNow product.
