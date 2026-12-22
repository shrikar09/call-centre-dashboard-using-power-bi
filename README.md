# Call Centre Dashboard using Power BI

**[Open live demo · Contact Centre Capacity Planner](https://contact-centre-capacity-planner.vercel.app/)**

Change call volume, handling time, occupancy and shrinkage to estimate staffing for one interval.

## Project overview

A business intelligence portfolio project originally uploaded in December 2023, focused on call centre operations, customer satisfaction and agent performance. The supplied PwC Forage Power BI Task 2 report and dataset provide a closely related reference for the analytical scope described below.

## Reporting and planning workflow

```mermaid
flowchart TD
  A["Call Center Data worksheet"] --> B["Power BI dashboard"]
  B --> C["Demand, service and satisfaction metrics"]
  D["Illustrative workload assumptions"] --> E["Capacity planner staffing estimate"]
```

The dashboard summarises historical performance. The separate planner estimates staffing from assumptions entered by the viewer.

## Interactive staffing demo

[View the capacity planner source](docs/index.html), or download and open the file in a browser. Adjust offered calls, handling time, occupancy and shrinkage to estimate staffing for a single interval. Scenario inputs are illustrative and the estimate is workload-based.

### Check the standard interval

Select **Standard interval** to reproduce the estimate. In 30 minutes, 120 offered calls at 300 seconds per call create 600 agent-minutes of work. At 85% occupancy, each available agent can handle 25.5 minutes of that workload, so the planner rounds up to **24 available agents**. Allowing for 20% shrinkage means scheduling **30 agents**.

Use this as a workload-based staffing floor. The calculation does not estimate wait times or the percentage of calls answered within a service target.

## Business objectives

- Monitor customer demand and call handling performance.
- Understand answered and missed calls and issue resolution.
- Compare agent workloads, response times and customer satisfaction.
- Identify patterns in call topics and demand throughout the day to inform operational decisions.

## Reference dataset

The supplied Call Center Data worksheet contains call identifiers, agents, dates, times, topics, answered status, resolution status, speed of answer in seconds, average talk duration and satisfaction ratings.

## Dashboard design (supplied reference)

| Reporting area | Visual approach |
| --- | --- |
| Operational overview | KPI cards for total calls, agents, answered calls, resolved issues, answer speed and call duration |
| Customer experience | Customer satisfaction gauge |
| Call distribution | Pie chart for answered status and column charts by topic and agent |
| Demand patterns | Line chart showing calls by time |
| Agent performance | Comparison table covering call counts, answered calls, resolved issues, duration, satisfaction and answer percentage |
| Interactive analysis | Agent, month and day slicers |

## Business applications

This reporting approach supports management information (MI), workforce planning, service monitoring and customer experience analysis. Managers can investigate demand patterns and compare operational indicators across agents and call topics before making staffing or service improvement decisions.

## Tools and viewing instructions

- Microsoft Power BI Desktop
- Excel (reference dataset format)
- [`call centre.pbix`](call%20centre.pbix): original report in this repository

Download the PBIX file and open it in Power BI Desktop on Windows. Explore the report pages, filters, data model and measures. Check data source settings before refreshing, as original source paths may not be available locally.

## Attribution and limitations

The documentation draws on a user-supplied PwC Forage Power BI Task 2 reference archive. The reference PBIX layout and Excel column headings were inspected; the original repository PBIX was not independently opened or verified to contain identical visuals or measures. The reference archive is not included in this repository. KPI aggregation definitions and numerical results have not been validated. No measured business improvements are claimed.

Original report preserved; README updated with AI assistance in December 2026.

## Deploy on Vercel

Import this GitHub repository into Vercel and deploy from the repository root. The checked-in configuration serves the static app from `docs/`. No environment variables are required.
