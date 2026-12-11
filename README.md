# Enterprise Patch Management Orchestrator

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=flat-square&logo=microsoftteams&logoColor=white) ![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white) ![CMMC Level 2](https://img.shields.io/badge/CMMC%20Level%202-2E3440?style=flat-square)

A single Power Automate orchestration that tells **OS patching (week 3)** apart from **software patching (week 4)**, sends targeted Teams notifications and writes an audit log to SharePoint automatically. It addresses CMMC Level 2 requirements for documented system maintenance and accountability.

## Context

I built this as a senior systems administrator at a defense-contracting consultancy, to bring internal IT operations in line with CMMC Level 2 (NIST SP 800-171).

**The problem:** scattered manual reminders caused alert fatigue, inconsistent patching windows and no documented evidence for audits.

**The solution:** one auditable workflow that runs both OS and software patching cycles.

## How it works

```mermaid
flowchart LR
    A[Scheduled trigger] --> B{Which week<br/>of the month?}
    B -->|Week 3| C[OS patch notice<br/>Teams]
    B -->|Week 4| D[Software patch notice<br/>Teams]
    B -->|Other| E[No action]
    C --> L[(Patch ledger<br/>SharePoint)]
    D --> L
```

## Technical highlights

- **Single-flow logic:** a *Switch*-based design replaces several standalone triggers
- **Dynamic maintenance windows:** expressions work out the 3rd and 4th weeks of each month automatically
- **Compliance audit logging:** each run logs the timestamp, administrator and patch type to a SharePoint ledger for auditors
- **Time-zone accuracy:** UTC is converted to Pacific Time so log entries match local operations

> All environment-specific values (site URLs, SOP links, team and channel IDs) are left out of this write-up on purpose.

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
