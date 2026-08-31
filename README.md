<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/7a7992d0-431a-47f9-aeba-cf7dcdf3e266" />

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-1a1a2e?style=flat-square)
![ITIL 4](https://img.shields.io/badge/Framework-ITIL%204-2a628f?style=flat-square)
![Status](https://img.shields.io/badge/Status-Done-brightgreen?style=flat-square)
![Cost](https://img.shields.io/badge/Cost-%240-success?style=flat-square)



# ServiceNow-Lab-4
Here is a hands-on IT Service Management lab built on a ServiceNow Personal Developer Instance, covering the full incident lifecycle, self-service catalogue design, change approval workflows, and operational reporting — This simulates the core daily workflow of any IT support, sysadmin, or ITSM administrator role.

## What is this, Labs Purpose? 

This lab recreates and simulates workflow using ServiceNow in a production enviroment from beginning to end. It covers creating and resolving an incident, developing a self-service request form, submitting a change for management approval, and analyzing the resulting data through reporting. Together, these activities demonstrate the same continuous process used to manage IT services in a real-world enterprise environment.


---

## Skills Demonstrated

| Area | What Was Practiced |
|---|---|
| Incident Management | Logging, prioritizing, assigning, working, and closing a ticket with full documentation |
| Service Catalogue Design | Building a self-service request form with mandatory/optional variables |
| Change Management | Drafting a standard change, risk/impact assessment, test & backout planning, approval routing |
| ITSM Reporting | Building bar-chart reports grouped by priority, team, and an agent for operational visibility |
| ITIL 4 Foundation Concepts | Applying Incident, Problem, Change, Service Request, SLA, CMDB definitions in a live system |

**Certification alignment:** CompTIA A+, CompTIA Network+, ITIL 4 Foundation

---

## Environment

- **Platform:** ServiceNow Personal Developer Instance (free tier, no credit card)
- **Release:** Australia
- **Cost:** $0


---

## Architecture

The diagram below shows the process architecture this lab implements — how a request enters the system, gets triaged, is either resolved directly or routed through change approval, and finally feeds into reporting and the CMDB.

<img width="1360" height="1088" alt="architecture-diagram service now" src="https://github.com/user-attachments/assets/d8d67394-cafc-4246-95f4-0015f45a8c00" />

- **Blue** — intake points (incident and self-service catalogue)
- **Teal** — service desk triage and direct resolution
- **Coral** — change management path (risk assessment through to approval)
- **Gray** — terminal states (closed incident, scheduled change)
- **Purple** — reporting and the CMDB, fed by every path above

---

## Walkthrough

### 1. Incident Management
Logged a P3 incident for a simulated Outlook connectivity issue, assigned it to myself, documented internal troubleshooting via work notes, and closed it with a resolution note describing the fix (corrupted OST file, profile rebuild).

**Why it matters:** Work notes and resolution notes serve different audiences — work notes are the internal technician trail, resolution notes are the searchable record used if the same fault recurs. Getting this distinction right is basic ITSM hygiene.

### 2. Service Catalogue Item
Built a "New Laptop Request" catalogue item with mandatory variables (Requester Name, Business Justification, Required By Date) and an optional model preference dropdown, then previewed it as an end user would see it.

### Service Catalog Created for New Laptop Request 



