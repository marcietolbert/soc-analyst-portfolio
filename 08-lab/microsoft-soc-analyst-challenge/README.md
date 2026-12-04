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

## Screenshots and Dashboards

## Phishing Simulations

## Reports and Reflections

## Results So Far

- **What I can do now:** Adapt a sample KQL query to the tables and fields
  available in my Sentinel workspace.
- **Most impactful lesson so far:** Checking the available data gave me
  a concrete way to troubleshoot a query that wouldn't run.
- **What I want to improve:** Validating query results against raw events
  and explaining what those results mean for an investigation.
