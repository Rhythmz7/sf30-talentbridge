# TalentBridge — Salesforce Recruitment CRM (`sf30-talentbridge`)

![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Org Edition](https://img.shields.io/badge/Org-Developer%20Edition-1798C1?style=flat-square)
![Progress](https://img.shields.io/badge/Progress-Day%201%20%2F%2030-2EA44F?style=flat-square)
![Challenge](https://img.shields.io/badge/Challenge-PermiesIntelli%20SF30-0B5CAB?style=flat-square)

> **End-to-End Salesforce Recruitment Application** built over 30 days for **TalentBridge**, a Hyderabad-based IT staffing agency transitioning from manual spreadsheet tracking to a scalable cloud CRM.

---

## Business Context & Objective

TalentBridge connects IT talent with hiring client companies. Previously, client accounts, job openings, candidate pipelines, and interview feedback were tracked across disconnected spreadsheets—causing duplicate entries, delayed follow-ups, and zero pipeline visibility.

Over this **30-day build**, this repository documents the complete transformation into a structured Salesforce application covering:
- **Core Data Model:** Mapping hiring clients (`Account`) alongside custom recruitment objects (`Job_Opening__c`, `Candidate__c`, `Application__c`).
- **Process Automation & Security:** Validation rules, Flows, approval workflows, and role-based access controls.
- **Analytics & Custom Code (Week 4+):** Recruiter dashboards, Apex Triggers, asynchronous processing, and Lightning Web Components (LWC).

---

## Org & Environment Specifications

| Parameter | Configuration |
| :--- | :--- |
| **Organization Name** | `TALENTBRIDGE` |
| **Environment** | Salesforce Developer Edition |
| **Time Zone** | `(GMT+05:30) India Standard Time (Asia/Kolkata)` |
| **Locale & Language** | `English (India)` / `English` |
| **Data Storage Limit** | `5.0 MB` (`68 KB` used on Day 1) |
| **File Storage Limit** | `20.0 MB` (`0 B` used on Day 1) |
| **Seed Client Accounts** | **Nimbus Software**, **Orbit Fintech** |

---

## 30-Day Build Tracker

| Day | Module / Milestone | Focus Area | Status |
| :---: | :--- | :--- | :---: |
| **01** | **Meet Your Client: TalentBridge** | Org Provisioning, Locale/IST Setup, Standard `Account` Seed Data & Storage Audit | Completed |
| **02** | **Job Openings** | Custom Object Design & Recruitment Schema | Upcoming |

*(Updated daily with configuration notes, architecture decisions, and Week 4+ Apex/LWC source code.)*

---

## Daily Engineering Log

### Day 01 — Meet Your Client: TalentBridge
- **What I Built & Configured:**
  - Provisioned a dedicated Salesforce Developer Edition org (`TALENTBRIDGE`) and configured user locale and time zone to `(GMT+05:30) India Standard Time (Asia/Kolkata)`.
  - Audited org metadata via **Company Information** and inspected the standard `Account` object schema in **Object Manager**.
  - Created TalentBridge's first two B2B hiring client records in the **Sales** workspace: **Nimbus Software** and **Orbit Fintech** (complete with contact numbers and websites).
- **Key Takeaway:**
  - Leveraging standard objects (`Account`) for client companies before introducing custom recruitment objects preserves native Salesforce relationships, reporting, and activity tracking.
- **Bonus Challenge — Storage Governance (`Setup → Storage Usage`):**
  - Verified baseline limits of **5.0 MB Data Storage** and **20.0 MB File Storage**. For a staffing agency, proactive storage governance is critical because candidate records, job requisitions, and application logs consume Data Storage (~2 KB per record), while uploaded resumes/CVs rapidly consume File Storage.

---

## Repository Structure (Evolving)

```text
sf30-talentbridge/
├── README.md                  # Architecture overview, progress tracker & daily engineering log
└── force-app/                 # Apex classes, Triggers, LWC & metadata (added from Week 4)
