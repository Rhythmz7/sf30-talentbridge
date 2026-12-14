# TalentBridge — Salesforce Recruitment CRM (`sf30-talentbridge`)

![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Edition](https://img.shields.io/badge/Org-Developer%20Edition-1798C1?style=flat-square)
![Progress](https://img.shields.io/badge/Progress-Day%201%2F30-2EA44F?style=flat-square)
![Challenge](https://img.shields.io/badge/Challenge-PermiesIntelli%20SF30-0B5CAB?style=flat-square)

30-day hands-on Salesforce recruitment application build for **TalentBridge**, a Hyderabad-based IT staffing agency transitioning from spreadsheet tracking to a structured Salesforce CRM.

### Org Environment Snapshot
| Configuration | Details |
| :--- | :--- |
| **Organization Name** | `TALENTBRIDGE` (`Developer Edition`) |
| **Admin Username** | `prathamz.talentbridge@sf30.dev` |
| **Time Zone & Locale** | `(GMT+05:30) India Standard Time (Asia/Kolkata)` · `English (India)` |
| **Storage Capacity** | `5.0 MB` Data Storage (`68 KB` used) · `20.0 MB` File Storage (`0 B` used) |

---

## Day 1/30 — Meet Your Client: TalentBridge

### Objective
Provision a dedicated Salesforce Developer Edition org and configure its baseline settings, client records, and storage governance for TalentBridge.

### Tasks Completed
- **Org Provisioning & User Setup:** Signed up for a free Salesforce Developer Edition org under **TALENTBRIDGE**, customized the System Administrator username (`prathamz.talentbridge@sf30.dev`), and set locale/time zone to `(GMT+05:30) India Standard Time (Asia/Kolkata)` (selecting Kolkata over Colombo).
- **Workspace & Schema Exploration:** Navigated to the **Sales** app via App Launcher, verified org metadata in **Setup → Company Information**, and inspected the standard `Account` object in **Object Manager**.
- **Client Seed Data:** Created TalentBridge's first two hiring client companies as `Account` records:

| Client Account Name | Phone | Website |
| :--- | :--- | :--- |
| **Nimbus Software** | `+91 40 4852 1100` | `https://www.nimbussoftware.com` |
| **Orbit Fintech** | `+91 40 4852 2200` | `https://www.orbitfintech.com` |

### What I Learned
Mapping B2B hiring companies onto Salesforce's standard `Account` object provides native contact tracking, activity timelines, and reporting out of the box—creating a clean relational base before introducing custom recruitment objects.

### Bonus Challenge — Storage Governance
- **Menu Path:** `Setup → Quick Find → Storage Usage`
- **Limits Verified:** `5.0 MB` Data Storage (`1%` / `68 KB` used) and `20.0 MB` File Storage (`0%` / `0 B` used).
- **Business Impact:** A recruitment agency manages high volumes of structured records (candidates, job openings, applications) that consume Data Storage alongside unstructured resume/CV attachments that consume File Storage—making proactive storage tracking essential.

### Next
Day 2 — Build custom recruitment objects and job opening tracking for TalentBridge.

### LinkedIn Proof
- [View Day 1 LinkedIn Post](<PASTE_YOUR_LINKEDIN_POST_URL_HERE>)

**Day 1 Challenge Completed.**

---
