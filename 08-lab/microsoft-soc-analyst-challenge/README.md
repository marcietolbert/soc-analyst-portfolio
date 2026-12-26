# MyDFIR 30-Day Microsoft SOC Analyst Challenge

**Status:** In progress

## Project Overview

- **Challenge:** A hands-on training project focused on Microsoft SOC workflows.
- **Tools used so far:** Microsoft Sentinel and Kusto Query Language (KQL).
- **Skills practiced:** Finding available log tables, checking field names,
  and adapting a query to the training data.
- **Work completed so far:** Ran a revised query to summarize failed logons
  in the training environment.

## Email Security and Phishing Protection

### Day 12 — Safe Links Policy

**What I configured**

- I configured a Safe Links policy with click tracking enabled and blocked
users from continuing to URLs identified as malicious. Click tracking
gives analysts click activity to review during an investigation.

**Why it matters** 

- Click tracking matters because it provides visibility into user interactions
with potentially malicious URLs, allowing security teams to assess exposure, determine the scope of
an incident, and prioritize response actions.

![Day 12 Safe Links policy configuration](screenshots/day-12-safe-links-policy.png)

*Safe Links policy with click tracking enabled and click-through to malicious URLs disabled.*

![Day 12 Safe Links policy configuration](screenshots/day-12-safe-links-policy2.png)

*Safe Links policy with click tracking enabled and click-through to malicious URLs disabled continued.*

### Day 13 — Anti-Phishing Policy

**What I configured**

- I enabled spoof protection and added a test user to impersonation
protection. Spoof protection helps detect messages that forge a sender
identity. User impersonation protection helps identify messages that
imitate a protected person, such as someone whose name is used to make
a phishing email look trustworthy.

**Why it matters** 

- Enabling an anti-phishing policy helps protect users and organizations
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

### Day 15 – Phishing Simulation and Advanced Hunting

**Activities completed**

- Conducted a controlled phishing simulation using Microsoft
  Defender for Office 365.
- Used KQL in Advanced Hunting to validate delivery of the
  simulated phishing email to the targeted user.
- Reviewed the simulation report to assess user interaction
  and identify simulated user compromise

**Evidence:** 

![Phishing Email](screenshots/day-15-phishing-email.png)

*Simulated phishing email delivered to the targeted user's inbox.*

![Advanced Hunting](screenshots/day-15-advanced-hunting.png)

*KQL query results confirming email delivery.*

![User Compromise](screenshots/day-15-user-compromise.png)

*User-level results showing simulated compromise.*

![Simulation Results](screenshots/day-15-simulation-results.png)

*Microsoft Defender report summarizing the simulation outcome.*

### Day 16 – Phishing Investigation and Incident Response

## Endpoint Security and Monitoring

### Day 17 – Endpoint Onboarding

- Onboarded a test virtual machine to Microsoft Defender for
  Endpoint using the local script deployment method.
- Verified successful onboarding through the Defender device
  inventory.

**Evidence:**

![Endpoint Onboarding](screenshots/day-17-endpoint-onboarding.png)

*Microsoft Defender device inventory showing the successfully
onboarded test virtual machine.*

### Day 18 – Endpoint Timeline and Process Analysis

- Explored endpoint telemetry using the device Timeline in
  Microsoft Defender for Endpoint.
- Examined two process creation events, researching executable
  functionality and parent-child process relationships to
  interpret observed endpoint activity.

  **Device Timeline Overview**

![Device Timeline](screenshots/day-18-device-timeline.png)

*Microsoft Defender for Endpoint device Timeline displaying
recorded endpoint activity on the onboarded virtual machine.*

**Event 1 – Certificate Verification**

`svchost.exe` created process `appidcertstorecheck.exe`.

Research indicates that this activity is associated with
certificate verification supporting Windows Application
Identity and AppLocker functionality.

![Certificate Verification](screenshots/day-18-appidcertstorecheck.png)

*Process creation event showing svchost.exe launching
appidcertstorecheck.exe.*

**Event 2 – Windows Console Host**

`bfetoolwin8.exe` created process `conhost.exe`.

Research suggests that bfetoolwin8.exe is associated with the
Microsoft Azure VM Agent, while conhost.exe provides console
functionality for command-line applications. This activity
may be related to routine VM management operations.

![Console Host Process](screenshots/day-18-conhost-process.png)

*Process creation event showing bfetoolwin8.exe launching
conhost.exe.*

### Day 19 – Attack Surface Reduction (ASR) Policy

- Explored endpoint security capabilities within Microsoft Intune.
- Reviewed available Attack Surface Reduction profiles and
  configuration options.
- Created an ASR policy and assigned it to the designated test VM.

**Policy Overview**

Attack Surface Reduction (ASR) policies help reduce endpoint
exposure to common attack techniques by restricting potentially
dangerous application and process behaviors. These controls can
help mitigate threats involving malicious scripts, Office
applications, credential theft, and unauthorized process execution,
depending on the rules configured.

**Evidence:**

![ASR Policy](screenshots/day-19-asr-policy.png)

*Attack Surface Reduction policy created in Microsoft Intune
and assigned to the test virtual machine.*

## Phishing Simulations

## Reports and Reflections

## Results So Far

- **What I can do now:** Adapt a sample KQL query to the tables and fields
  available in my Sentinel workspace.
- **Most impactful lesson so far:** Checking the available data gave me
  a concrete way to troubleshoot a query that wouldn't run.
- **What I want to improve:** Validating query results against raw events
  and explaining what those results mean for an investigation.
