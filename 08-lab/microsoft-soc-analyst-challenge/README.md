# MyDFIR 30-Day Microsoft SOC Analyst Challenge

**Status:** In progress

## Project Overview

- **Challenge:** A hands-on training project focused on Microsoft SOC workflows.
- **Tools used so far:** Microsoft Sentinel and Kusto Query Language (KQL).
- **Skills practiced:** Finding available log tables, checking field names,
  and adapting a query to the training data.
- **Work completed so far:** Ran a revised query to summarize failed logons
  in the training environment.

## KQL Queries

### Adapting a Failed-Logon Query

- **Task:** Summarize failed logons by account using the available training data.
- **Steps:** Checked the available tables and fields, revised the sample query,
  and ran it in Microsoft Sentinel.
- **What I learned:** A query can fail when its table or field names differ
  from the schema in the workspace.
- **What I would do in a SOC:** Check the workspace schema and spot-check
  raw events before relying on the query's counts for a triage decision.

## Email Security Policies

### Day 12 — Safe Links Policy

- **What I configured** — I configured a Safe Links policy with click tracking enabled and blocked
users from continuing to URLs identified as malicious. Click tracking
gives analysts click activity to review during an investigation.

- **Why it matters** — Click tracking matters because it provides visibility into user interactions
with potentially malicious URLs, allowing security teams to assess exposure, determine the scope of
an incident, and prioritize response actions.

![Day 12 Safe Links policy configuration](screenshots/day-12-safe-links-policy.png)

*Safe Links policy with click tracking enabled and click-through to malicious URLs disabled.*

![Day 12 Safe Links policy configuration](screenshots/day-12-safe-links-policy2.png)

*Safe Links policy with click tracking enabled and click-through to malicious URLs disabled continued.*

### Day 13 — Anti-Phishing Policy

- **What I configured** — I enabled spoof protection and added a test user to impersonation
protection. Spoof protection helps detect messages that forge a sender
identity. User impersonation protection helps identify messages that
imitate a protected person, such as someone whose name is used to make
a phishing email look trustworthy.

- **Why it matters** — Enabling an anti-phishing policy helps protect users and organizations
against common attacker tactics used to gain initial access to an environment, such as spoofing
and impersonation. While not foolproof, it provides safeguards such as displaying safety tips
that encourage users to exercise caution, quarantining potentially malicious emails before they
reach users' inboxes, and providing security teams with visibility into potential phishing activity.
These protections help reduce the likelihood of credential compromise and unauthorized access to
organizational resources.

![Day 13 Anti-Phishing policy configuration](screenshots/day-13-anti-phishing-policy.png)

*Anti-phishing policy with spoof protection enabled and one test user listed for impersonation protection.*

![Day 13 Anti-Phishing policy configuration](screenshots/day-13-anti-phishing-policy2.png)

*Anti-phishing policy with spoof protection enabled and one test user listed for impersonation protection continued.*

## Phishing Simulations

## Reports and Reflections

## Results So Far

- **What I can do now:** Adapt a sample KQL query to the tables and fields
  available in my Sentinel workspace.
- **Most impactful lesson so far:** Checking the available data gave me
  a concrete way to troubleshoot a query that wouldn't run.
- **What I want to improve:** Validating query results against raw events
  and explaining what those results mean for an investigation.
