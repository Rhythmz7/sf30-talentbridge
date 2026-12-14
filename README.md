# TalentBridge — Salesforce Recruitment CRM (`sf30-talentbridge`)

![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Org Edition](https://img.shields.io/badge/Org-Developer%20Edition-1798C1?style=flat-square)
![Progress](https://img.shields.io/badge/Progress-Day%201%20%2F%2030-2EA44F?style=flat-square)
![Challenge](https://img.shields.io/badge/Challenge-PermiesIntelli%20SF30-0B5CAB?style=flat-square)

> **End-to-End Salesforce Recruitment Application** built over 30 days for **TalentBridge**, a Hyderabad-based IT staffing agency transitioning from manual spreadsheet tracking to a scalable cloud CRM.

---

## Business Context & Objective

TalentBridge connects IT talent with hiring client companies. Over this **30-day build**, this repository documents the complete transformation from disconnected spreadsheets into a structured Salesforce application covering:
- **Core Data Model:** Mapping hiring clients (`Account`) alongside custom recruitment objects (`Job_Opening__c`, `Candidate__c`, `Application__c`).
- **Process Automation & Security:** Validation rules, Flows, approval processes, and role-based access controls.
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
| **01** | **Meet Your Client: TalentBridge** | Org Provisioning, IST Locale Setup, Standard `Account` Seed Data & Storage Audit | Completed |
| **02** | **Job Openings** | Custom Object Design (`Job_Opening__c`) & Recruitment Schema | Upcoming |

---

## Daily Engineering Log

## Day 1/30 — Meet Your Client: TalentBridge

### Tasks Completed
- Provisioned a dedicated Salesforce Developer Edition org (`TALENTBRIDGE`).
- Configured user locale and time zone to `(GMT+05:30) India Standard Time (Asia/Kolkata)`.
- Explored the **Sales** application, **Company Information** (verified `Developer Edition`), and the standard `Account` object in **Object Manager**.
- Created TalentBridge's first two client `Account` records (with phone numbers and websites):
  - **Nimbus Software**
  - **Orbit Fintech**
- Audited baseline data and file storage limits in **Setup → Storage Usage**.

### What I Learned
Standard `Account` objects map directly to B2B hiring client companies in a recruitment CRM, preserving native Salesforce relationships, activity timelines, and reporting before introducing custom objects.

### Bonus Challenge
Checked **Setup → Storage Usage** (`5.0 MB` Data Storage / `20.0 MB` File Storage). Monitoring storage is critical for a staffing agency because candidate profiles, job openings, and applications consume Data Storage, while uploaded resumes/CVs rapidly consume File Storage.

### Next
Day 2 — Create custom `Job_Opening__c` object and build the job requisition schema for TalentBridge.

**Day 1 Challenge Completed.**

---

## Repository Structure (Evolving)

```text
sf30-talentbridge/
├── README.md                  # Architecture overview, progress tracker & daily engineering log
└── force-app/                 # Apex classes, Triggers, LWC & metadata (added from Week 4)
