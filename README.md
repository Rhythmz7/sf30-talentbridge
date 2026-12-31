# TalentBridge — Salesforce Recruitment CRM (`sf30-talentbridge`)

![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=flat-square)
![Edition](https://img.shields.io/badge/Org-Developer%20Edition-1798C1?style=flat-square)
![Progress](https://img.shields.io/badge/Progress-Day%2020%2F30-2EA44F?style=flat-square)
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

### What I Built
- **Org Provisioning & User Setup:** Signed up for a free Salesforce Developer Edition org under **TALENTBRIDGE**, customized the System Administrator username (`prathamz.talentbridge@sf30.dev`), and set locale/time zone to `(GMT+05:30) India Standard Time (Asia/Kolkata)` (selecting Kolkata over Colombo).
- **Workspace & Schema Exploration:** Navigated to the **Sales** app via App Launcher, verified org metadata in **Setup → Company Information**, and inspected the standard `Account` object in **Object Manager**.
- **Client Seed Data:** Created TalentBridge's first two hiring client companies as `Account` records:

| Client Account Name | Phone | Website |
| :--- | :--- | :--- |
| **Nimbus Software** | `+91 40 4852 1100` | `https://www.nimbussoftware.com` |
| **Orbit Fintech** | `+91 40 4852 2200` | `https://www.orbitfintech.com` |

### Bonus Challenge — Storage Governance
- **Menu Path:** `Setup → Quick Find → Storage Usage`
- **Limits Verified:** `5.0 MB` Data Storage (`1%` / `68 KB` used) and `20.0 MB` File Storage (`0%` / `0 B` used).
- **Business Impact:** A recruitment agency manages high volumes of structured records (candidates, job openings, applications) that consume Data Storage alongside unstructured resume/CV attachments that consume File Storage—making proactive storage tracking essential.

### What I Learned
Mapping B2B hiring companies onto Salesforce's standard `Account` object provides native contact tracking, activity timelines, and reporting out of the box—creating a clean relational base before introducing custom recruitment objects.

### Next
Ready for Day 2 🚀

### LinkedIn Proof
- [View Day 1 LinkedIn Post](https://lnkd.in/p/dTCeZr_T)

**Day 1/30 Challenge Completed.**

---

## Day 2/30 — Job Openings (Custom Object & Data Modeling)

### Objective
Replace scattered email tracking by building a centralized custom `Job Opening` object in Salesforce to capture role titles, hiring clients, minimum experience requirements, and opening statuses.

### What I Built
- **Custom Object:** `Job Opening` (`Job_Opening__c`) with `Job Title` (`Text`) as the Record Name, custom tab, and **Reports**, **Activities**, and **Search** enabled.
- **Custom Fields:**
  - `Client` (`Client__c`) — Lookup Relationship to `Account`
  - `Status` (`Status__c`) — Picklist (`Open` [Default], `On Hold`, `Closed`)
  - `Min Experience` (`Min_Experience__c`) — Number (`2` digits, `1` decimal place)
- **Job Opening Seed Data:** Added three job opening records linked to TalentBridge's client accounts:

| Job Title | Client | Status | Min Experience |
| :--- | :--- | :--- | :--- |
| **Salesforce Developer** | Nimbus Software | `Open` | `2.0` years |
| **QA Engineer** | Orbit Fintech | `Open` | `1.0` year |
| **Java Lead** | Nimbus Software | `Closed` | `6.0` years |

- **List View & Related List:** Created the **`Open Jobs`** list view filtered by `Status equals Open` (displaying `Job Title`, `Client`, and `Min Experience`), and verified the **`Job Openings`** related list on the `Nimbus Software` Account record page.

### Bonus Challenge — Field Label vs. API Name
- **UI vs. System:** A field’s **Label** is the human-readable display name shown on page layouts, list views, and reports (e.g., `Min Experience`), whereas its **API Name** is the unique backend identifier used in formulas, Flows, SOQL, and Apex (e.g., `Min_Experience__c`).

### What I Learned
Create a custom object whenever the business needs to track a distinct entity (such as a Job Opening) that standard Salesforce objects cannot represent cleanly on their own.

### Next
Ready for Day 3 🚀

### LinkedIn Proof
- [View Day 2 LinkedIn Post](https://lnkd.in/p/d2YcXMYY)

**Day 2/30 Challenge Completed.**

---

## Day 3/30 — Candidates and Applications (Junction Object & Roll-Up Summary)

### Objective
Model a many-to-many recruitment workflow in Salesforce by creating a `Candidate` object, a junction `Application` object with dual Master-Detail relationships, and an automated `Applicant Count` Roll-Up Summary field on `Job Opening`.

### What I Built
- **Custom Object (`Candidate__c`):** Created `Candidate` with `Candidate Name` (`Text`) as the Record Name, custom tab, **Reports** and **Search** enabled, plus `Email` (`Email`), `Phone` (`Phone`), and `Total Experience` (`Number(2, 1)`).
- **Junction Object (`Application__c`):** Created `Application` with `Auto Number` (`APP-{0000}`, starting at `1`), custom tab, **Reports** and **Activities** enabled, two **Master-Detail Relationships** (`Job Opening` and `Candidate`), and a `Stage` picklist (`Applied` [Default], `Screening`, `Interview`, `Offered`, `Hired`, `Rejected`).
- **Roll-Up Summary (`Applicant_Count__c`):** Added a `COUNT` Roll-Up Summary field on `Job Opening` summarizing child `Applications`.
- **Candidate & Application Seed Data:** Added three candidates and linked three job applications, verifying `QA Engineer` automatically displays an `Applicant Count` of `2`:

| Candidate Name | Email | Total Experience | Applied Role | Stage |
| :--- | :--- | :--- | :--- | :--- |
| **Priya Sharma** | `priya.sharma@example.com` | `3.0` years | Salesforce Developer | `Applied` |
| **Arjun Reddy** | `arjun.reddy@example.com` | `1.5` years | QA Engineer | `Applied` |
| **Sneha Rao** | `sneha.rao@example.com` | `0.0` years | QA Engineer | `Applied` |

### Bonus Challenge — Why Account Cannot Roll Up Job Openings
- **Lookup vs. Master-Detail:** Salesforce only allows Roll-Up Summary fields on the master side of a **Master-Detail** relationship, whereas `Job Opening` is connected to `Account` via a **Lookup** relationship.

### What I Learned
A junction object with two Master-Detail relationships cleanly solves many-to-many data modeling in Salesforce and unlocks native Roll-Up Summary counts with zero code.

### Next
Ready for Day 4 🚀

### LinkedIn Proof
- [View Day 3 LinkedIn Post](https://lnkd.in/p/dir6td_6)

**Day 3/30 Challenge Completed.**

---

## Day 4/30 — Rules That Protect the Data (Validation Rules & Cross-Object Formula)

### Objective
Enforce data quality across TalentBridge's recruitment pipeline by blocking negative candidate experience, preventing new applications on closed job openings, and automatically flagging whether each applicant meets the role's minimum experience requirement.

### What I Built
- **Candidate Validation Rule (`Experience_Not_Negative`):** Blocked `Total_Experience__c < 0` on `Candidate` with the field-level error message `"Experience cannot be negative."` (verified by testing `-3.0` years).
- **Application Validation Rule (`Job_Must_Be_Open`):** Used `AND(ISNEW(), ISPICKVAL(Job_Opening__r.Status__c, "Closed"))` on `Application` to block new applications on closed roles (`"This job is closed and cannot take new applications."`), verified by attempting to apply `Sneha Rao` to `Java Lead` (`Closed`).
- **Cross-Object Checkbox Formula (`Meets_Experience__c`):** Created `Meets Experience` on `Application` using `Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c` to evaluate qualification status across records:

| Application | Candidate | Job Opening | Candidate Exp. | Min Exp. Required | Meets Experience |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **APP-0001** | Priya Sharma | Salesforce Developer | `3.0` years | `2.0` years | ✅ Checked (`True`) |
| **APP-0002** | Arjun Reddy | QA Engineer | `1.5` years | `1.0` year | ✅ Checked (`True`) |
| **APP-0003** | Sneha Rao | QA Engineer | `0.0` years | `1.0` year | ⬜ Unchecked (`False`) |

### Bonus Challenge — Why `ISNEW()` Matters on Closed Jobs
- **Protecting Existing Records on Edit:** Without `ISNEW()`, closing a job opening later would freeze all existing `Application` records linked to it, preventing recruiters from updating candidate stages (such as moving applicants to `Hired` or `Rejected`).

### What I Learned
Declarative validation rules and cross-object formulas turn everyday recruiter pain points into automated guardrails—preventing bad data at entry while surfacing instant qualification insights without code.

### Next
Ready for Day 5 🚀

### LinkedIn Proof
- [View Day 4 LinkedIn Post](https://lnkd.in/p/dg8Qmxe2)

**Day 4/30 Challenge Completed.**

---

## Day 5/30 — Recruiters and Hiring Managers (Field-Level Security & Permission Sets)

### Objective
Configure role-based access in TalentBridge so client Hiring Managers can view recruitment records with `Stage` locked as read-only, while Recruiters receive additive permission to create records and update application stages—tested directly by logging in as the end user.

### What I Built
- **Hiring Manager User:** Created a `Standard User` (`Salesforce` licence) named `Hiring Manager` (`hiring.manager.pratham@talentbridge.sf30`) to work within the Developer Edition licence limit.
- **Field-Level Security (`Stage__c`):** Set `Application.Stage` to **Visible** and **Read-Only** for the `Standard User` profile (kept `System Administrator` editable).
- **Permission Sets Comparison:**

| Permission Set | Object Permissions (`Job Opening`, `Candidate`, `Application`) | `Application.Stage` Access | Final Status on Hiring Manager |
| :--- | :--- | :--- | :--- |
| **`TB Hiring Manager`** | Read | Read Only (Profile FLS + Read Access) | ✅ Assigned |
| **`TB Recruiter`** | Read, Create, Edit | Read & Edit | 🔁 Tested, then removed |

- **End-User Verification (`Login As` on `APP-0001`):**
  - **With `TB Hiring Manager` only:** `APP-0001` (`Salesforce Developer` / `Priya Sharma`) displayed `Stage` as `Applied` with no `Edit` button and no inline edit pencil icon (`Meets Experience` checked).
  - **With `TB Recruiter` added:** The same `APP-0001` record displayed both the top-right `Edit` button and the blue edit pencil icon next to `Stage`.
  - **Cleanup:** Removed `TB Recruiter` afterwards to restore read-only Hiring Manager access.

### Troubleshooting Notes
- **Missing Login Link:** Enabled **Administrators Can Log in as Any User** under **Setup > Login Access Policies**.
- **`Applications` Tab Visibility After Cleanup:** Verified `TB Hiring Manager` remained assigned to `Hiring Manager` and confirmed tab visibility (`Available` + `Visible`) plus field-level **Read Access** on `Stage` and `Meets Experience`.

### Bonus Challenge — Login Access Policies & Permission Sets
- **Setup Page:** **Login Access Policies** (`Setup > Security > Login Access Policies` → *Administrators Can Log in as Any User*).
- **Why Permission Sets Beat Extra Profiles:** Profiles define baseline access for broad job roles, whereas permission sets grant flexible, stackable permissions to specific individuals without cloning and maintaining numerous near-duplicate profiles.

### What I Learned
Salesforce permissions are additive: keeping the profile restrictive (`Stage` read-only) and granting elevated access through a permission set (`TB Recruiter`) lets you give one person extra permissions without affecting anyone else on the same profile.

### Next 
Ready for Day 6 🚀

### LinkedIn Proof
- [View Day 5 LinkedIn Post](https://lnkd.in/p/dScFisix)

**Day 5/30 Challenge Completed.**

---

## Day 6/30 — Interview Reminders with Flow (Record-Triggered Flow & Cross-Object Ownership)

### Objective
Automate interview follow-ups for TalentBridge recruiters with zero code by creating a high-priority reminder task due in two days whenever an `Application` reaches the `Interview` stage.

### What I Built
- **Record-Triggered Flow (`Interview Reminder` / `Interview Reminder - V1`):** Built on `Application` (`Application__c`), triggered when **a record is created or updated**, and optimized for **Actions and Related Records**.
- **Entry Condition & Duplicate Guard:** Configured `Stage` (`Stage__c`) `Equals` `Interview` (`All Conditions Are Met (AND)`), running **only when a record is updated to meet the condition requirements** so repeat saves do not create duplicate tasks.
- **Date Formula Resource (`DueDateOnly`):** Added a `Date` formula resource using `TODAY() + 2` to calculate the due date dynamically.
- **Create Records Element (`Create Interview Reminder Task` / `Create_Interview_Reminder_Task`):** Configured to create one `Task` manually with cross-object owner assignment:

| Task Field | API Name | Mapped Value |
| :--- | :--- | :--- |
| **Subject** | `Subject` | `Schedule interview` |
| **Related To ID** | `WhatId` | `{!$Record.Id}` (`Triggering Application__c > Record ID`) |
| **Priority** | `Priority` | `High` |
| **Assigned To ID** | `OwnerId` | `{!$Record.Job_Opening__r.OwnerId}` (`Triggering Application__c > Job Opening > Owner ID`) |
| **Due Date Only** | `ActivityDate` | `{!DueDateOnly}` (`TODAY() + 2`) |

- **End-to-End Verification (`APP-0001`):**
  - **Positive Test:** Updated `APP-0001` (`Salesforce Developer` / `Priya Sharma`) to `Stage = Interview` on Dec 18, 2026 (`9:50 pm`) → verified a single `High`-priority **`Schedule interview`** task appeared under **Activity** (enabled via **Activities** on Day 3), due **`20-Dec`**.
  - **Duplicate Check:** Re-saved `APP-0001` with no changes (`9:52 pm`) → confirmed no second task was created (only the original task remained).

### Troubleshooting Notes
- **Hardcoded Due Date & Wrong Lookup Path:** Early drafts used a static date (`02/12/2026`) and an incorrect user-account lookup path; replaced the static date with the `DueDateOnly` (`TODAY() + 2`) formula resource.
- **Swapped `WhatId` & `OwnerId` Mappings:** In one draft, `Related To ID` and `Assigned To ID` were reversed. Mapped `Related To ID` to `Triggering Application__c > Record ID` (so the task appears under `APP-0001`'s **Activity** tab) and `Assigned To ID` to `Triggering Application__c > Job Opening > Owner ID`.

### Bonus Challenge — Flow Debug on Non-Matching Record
- **Setup:** Ran **Debug** on `Interview Reminder - V1` (`12/19/2026, 11:33 PM`) as **updated** with start conditions enforced on **Arjun Reddy**'s application (`APP-0002`, `Stage: Applied`).
- **Outcome & Explanation:** Flow returned **`Not Triggered`** (*"The triggering record didn't meet the start conditions."*) and finished in `0.82 seconds`. No task was created because `Stage` was `Applied` instead of `Interview`, stopping the Flow before `Create Records`.

### What I Learned
Because `Application` is a detail record in a Master-Detail relationship with no owner field of its own, Flow cross-object traversal (`{!$Record.Job_Opening__r.OwnerId}`) cleanly routes task ownership back to the parent `Job Opening`'s owner—while proper entry conditions prevent duplicate tasks without Apex.

### Next
Ready for Day 7 🚀

### LinkedIn Proof
- [View Day 6 LinkedIn Post](https://lnkd.in/p/dKsAai-s)

**Day 6/30 Challenge Completed.**

---

## Day 7/30 — Import Day: Your First Apex (Bulk DML, Partial Save & Error Handling)

### Objective
Import three new candidates for TalentBridge's `Salesforce Developer` job opening using Anonymous Apex, observe how an all-or-none `insert` rolls back when a Day 4 validation rule fires, and fix it using partial-save DML (`Database.insert(..., false)`) with error logging and safe application creation.

### What I Built
- **Developer Console Setup:** Enabled the Developer Console via `Setup → Quick Find → Web Console` (`Enable Developer Console` → **Active**) and opened **Debug → Open Execute Anonymous Window**.
- **All-or-None Failure Test (`7.2`):** Ran `insert people;` with three `Candidate__c` records (`Rahul Verma`, `Anita Das`, and `Kiran Kumar` with `Total_Experience__c = -1`). The batch failed on row `2` (0-indexed: **Kiran Kumar**) at `12/20/2026, 10:35:05 PM` with:
  - `Line: 9, Column: 1`
  - `System.DmlException: Insert failed. First exception on row 2; first error: FIELD_CUSTOM_VALIDATION_EXCEPTION, Experience cannot be negative.: [Total_Experience__c]`
  - Checked the **Candidates** tab and confirmed none of the three records were saved (all-or-none rollback).
- **Partial-Save Fix & Application Linking (`7.3`):** Replaced `insert people;` with `Database.insert(people, false)`, looped through `Database.SaveResult[]` to log rejected rows via `System.debug()`, queried the `Salesforce Developer` `Job_Opening__c` record, and inserted `Application__c` records only where `c.Id != null`.

| Candidate Name | Email | Input Experience | `insert people;` | `Database.insert(people, false)` | Final Org Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Rahul Verma** | `rahul@example.com` | `2.0` years | Rolled back | ✅ Inserted + `Application__c` created | In `Candidates` (linked to `Salesforce Developer`) |
| **Anita Das** | `anita@example.com` | `4.0` years | Rolled back | ✅ Inserted + `Application__c` created | In `Candidates` (linked to `Salesforce Developer`) |
| **Kiran Kumar** | `kiran@example.com` | `-1.0` year (bad data) | Failed (row `2`) | ❌ Rejected & logged (`c.Id == null`) | Added manually (`1.0` year) |

- **Verification & Data Fix (`7.4`):**
  - **Debug Only Log (`12/20/2026, 10:38:27 PM`, `Status: Success`):** Confirmed `[13]|DEBUG|Kiran Kumar: Experience cannot be negative.` and `[26]|DEBUG|2 applications created`.
  - **Roll-Up Check:** Verified `Salesforce Developer` (`Client: Nimbus Software`, `Status: Open`, `Min Experience: 2.0`, `Owner: PRATHAM ZODAPE`, last modified `20/12/2026, 10:38 pm`) shows **`Applicant Count: 3`** (`Priya Sharma` + `Rahul Verma` + `Anita Das`).
  - **Manual Fix:** Added **Kiran Kumar** (`kiran@example.com`, `1` year experience) via **Candidates → New**; confirmed **`6 items`** in **Candidates** (`Kiran Kumar`, `Anita Das`, `Rahul Verma`, `Arjun Reddy`, `Sneha Rao`, `Priya Sharma`).

### Troubleshooting Notes
- **VS Code Web Console Redirect:** Clicking Developer Console initially opened the VS Code–based Web Console; set **Enable Developer Console** to **Active** under `Setup → Quick Find → Web Console` and reloaded to run Anonymous Apex in the Developer Console.
- **Full Batch Rollback on Invalid Row:** Standard `insert` rolled back all three candidates over one negative experience value. Fixed with `Database.insert(people, false)`, `System.debug()` error reporting, and a `c.Id != null` check before inserting child `Application__c` records.

### Bonus Challenge — 3-Line Incident Note for TalentBridge
1. **What failed:** The initial Apex candidate import failed on row `2` (`Kiran Kumar`, `Total_Experience__c = -1`) with `FIELD_CUSTOM_VALIDATION_EXCEPTION: Experience cannot be negative.` from the Day 4 `Experience_Not_Negative` validation rule.
2. **Why nothing saved the first time:** Standard `insert` uses all-or-none DML, so one invalid record rolled back the entire transaction and kept `Rahul Verma` and `Anita Das` from saving.
3. **What I changed:** Switched to `Database.insert(people, false)` to commit valid rows, logged the rejected row with `System.debug()`, created `Application__c` records only for inserted candidates (`c.Id != null`), and added `Kiran Kumar` manually with `1` year of experience.

### What I Learned
Knowing when to use **all-or-none** (`insert`) versus **partial success** (`Database.insert(list, false)`) is core to reliable bulk imports—preserving valid records while isolating and explaining every rejected row.

### Next
Ready for Day 8 🚀

### LinkedIn Proof
- [View Day 7 LinkedIn Post](https://lnkd.in/p/dPzfi9A5)

**Day 7/30 Challenge Completed.**

---

## Day 8/30 — Duplicate Candidates (Lists, Sets & Maps in Apex)

### Objective
Build a reusable Apex utility class using `List`, `Set`, and `Map` collections to group TalentBridge `Candidate__c` records by normalised email and identify duplicate entries regardless of letter casing or extra whitespace.

### What I Built
- **Duplicate Test Record (`8.1`):** Created a second Candidate record (`Priya S`, `3.0` years experience) using `Priya Sharma`'s email typed in capitals (`PRIYA.SHARMA@EXAMPLE.COM`). Salesforce's Email field displayed both rows as `priya.sharma@example.com` across `7` total records in **Candidates → All**.
- **Apex Class (`8.2` — `CandidateDuplicates.apxc`, API v68):**
  - `public with sharing class CandidateDuplicates`
  - `byEmail(List<Candidate__c> candidates)` — skips blank emails using `String.isBlank(c.Email__c)`, normalises keys via `c.Email__c.trim().toLowerCase()`, and groups records into `Map<String, List<Candidate__c>>`.
  - `duplicateEmails(List<Candidate__c> candidates)` — calls `byEmail()` and returns a `Set<String>` containing every key with `groups.get(email).size() > 1`.
  - Compiled cleanly with an empty **Problems** tab.
- **Anonymous Apex Verification (`8.3`):** Executed:
  ```apex
  List<Candidate__c> everyone = [SELECT Id, Name, Email__c FROM Candidate__c];
  System.debug(CandidateDuplicates.duplicateEmails(everyone));
  ```
  - **Debug Only Log (`12/21/2026, 12:57:40 AM`, org: `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com`):** Returned `[2]|DEBUG|{priya.sharma@example.com}` at `00:57:40:037`.
- **Cleanup & Data Audit:** Fixed Kiran Kumar's email typo (`iran@example.com` → `kiran@example.com`) and deleted `Priya S` (keeping `Priya Sharma`), leaving `6` unique candidates ready for Day 10 (`Anita Das`, `Arjun Reddy`, `Kiran Kumar`, `Priya Sharma`, `Rahul Verma`, `Sneha Rao`).

| Collection | Used In | Role in `CandidateDuplicates` |
| :--- | :--- | :--- |
| **`List<Candidate__c>`** | Input & Map values | Holds queried candidates and all matching records sharing an email key |
| **`Map<String, List<Candidate__c>>`** | `byEmail()` return | Groups candidates by normalised email (`trim().toLowerCase()`) in a single pass |
| **`Set<String>`** | `duplicateEmails()` return | Stores each duplicate email address once with no repeats |

### Troubleshooting Notes
- **Case Normalisation:** Although Salesforce's UI Email field lowercased the uppercase entry on save, keeping `c.Email__c.trim().toLowerCase()` plus `String.isBlank(c.Email__c)` makes the class safe for test data, imports, and API payloads that bypass UI formatting.
- **Data Audit:** Caught a typo in **Candidates → All** (`iran@example.com` on `Kiran Kumar`) and corrected it to `kiran@example.com` before removing `Priya S`.

### Bonus Challenge
- **Why `toLowerCase()` and `trim()`:** They remove accidental leading/trailing spaces and ignore letter casing so variations like `' PRIYA.SHARMA@EXAMPLE.COM '` and `'priya.sharma@example.com'` resolve to the same `Map` key.
- **Why `duplicateEmails` returns a `Set`, not a `List`:** A `Set` stores unique elements only (so each duplicate email is reported once) and supports fast membership checks, whereas a `List` allows duplicates.

### What I Learned
Grouping records in a `Map` by a normalised key turns duplicate detection into clean, single-pass, reusable Apex instead of nested loops.

### Next
Ready for Day 9 🚀

### LinkedIn Proof
- [View Day 8 LinkedIn Post](https://www.linkedin.com/posts/pratham-zodape_permiesintellisf30-salesforce-salesforcedeveloper-ugcPost-7540529042236706816-wqTP/)

**Day 8/30 Challenge Completed.**

---

## Day 9/30 — Questions the Client Asks (SOQL Relationships, Subqueries & Aggregates)

### Objective
Answer TalentBridge's three weekly recruiter questions using SOQL in Developer Console—filtering records, traversing child-to-parent relationships, nesting parent-to-child subqueries, aggregating stage counts with `AggregateResult`, and querying safely with a bind variable.

### What I Built
All queries ran against `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` on `December 21, 2026`.

| Step | Mode | Query / Logic | Result Observed |
| :--- | :--- | :--- | :--- |
| **`9.1` Open jobs with 0 applicants** | Query Editor (`8:44 PM`) | `SELECT Name, Client__r.Name FROM Job_Opening__c WHERE Status__c = 'Open' AND Applicant_Count__c = 0` | `Total Rows: 0` (every open job already has applicants) |
| **`9.1` Interview stage + client** | Query Editor (`8:46 PM`) | `SELECT Name, Candidate__r.Name, Job_Opening__r.Name, Job_Opening__r.Client__r.Name FROM Application__c WHERE Stage__c = 'Interview'` | `Total Rows: 1` (`APP-0001`, `Priya Sharma`, `Salesforce Developer`, `Job_Opening__r.Client__r` shown as `[object Object]`) |
| **`9.2` Jobs with applications** | Query Editor (`8:48 PM`) | `SELECT Name, (SELECT Name, Stage__c, Candidate__r.Name FROM Applications__r) FROM Job_Opening__c` | `Total Rows: 3` (`Salesforce Developer`, `QA Engineer`, `Java Lead` with no child rows) |
| **`9.3` Count by stage** | Execute Anonymous (`20:49:27:031`) | `SELECT Stage__c, COUNT(Id) total FROM Application__c GROUP BY Stage__c` | `USER_DEBUG`: `Applied: 4`, `Interview: 1` |
| **`Bonus` + `9.1` Client print** | Execute Anonymous (`8:56:53 PM`) | Bind variable `>= :minYears` (`2`) + safe-navigation `System.debug()` | `Priya Sharma: 3.0`, `Rahul Verma: 2.0`, `Anita Das: 4.0`; `APP-0001 \| Priya Sharma \| Salesforce Developer \| Nimbus Software` |

- **Subquery Snapshot (`9.2`):**
  - `Salesforce Developer` — `APP-0005` (`Applied`), `APP-0004` (`Applied`), plus additional truncated record(s) in the grid.
  - `QA Engineer` — `APP-0003` (`Applied`), `APP-0002` (`Applied`), plus additional truncated record(s) in the grid.
  - `Java Lead` — no child `Applications__r` rows returned (likely not in `Open` status, since Query 1 returned `0` rows).

- **Aggregate Apex (`9.3`):**
  ```apex
  for (AggregateResult row : [
      SELECT Stage__c, COUNT(Id) total
      FROM Application__c
      GROUP BY Stage__c
  ]) {
      System.debug(row.get('Stage__c') + ': ' + row.get('total'));
  }
  ```

- **Readable Two-Level Lookup Print (`9.1`, `20:56:53:055`):**
  ```apex
  for (Application__c app : [
      SELECT Name, Candidate__r.Name, Job_Opening__r.Name, Job_Opening__r.Client__r.Name
      FROM Application__c
      WHERE Stage__c = 'Interview'
  ]) {
      System.debug(
          app.Name + ' | ' +
          app.Candidate__r?.Name + ' | ' +
          app.Job_Opening__r?.Name + ' | ' +
          app.Job_Opening__r?.Client__r?.Name
      );
  }
  ```
  - **Debug Only Output:** `[17]|DEBUG|APP-0001 | Priya Sharma | Salesforce Developer | Nimbus Software`

### Troubleshooting Notes
- **`[object Object]` in Query Editor:** Developer Console's Query Editor grid renders two-level lookup fields (`Job_Opening__r.Client__r.Name`) and nested lookup objects inside subqueries (`Candidate__r`) as `[object Object]`. Printing the field directly with `System.debug()` in Execute Anonymous resolved it to `Nimbus Software`.
- **Apex Loop vs. Query Editor:** `for (AggregateResult row : [...])` belongs in **Debug → Open Execute Anonymous Window**, since the Query Editor only accepts queries starting with `SELECT` or `FIND`.

### Bonus Challenge
- **Bind Variable Query (`20:56:53:002`–`20:56:53:016`):**
  ```apex
  Decimal minYears = 2;
  for (Candidate__c c : [
      SELECT Name, Total_Experience__c
      FROM Candidate__c
      WHERE Total_Experience__c >= :minYears
  ]) {
      System.debug(c.Name + ': ' + c.Total_Experience__c);
  }
  ```
  - **Debug Only Output:** `Priya Sharma: 3.0`, `Rahul Verma: 2.0`, `Anita Das: 4.0`
- **Why bind variables are safer than string concatenation:** A bind variable (`:minYears`) passes the value as a typed parameter rather than raw query text, protecting against **SOQL injection** on user input and avoiding escaping or formatting errors with quotes, dates, and decimals.

### What I Learned
Combining child-to-parent traversal (`__r`), parent-to-child subqueries, `AggregateResult` grouping, and bind variables lets you answer multi-object business questions cleanly and safely.

### Next
Ready for Day 10 🚀


### LinkedIn Proof
- [View Day 9 LinkedIn Post](https://www.linkedin.com/posts/pratham-zodape_permiesintellisf30-salesforce-salesforcedeveloper-ugcPost-7540809957911289856-Nvz-/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFE-QV0BT_bOunYLgCMf_8jR5cP2L771ffQ)

**Day 9/30 Challenge Completed.**

---

## Day 10/30 — The Client Sends the Sheet Again (DML: Insert, Update, Upsert, Delete & Undelete)

### Objective
Process a mixed job-fair candidate sheet without duplicates or missed records by marking `Email__c` as an External ID and exercising `Database.upsert()`, bulk `update`, `delete`, and `undelete` (`ALL ROWS`) in Apex.

### What I Built
All operations ran against `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` on `December 21, 2026`.

| Step | Location / Time | Action | Result Observed |
| :--- | :--- | :--- | :--- |
| **`10.1` External ID** | Setup → `Candidate` → `Email__c` (`11:27 PM`) | Ticked **External ID** (left **Unique** unticked for Bonus testing) | Saved cleanly by `PRATHAM ZODAPE` |
| **`10.2` Upsert sheet** | Execute Anonymous (`23:29:14:127`) | `Database.upsert(sheet, Candidate__c.Email__c, false)` | `Rahul Verma -> updated` (`2.0` → `2.5`), `Meena Iyer -> created` (`5.0`); `Candidates → All` shows `7` records |
| **`10.3A` Bulk update** | Execute Anonymous (`11:31:53 PM`) | Single query + loop + `update` for `QA Engineer` (`Stage__c = 'Applied'` → `'Screening'`) | Moved `APP-0003` and `APP-0002` (`Total moved to Screening: 2`) |
| **`10.3B` Soft delete** | Execute Anonymous (`23:36:57:089`) | `delete meena;` + verified **My Recycle Bin** | `Deleted: Meena Iyer (a01aj00004UQzitAAD)`; confirmed in Recycle Bin (`21/12/2026, 11:36 pm`) |
| **`10.3C` Undelete** | Execute Anonymous (`23:38:25:131`) | SOQL with `IsDeleted = true ALL ROWS` + `undelete` | `USER_DEBUG`: `Undeleted: Meena Iyer (a01aj00004UQzitAAD)` |
| **`Bonus` Duplicate ID** | Execute Anonymous (`11:44:45 PM`) | Inserted duplicate `Priya S`, ran `upsert` on `Email__c`, then deleted `Priya S` | `DUPLICATE_EXTERNAL_ID` across `[a01aj00004URrZaAAL, a01aj00004SjVv7AAF]`; deleted `a01aj00004URrZaAAL` |

- **Upsert Snippet (`10.2`):**
  ```apex
  List<Candidate__c> sheet = new List<Candidate__c>{
      new Candidate__c(Name = 'Rahul Verma', Email__c = 'rahul@example.com',
                       Total_Experience__c = 2.5),
      new Candidate__c(Name = 'Meena Iyer', Email__c = 'meena@example.com',
                       Total_Experience__c = 5)
  };
  Database.UpsertResult[] results = Database.upsert(sheet, Candidate__c.Email__c, false);
  for (Integer i = 0; i < results.size(); i++) {
      String outcome = !results[i].isSuccess()
          ? 'FAILED: ' + results[i].getErrors()[0].getMessage()
          : (results[i].isCreated() ? 'created' : 'updated');
      System.debug(sheet[i].Name + ' -> ' + outcome);
  }
  ```

- **Bulk Update (`10.3A` — `23:31:53:046` to `23:31:53:651`):**
  ```apex
  List<Application__c> qaApps = [
      SELECT Id, Name, Stage__c
      FROM Application__c
      WHERE Job_Opening__r.Name = 'QA Engineer' AND Stage__c = 'Applied'
  ];
  for (Application__c app : qaApps) {
      app.Stage__c = 'Screening';
      System.debug('Moving to Screening: ' + app.Name);
  }
  if (!qaApps.isEmpty()) {
      update qaApps;
  }
  System.debug('Total moved to Screening: ' + qaApps.size());
  ```

- **Undelete (`10.3C` — `23:38:25:131`):**
  ```apex
  List<Candidate__c> deletedMeena = [
      SELECT Id, Name, Email__c, IsDeleted
      FROM Candidate__c
      WHERE Email__c = 'meena@example.com' AND IsDeleted = true
      ALL ROWS
  ];
  if (!deletedMeena.isEmpty()) {
      undelete deletedMeena;
      System.debug('Undeleted: ' + deletedMeena[0].Name + ' (' + deletedMeena[0].Id + ')');
  }
  ```

### Troubleshooting Notes
- **`No deleted record found` on second run (`23:44:04:016`):** Re-running the `IsDeleted = true ALL ROWS` query after `Meena Iyer` had already been restored at `23:38:25:131` finds zero rows because active records have `IsDeleted = false`.
- **Keeping `Unique` unticked on `Email__c`:** Leaving **Unique** unchecked allowed the Bonus Challenge to create a duplicate `Priya S` and observe how `upsert` reacts at runtime; Day 8's cleanup was what kept `10.2` running cleanly.

### Bonus Challenge
- **Duplicate External ID Run (`23:44:45:059`–`23:44:45:421`):**
  - Inserted duplicate `Priya S` (`a01aj00004URrZaAAL`) with `priya.sharma@example.com`.
  - `Database.upsert(..., Candidate__c.Email__c, false)` failed with:
    - `ERROR STATUS: DUPLICATE_EXTERNAL_ID`
    - `ERROR MSG: Email: more than one record found for external id field: [a01aj00004URrZaAAL, a01aj00004SjVv7AAF]`
  - **Why:** Matching by External ID requires at most one matching record; with two records sharing the same email (`Priya S` and `Priya Sharma`), Salesforce refuses to guess which record to update.
  - **Cleanup:** Deleted `a01aj00004URrZaAAL` immediately after logging the error.

### What I Learned
External ID `upsert` handles mixed create/update imports in a single call—provided every key maps uniquely—while bulk DML and `ALL ROWS` make updates, soft deletes, and recovery predictable and safe.

### Next
Ready for Day 11 🚀

### LinkedIn Proof
- [View Day 10 LinkedIn Post](https://lnkd.in/p/dcnPETDM)

**Day 10/30 Challenge Completed.**

---

## Day 11/30 — Hitting the Limits (Governor Limits & Bulkification)

### Objective
Load 150 candidates and 150 applications in a bulk-safe transaction, deliberately trigger `System.LimitException: Too many SOQL queries: 101` with a query inside a loop, and refactor it using both relationship traversal (1 query) and a `Set<Id>` + `Map<Id, Candidate__c>` pattern (2 queries).

### What I Built
All runs executed against `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` on `December 22, 2026`.

| Step | Time (IST) | Pattern Tested | Result Observed |
| :--- | :--- | :--- | :--- |
| **`11.1` Bulk load** | `17:35:50:630` | `insert job`, `insert people` (150), `insert apps` (150) outside loops | `Job inserted: a00aj0000478YzJAAU` · `SOQL: 1 of 100` · `DML Statements: 3 of 150` · `DML Rows: 301 of 10000` |
| **`11.2` Bad code** | After `11.1` | SOQL query inside `for (Application__c a : [...])` | `Line: 2, Column: 1` — `System.LimitException: Too many SOQL queries: 101` |
| **`11.3` Relationship fix** | `17:39:02:176` | Single query with `Candidate__r.Total_Experience__c` | Printed `0.0`–`7.0` cycle (ending at `6.0`) · `Queries used: 1 of 100` |
| **`Bonus` Map fix** | `17:40:50:081` | `Set<Id>` + `Map<Id, Candidate__c>` lookup before loop | Printed `0.0`–`7.0` cycle (ending at `6.0`) · `Queries used: 2 of 100` |

- **Bulk Load (`11.1` — 3 DML statements for 301 records):**
  ```apex
  Account client = [SELECT Id FROM Account WHERE Name = 'Orbit Fintech' LIMIT 1];
  Job_Opening__c job = new Job_Opening__c(
      Name = 'Bulk Test Job',
      Client__c = client.Id,
      Status__c = 'Open',
      Min_Experience__c = 0
  );
  insert job;

  List<Candidate__c> people = new List<Candidate__c>();
  for (Integer i = 1; i <= 150; i++) {
      people.add(new Candidate__c(
          Name = 'Load Test ' + i,
          Email__c = 'load' + i + '@example.com',
          Total_Experience__c = Math.mod(i, 8)
      ));
  }
  insert people;

  List<Application__c> apps = new List<Application__c>();
  for (Candidate__c c : people) {
      apps.add(new Application__c(
          Job_Opening__c = job.Id,
          Candidate__c = c.Id
      ));
  }
  insert apps;
  ```

- **Unbulkified Code (`11.2` — hit 101 SOQL limit):**
  ```apex
  for (Application__c a : [SELECT Id, Candidate__c FROM Application__c]) {
      Candidate__c c = [SELECT Total_Experience__c FROM Candidate__c WHERE Id = :a.Candidate__c];
      System.debug(c.Total_Experience__c);
  }
  ```

- **Bulk-Safe Fix (`11.3` — 1 SOQL query):**
  ```apex
  for (Application__c a : [SELECT Id, Candidate__r.Total_Experience__c FROM Application__c]) {
      System.debug(a.Candidate__r.Total_Experience__c);
  }
  System.debug('Queries used: ' + Limits.getQueries() + ' of ' + Limits.getLimitQueries());
  ```

### Troubleshooting Notes
- **Why Line 2 threw `Too many SOQL queries: 101`:** Line 1 (the outer `for` query) consumed query **#1**. Line 2 ran successfully **99** times (reaching `100 of 100` queries) and hit the governor limit on its **100th** execution (attempt **#101**). Because `Math.mod(150, 8) = 6`, both fixed runs finished at `6.0` for the 150th load-test record.

### Bonus Challenge
- **`Set<Id>` + `Map<Id, Candidate__c>` Fix (`17:40:50:081` — `Queries used: 2 of 100`):**
  ```apex
  List<Application__c> apps = [SELECT Id, Candidate__c FROM Application__c];

  Set<Id> candidateIds = new Set<Id>();
  for (Application__c a : apps) {
      if (a.Candidate__c != null) {
          candidateIds.add(a.Candidate__c);
      }
  }

  Map<Id, Candidate__c> candidateMap = new Map<Id, Candidate__c>([
      SELECT Id, Total_Experience__c
      FROM Candidate__c
      WHERE Id IN :candidateIds
  ]);

  for (Application__c a : apps) {
      Candidate__c c = candidateMap.get(a.Candidate__c);
      if (c != null) {
          System.debug(c.Total_Experience__c);
      }
  }
  System.debug('Queries used: ' + Limits.getQueries() + ' of ' + Limits.getLimitQueries());
  ```
- **When to choose `Set` + `Map` instead of a relationship query:**
  1. **Inside Apex triggers (`Trigger.new` / `Trigger.old`):** parent relationship fields (`__r`) are not automatically populated in trigger context, so you gather IDs in a `Set<Id>` and query them into a `Map`.
  2. **No direct lookup relationship:** matching records across unrelated objects via a shared key such as `Email__c`.
  3. **Updating parent records once per unique ID:** modifying entries inside a `Map<Id, SObject>` and calling `update map.values()` avoids duplicate-ID errors.
  4. **Polymorphic lookups or depth limits:** SOQL dot-notation caps out at 5 parent relationship levels and cannot traverse custom fields across polymorphic lookups.

### What I Learned
Keeping SOQL queries and DML statements outside loops—using relationship traversal when reading linked parent data or `Set` + `Map` when working in triggers or updating parents—keeps Apex safe against Salesforce governor limits at scale.

### Next
Ready for Day 12 🚀

### LinkedIn Proof
- [View Day 11 LinkedIn Post](https://lnkd.in/p/dq9Ac8as)

**Day 11/30 Challenge Completed.**

---

## Day 12/30 — Your First Trigger (Handler Pattern, Duplicate Blocking & Auto-Closing Jobs)

### Objective
Block duplicate job applications per candidate/opening and automatically close a Job Opening when an application moves to `Hired`, using one thin trigger per object backed by a bulk-safe handler class.

### What I Built
All code was compiled in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (API Version `68`) and verified in the Sales app on `December 23, 2026`.

| Step | Component / Record | Verification Details | Result Observed |
| :--- | :--- | :--- | :--- |
| **`12.1` Handler** | `ApplicationTriggerHandler.apxc` (`with sharing`, API `68`) | `blockDuplicates` (Set of `Candidate__c\|Job_Opening__c` keys) + `closeFilledJobs` (compares `oldMap`, bulk `update jobs`) | Compiled and saved cleanly |
| **`12.2` Trigger** | `ApplicationTrigger` on `Application__c` (API `68`) | `before insert, after update` routing only to `ApplicationTriggerHandler` | Compiled and saved cleanly |
| **`12.3A` Duplicate block** | `New Application` (`QA Engineer` + `Arjun Reddy`, Stage `Applied`) | Attempted duplicate save in Lightning UI | Blocked: `We hit a snag.` — `This candidate has already applied for this job.` |
| **`12.3B` Application hired** | `APP-0001` (`Priya Sharma` — `Salesforce Developer`) | Changed **Stage** to `Hired` (`23/12/2026, 7:41 pm`) | Saved cleanly by `PRATHAM ZODAPE` |
| **`12.3B` Job auto-closed** | `Salesforce Developer` (`Client`: `Nimbus Software`, `Applicant Count`: `3`) | Checked related Job Opening (`23/12/2026, 7:41 pm`) | **Status** automatically updated to `Closed` |

- **Handler Class (`12.1` — `ApplicationTriggerHandler`):**
  ```apex
  public with sharing class ApplicationTriggerHandler {
      public static void blockDuplicates(List<Application__c> incoming) {
          Set<Id> candidateIds = new Set<Id>();
          for (Application__c a : incoming) {
              candidateIds.add(a.Candidate__c);
          }
          Set<String> taken = new Set<String>();
          for (Application__c a : [SELECT Candidate__c, Job_Opening__c FROM Application__c
                                   WHERE Candidate__c IN :candidateIds]) {
              taken.add(a.Candidate__c + '|' + a.Job_Opening__c);
          }
          for (Application__c a : incoming) {
              String key = a.Candidate__c + '|' + a.Job_Opening__c;
              if (taken.contains(key)) {
                  a.addError('This candidate has already applied for this job.');
              }
              taken.add(key); // also catches two copies in the same batch
          }
      }

      public static void closeFilledJobs(List<Application__c> updated,
                                         Map<Id, Application__c> oldMap) {
          Set<Id> jobIds = new Set<Id>();
          for (Application__c a : updated) {
              if (a.Stage__c == 'Hired' && oldMap.get(a.Id).Stage__c != 'Hired') {
                  jobIds.add(a.Job_Opening__c);
              }
          }
          if (jobIds.isEmpty()) {
              return;
          }
          List<Job_Opening__c> jobs = new List<Job_Opening__c>();
          for (Id jobId : jobIds) {
              jobs.add(new Job_Opening__c(Id = jobId, Status__c = 'Closed'));
          }
          update jobs;
      }
  }
  ```

- **Trigger (`12.2` — `ApplicationTrigger`):**
  ```apex
  trigger ApplicationTrigger on Application__c (before insert, after update) {
      if (Trigger.isBefore && Trigger.isInsert) {
          ApplicationTriggerHandler.blockDuplicates(Trigger.new);
      }
      if (Trigger.isAfter && Trigger.isUpdate) {
          ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
      }
  }
  ```

### Design & Troubleshooting Notes
- **Why not a Validation Rule:** Validation rules evaluate only the single record being saved, so they cannot query sibling `Application__c` rows or detect two duplicate entries arriving in the same bulk insert. Calling `taken.add(key)` inside the `for` loop handles both existing records and same-batch duplicates in one query.
- **Same-transaction proof:** Both `APP-0001` and `Salesforce Developer` show `Last Modified By: PRATHAM ZODAPE, 23/12/2026, 7:41 pm`, confirming the `after update` trigger closed the job immediately during the same save.

### Bonus Challenge
- **Why the trigger holds no logic itself:** Keeping one thin trigger per object that delegates to a handler class keeps code modular, reusable, easier to unit-test, and cleanly ordered as more features are added.
- **Why `closeFilledJobs` compares with `oldMap`:** Checking `oldMap.get(a.Id).Stage__c != 'Hired'` fires the update only on the transition *into* `Hired`, avoiding unnecessary DML on subsequent edits and preventing a manually reopened job from closing again.

### What I Learned
Separating a thin trigger from a bulk-safe handler class—using composite `Set<String>` keys for duplicate checks and `oldMap` comparisons for state transitions—gives reliable cross-record enforcement without risking governor limits.

### Next
Ready for Day 13 🚀

### LinkedIn Proof
- [View Day 12 LinkedIn Post](https://lnkd.in/p/dtbfpEUG)

**Day 12/30 Challenge Completed.**

---

## Day 13/30 — Prove It Works: Test Classes (Unit Tests, 200-Record Bulk Test & Code Coverage)

### Objective
Write an isolated Apex test class (`ApplicationTriggerTest`) using `@TestSetup`, `Test.startTest()` / `Test.stopTest()`, and `Assert` to verify duplicate blocking, automatic job closing on hire, and a 200-record bulk insert—then confirm Developer Console code coverage against Salesforce's 75% deployment minimum and validate the test suite by intentionally breaking the handler.

### What I Built
All runs executed in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (API Version `68`) on `December 24–25, 2026`.

| Test Run / Component | Status | Duration / Coverage | Details |
| :--- | :--- | :--- | :--- |
| **`TestRun @ 8:39:54 pm`** | `1` failure / `3` total | `0:00`, `0:00`, `0:01` | `hiringClosesTheJob` failed; `ApplicationTrigger` `75%` (`3/4`), `ApplicationTriggerHandler` `54%` (`13/24`), `Overall` `35%` |
| **`TestRun @ 8:46:40 pm`** | `1` failure / `3` total | `0:00`, `0:00`, `0:00` | Same failure on `update app;` before switching to a fresh sObject instance |
| **`TestRun @ 8:59:56 pm`** | **`0` failures / `3` total** | `0:00`, `0:01`, `0:00` | `blocksASecondApplicationForTheSameJob`, `handles200ApplicationsAtOnce`, and `hiringClosesTheJob` all passed |
| **`TestRun @ 9:44:56 pm`** (Bonus break) | `1` failure / `3` total | `0:00`, `0:00`, `0:01` | Line 25 changed `'Hired'` → `'Offered'`: only `hiringClosesTheJob` failed; `ApplicationTrigger` `100%` (`4/4`), `ApplicationTriggerHandler` `79%` (`19/24`), `Overall` `51%` |
| **`TestRun @ 9:46:05 pm`** (Bonus revert) | **`0` failures / `3` total** | `0:00`, `0:01`, `0:00` | Reverted line 25 to `'Hired'`: 3/3 passed; `ApplicationTrigger` `100%` (`4/4`), `ApplicationTriggerHandler` `95%` (`23/24`), `Overall` `60%` |
| **`ApplicationTrigger`** | Covered (final) | **`100%` (`4/4`)** | Exceeds 75% production threshold |
| **`ApplicationTriggerHandler`** | Covered (final) | **`95%` (`23/24`)** | Only line 30 (`return;` inside `if (jobIds.isEmpty())`) uncovered |
| **`CandidateDuplicates`** | Not tested here | `0%` (`0/17`) | Brings org-wide `Overall` coverage shown to `60%` (`27/45`) |

- **Final Test Class (`ApplicationTriggerTest.apxc` — API Version `68`):**
  ```apex
  @IsTest
  private class ApplicationTriggerTest {
      @TestSetup
      static void makeData() {
          Account client = new Account(Name = 'Test Client');
          insert client;
          Job_Opening__c job = new Job_Opening__c(
              Name = 'Test Job',
              Client__c = client.Id,
              Status__c = 'Open',
              Min_Experience__c = 1
          );
          insert job;
          Candidate__c cand = new Candidate__c(
              Name = 'Test Candidate',
              Email__c = 'test@example.com',
              Total_Experience__c = 2
          );
          insert cand;
          insert new Application__c(Job_Opening__c = job.Id, Candidate__c = cand.Id);
      }

      @IsTest
      static void blocksASecondApplicationForTheSameJob() {
          Application__c first = [SELECT Job_Opening__c, Candidate__c FROM Application__c LIMIT 1];
          Application__c again = new Application__c(
              Job_Opening__c = first.Job_Opening__c,
              Candidate__c = first.Candidate__c
          );
          Database.SaveResult result = Database.insert(again, false);
          Assert.isFalse(result.isSuccess(), 'a duplicate must be blocked');
          Assert.isTrue(result.getErrors()[0].getMessage().contains('already applied'));
      }

      @IsTest
      static void hiringClosesTheJob() {
          Application__c app = [SELECT Id, Job_Opening__c FROM Application__c LIMIT 1];
          Test.startTest();
          update new Application__c(Id = app.Id, Stage__c = 'Hired');
          Test.stopTest();
          Job_Opening__c job = [SELECT Status__c FROM Job_Opening__c WHERE Id = :app.Job_Opening__c];
          Assert.areEqual('Closed', job.Status__c);
      }

      @IsTest
      static void handles200ApplicationsAtOnce() {
          Job_Opening__c job = [SELECT Id FROM Job_Opening__c LIMIT 1];
          List<Candidate__c> people = new List<Candidate__c>();
          for (Integer i = 0; i < 200; i++) {
              people.add(new Candidate__c(
                  Name = 'Bulk ' + i,
                  Email__c = 'bulk' + i + '@example.com',
                  Total_Experience__c = 1
              ));
          }
          insert people;
          List<Application__c> apps = new List<Application__c>();
          for (Candidate__c c : people) {
              apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
          }
          Test.startTest();
          insert apps;
          Test.stopTest();
          Assert.areEqual(201, [SELECT COUNT() FROM Application__c]);
      }
  }
  ```

### Troubleshooting Notes
- **`hiringClosesTheJob` failure on first two runs (`8:39:54 pm`, `8:46:40 pm`):** Originally, the test queried `SELECT Id, Job_Opening__c FROM Application__c LIMIT 1`, set `app.Stage__c = 'Hired'`, and ran `update app;`. That sent the queried `Job_Opening__c` field back in the update and left `ApplicationTrigger` at `75%` (`3/4`) and `ApplicationTriggerHandler` at `54%` (`13/24`). Updating a fresh instance (`update new Application__c(Id = app.Id, Stage__c = 'Hired');`) resolved the failure and passed `TestRun @ 8:59:56 pm` cleanly.
- **Why line 30 (`return;`) stayed red in `ApplicationTriggerHandler`:** Every `update` in the test class moved an application directly into `Hired`, so `jobIds.isEmpty()` never evaluated to `true`. Adding a non-`Hired` stage update test would cover that remaining line for `100%` (`24/24`).

### Bonus Challenge
- Temporarily changed line 25 in `ApplicationTriggerHandler.apxc` from `a.Stage__c == 'Hired'` to `a.Stage__c == 'Offered'` and ran `ApplicationTriggerTest` (`TestRun @ 9:44:56 pm`).
- **Result:** Only **`hiringClosesTheJob`** failed (`0:00`), while `blocksASecondApplicationForTheSameJob` (`0:00`) and `handles200ApplicationsAtOnce` (`0:01`) stayed green. Because the test sets `Stage__c` to `'Hired'`, the handler exited early instead of closing the job, dropping `ApplicationTriggerHandler` coverage from **`95%` (`23/24`)** to **`79%` (`19/24`)** and org-wide `Overall` coverage from **`60%`** to **`51%`**.
- **Revert:** Restored line 25 to `'Hired'`, saved cleanly, and ran **`TestRun @ 9:46:05 pm`** — all **3/3** tests passed again (`ApplicationTrigger`: `100%` / `4/4`, `ApplicationTriggerHandler`: `95%` / `23/24`, `Overall`: `60%`).

### What I Learned
Breaking your own handler on purpose confirms your assertions catch real bugs—and pairing `@TestSetup`, focused unit tests, and a 200-record bulk test verifies both functional behavior and line-by-line coverage.

### Next
Ready for Day 14 🚀

### LinkedIn Proof
- [View Day 13 LinkedIn Post](https://www.linkedin.com/posts/pratham-zodape_permiesintellisf30-salesforce-salesforcedeveloper-ugcPost-7542286939505422336-qATO/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFE-QV0BT_bOunYLgCMf_8jR5cP2L771ffQ)

**Day 13/30 Challenge Completed.**

---

## Day 14/30 — Break-Fix Lab: The Bulk Hire (Reproduce, Diagnose, Fix & Regression Test)

### Objective
Reproduce a bulk-hire governor-limit failure introduced by a teammate's non-bulkified `closeFilledJobs` edit, explain why Day 13's tests missed it, identify both problems in the broken code, restore the bulk-safe Day 12 handler, and add a 150-record bulk-hire regression test (`hiring150AtOnceClosesTheJob`).

### What I Built & Verified
All runs executed in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on `December 26, 2026`.

| Step / Log Time | Operation | Status / Coverage | Details |
| :--- | :--- | :--- | :--- |
| **`12:14:05 AM`** (`14.2` fail) | `executeAnonymous` (`Load Test%`) | **`Too many SOQL queries: 101`** (`563.95 KB`) | `Line: 25, Column: 1` · `System.LimitException: Too many SOQL queries: 101` |
| **`12:15:23 am`** / `12:15:28 AM` (`14.2` tests) | `ApplicationTriggerTest` (broken handler) | **`0` failures / `3` total** (`831.94 KB`) | All 3 Day 13 tests (`0:00` each) passed; `ApplicationTrigger` `100%` (`4/4`), `ApplicationTriggerHandler` `100%` (`19/19`), `CandidateDuplicates` `0%` (`0/17`), `Overall` `57%` |
| **`12:20:11 am`** / `12:20:09 AM` (`14.3` tests) | `ApplicationTriggerTest` (fixed handler) | **`0` failures / `4` total** (`1.65 MB`) | Added `hiring150AtOnceClosesTheJob` (`0:02`); `ApplicationTrigger` `100%` (`4/4`), `ApplicationTriggerHandler` `95%` (`23/24`), `CandidateDuplicates` `0%` (`0/17`), `Overall` `60%` |
| **`12:21:29 AM`** (`14.3` bulk hire) | `executeAnonymous` (`Load Test%`) | **`Success`** (`1.01 MB`) | `SELECT Id FROM Application__c WHERE Candidate__r.Name LIKE 'Load Test%'` returned **`Rows:600`** and succeeded cleanly |

### Root Cause Analysis
- **Two main problems in the teammate's `closeFilledJobs`:**
  1. **SOQL inside the `for` loop (line 25):** queries `Job_Opening__c` once per hired application, hitting Salesforce's synchronous `100` SOQL query limit on a bulk hire.
  2. **DML inside the `for` loop (line 27):** runs `update job;` once per hired application, which hits the synchronous `150` DML statement limit (`1` bulk update + `150` trigger updates = `151`).
  *(It also removed the `oldMap.get(a.Id).Stage__c != 'Hired'` transition guard and `Set<Id>` deduplication, causing unnecessary repeat updates.)*
- **Why Day 13's tests did not catch it:**
  - `blocksASecondApplicationForTheSameJob` and `handles200ApplicationsAtOnce` only perform `insert` (`before insert`), so `closeFilledJobs` (`after update`) never runs in either test.
  - `hiringClosesTheJob` updates only `1` `Application__c` record to `Hired` (`1` SOQL query + `1` DML statement), staying well below the `100` / `150` synchronous limits.

### Regression Test Added (`ApplicationTriggerTest.apxc` — API Version `68`)
```apex
    @IsTest
    static void hiring150AtOnceClosesTheJob() {
        Job_Opening__c job = [SELECT Id FROM Job_Opening__c LIMIT 1];
        List<Candidate__c> people = new List<Candidate__c>();
        for (Integer i = 0; i < 150; i++) {
            people.add(new Candidate__c(
                Name = 'Hire ' + i,
                Email__c = 'hire' + i + '@example.com',
                Total_Experience__c = 1
            ));
        }
        insert people;
        List<Application__c> apps = new List<Application__c>();
        for (Candidate__c c : people) {
            apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
        }
        insert apps;

        List<Application__c> toHire = new List<Application__c>();
        for (Application__c a : apps) {
            toHire.add(new Application__c(Id = a.Id, Stage__c = 'Hired'));
        }
        Test.startTest();
        update toHire;
        Test.stopTest();

        Job_Opening__c updatedJob = [SELECT Status__c FROM Job_Opening__c WHERE Id = :job.Id];
        Assert.areEqual('Closed', updatedJob.Status__c);
    }
```

### Bonus — 3-Line Incident Note (TalentBridge)
1. **What failed:** Bulk-hiring 600 `Load Test%` applications failed at Line 25 with `System.LimitException: Too many SOQL queries: 101`, while all 3 existing Day 13 tests still passed.
2. **Root cause:** `closeFilledJobs` executed a SOQL query and a DML `update` inside the trigger's `for` loop (and dropped the `oldMap` check and `Set<Id>` deduplication), breaking synchronous governor limits on bulk updates.
3. **Prevention:** Restored the bulkified `Set<Id>` / single-update handler and added `hiring150AtOnceClosesTheJob` to mark 150 applications as `Hired` in a single update inside `Test.startTest()` / `Test.stopTest()`.

### What I Learned
A single-record happy-path test hides loop-based governor-limit bugs; every bulkified trigger update path needs a matching bulk regression test.

### Next
Ready for Day 15 🚀

### LinkedIn Proof
- [View Day 14 LinkedIn Post](https://lnkd.in/p/dvJ89wNQ)

**Day 14/30 Challenge Completed.**

---

## Day 15/30: Each Client Sees Only Its Own Jobs (OWD, Apex Managed Sharing & `with sharing`)

### Objective
Keep competing clients from seeing each other's open roles by setting `Job_Opening__c` Org-Wide Defaults to `Private`, creating a custom Apex Sharing Reason, mapping each client `Account` to its `Hiring_Manager__c`, sharing jobs in Apex via `JobSharing`, and verifying restricted access by logging in as the Hiring Manager user.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 26 and 27, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`15.1` OWD** | Setup > Sharing Settings | `Job Opening`: Internal `Private`, External `Private` (hierarchy checked); `Application`: `Controlled by Parent` |
| **`15.1` Apex Sharing Reason** | Classic > Create > Objects > `Job Opening` | Created **`Hiring Manager`** (`26/12/2026, 9:54 pm`, referenced as `Hiring_Manager__c` in Apex `RowCause`) |
| **`15.2` Account Lookup** | `Account.Hiring_Manager__c` (Lookup > `User`) | **Nimbus Software** assigned to `Hiring Manager`; **Orbit Fintech** left blank |
| **`15.3` Apex Class** | `JobSharing.apxc` (`with sharing`, API `68`) | Saved cleanly (lines `1` to `23`), using `Set<Id>`, `Map<Id, Account>`, `RowCause.Hiring_Manager__c`, and `Database.insert(shares, false)` |
| **`15.3` Execute Anonymous** | `JobSharing.shareWithHiringManagers([SELECT Id, Client__c FROM Job_Opening__c]);` | `12/26/2026, 11:08:19 PM`, `v68.0`, **`Success`** (`13.65 KB` log, `Rows:7` queried) |
| **`15.3` Share Table Check** | `SELECT ParentId, UserOrGroupId, AccessLevel, RowCause FROM Job_Opening__Share WHERE RowCause = 'Hiring_Manager__c'` | **`Total Rows: 2`**: `a00aj000045Bh37AAC` and `a00aj000045BhSvAAK` shared to `005aj00000jjWpqAAE` (`Read`) |
| **`15.3` Login Verification** | Logged in as `Hiring Manager (hiring.manager.pratham@talentbridge.sf30)` | `Job Openings > All` shows **`2 items`**: `Java Lead` and `Salesforce Developer` |

### Apex Class (`JobSharing.apxc`, API Version `68`)
```apex
public with sharing class JobSharing {
    public static void shareWithHiringManagers(List<Job_Opening__c> jobs) {
        Set<Id> clientIds = new Set<Id>();
        for (Job_Opening__c job : jobs) {
            clientIds.add(job.Client__c);
        }
        Map<Id, Account> clients = new Map<Id, Account>(
            [SELECT Id, Hiring_Manager__c FROM Account WHERE Id IN :clientIds]);
        List<Job_Opening__Share> shares = new List<Job_Opening__Share>();
        for (Job_Opening__c job : jobs) {
            Account client = clients.get(job.Client__c);
            if (client == null || client.Hiring_Manager__c == null) {
                continue;
            }
            shares.add(new Job_Opening__Share(
                ParentId = job.Id,
                UserOrGroupId = client.Hiring_Manager__c,
                AccessLevel = 'Read',
                RowCause = Schema.Job_Opening__Share.RowCause.Hiring_Manager__c));
        }
        Database.insert(shares, false);
    }
}
```

### Bonus: `with sharing` vs. `without sharing`
- **`with sharing`:** enforces the running user's record-level sharing rules; use for user-facing controllers, LWCs, and actions.
- **`without sharing`:** bypasses record-level sharing rules; use narrowly for system automation, rollups, or sharing managers needing cross-user access.
- Neither keyword automatically enforces object CRUD or FLS.

### One Problem Hit & Fixed
- **Apex Sharing Reasons missing in Lightning Object Manager:** switched to Salesforce Classic (`Setup > Create > Objects > Job Opening`) to create `Hiring Manager`, returned to Lightning, and queried `Job_Opening__Share` directly afterward since `Database.insert(shares, false)` does not throw a `DmlException` on partial failures.

### What I Learned
Layer record security: lock down with `Private` OWD first, then grant targeted access via Apex managed sharing so custom shares survive owner changes.

### LinkedIn Proof
- [View Day 15 LinkedIn Post](https://www.linkedin.com/posts/pratham-zodape_permiesintellisf30-salesforce-salesforcedeveloper-ugcPost-7543012439504859136-2qHl/)

### Next
Day 16 (Coming Soon...)

**Day 15 Challenge Completed.**

---

## Day 16/30: When Things Go Wrong (Custom Exceptions & Error Logging)

### Objective
Replace raw red technical errors with readable feedback and persistent diagnostics by creating a custom `Error_Log__c` object, implementing `ApplicationException`, `Logger` (`without sharing`), and `StageService` (`with sharing`), and testing two controlled failure paths.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 28, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`16.1` Custom Object** | `Error_Log__c` + `Error Logs` tab | Auto Number `LOG-{00000}` (Starting Number `1`); fields: `Source__c` (`Text(100)`), `Severity__c` (`Picklist`: `ERROR`, `WARN`, `INFO`), `Message__c` (`Long Text Area(32768)`) |
| **`16.2` Apex Classes** | Saved in order (`API v68`): `ApplicationException` -> `Logger` -> `StageService` | `ApplicationException.apxc` (1 line), `Logger.apxc` (8 lines, `without sharing`), `StageService.apxc` (21 lines, `with sharing`, returns `apps.size()` on success or `0` on `DmlException`); zero Problems |
| **`16.3` Test 1 (Wrong Stage)** | Execute Anonymous with `'Interviewing'` (`12/28/2026, 8:51:40 PM`) | `20:51:40:038` Debug Only: `Caught ApplicationException: Unknown stage: Interviewing` |
| **`16.3` Test 2 (Failed Save)** | Execute Anonymous on deleted Load Test record `a02aj00000noGADAA2` (`12/28/2026, 9:05:04 PM`) | `21:05:04:158` Debug Only: `moveAll returned: 0` |
| **`16.3` Error Log Record** | `Error Logs` tab (`LOG-00001`, `28/12/2026, 9:05 pm`) | `Source`: `StageService.moveAll`, `Severity`: `ERROR`, `Message`: `System.DmlException: Update failed. First exception on row 0 with id a02aj00000noGADAA2; first error: ENTITY_IS_DELETED, entity is deleted: []` (`Class.StageService.moveAll: line 14, column 1`) |

### Apex Classes (API Version `68`, creation order)

**1. `ApplicationException.apxc`**
```apex
public class ApplicationException extends Exception {}
```

**2. `Logger.apxc`**
```apex
public without sharing class Logger {
    public static void error(String source, Exception e) {
        insert new Error_Log__c(
            Source__c = source,
            Severity__c = 'ERROR',
            Message__c = e.getTypeName() + ': ' + e.getMessage() + '\n' + e.getStackTraceString());
    }
}
```

**3. `StageService.apxc`**
```apex
public with sharing class StageService {
    public static final Set<String> STAGES = new Set<String>{
        'Applied', 'Screening', 'Interview', 'Offered', 'Hired', 'Rejected'};

    public static Integer moveAll(Set<Id> applicationIds, String stage) {
        if (!STAGES.contains(stage)) {
            throw new ApplicationException('Unknown stage: ' + stage);
        }
        List<Application__c> apps = new List<Application__c>();
        for (Id appId : applicationIds) {
            apps.add(new Application__c(Id = appId, Stage__c = stage));
        }
        try {
            update apps;
            return apps.size();
        } catch (DmlException e) {
            Logger.error('StageService.moveAll', e);
            return 0;
        }
    }
}
```

### One Problem Hit & Fixed
- All 3 classes saved cleanly on the first run; the real trap is transaction rollback: rethrowing an exception after `Logger.error(...)` rolls back the entire transaction and wipes out `Error_Log__c` too. Catching `DmlException` inside `StageService.moveAll` and returning `0` kept `LOG-00001` committed instead of failing with an unhandled exception.

### Bonus: `without sharing` & Log Survival
- `Logger` is declared `without sharing` so error logs can be inserted regardless of which user triggers the failure.
- `LOG-00001` survives because `StageService.moveAll` catches the `DmlException` and returns `0`, letting the transaction commit rather than rolling back.

### What I Learned
Catch only what you can handle, log full details for developers, show users a clear message, and never swallow errors silently.

### LinkedIn Proof
- [View Day 16 LinkedIn Post](https://lnkd.in/p/dAkhknux)

### Next
Day 17 (Coming Soon...)

**Day 16 Challenge Completed.**

---

## Day 17/30: Settings the Client Can Change (Custom Metadata Types)

### Objective
Eliminate hard-coded recruiting limits so admins can adjust active application caps without developer edits by creating `Recruiting_Setting__mdt`, building a cached `RecruitingSettings` reader with safe defaults, and enforcing the rule inside `ApplicationTrigger`.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 29, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`17.1` Custom Metadata Type** | `Recruiting Setting` (`Recruiting_Setting__mdt`), `Visibility: Public` | Created `29/12/2026, 10:56 pm`; `Record Size: 177`; custom fields `Max_Active_Applications__c` (`Number(18, 0)`, `Upgradable`) and `Stale_After_Days__c` (`Number(18, 0)`, `Upgradable`) |
| **`17.1` Default Record** | `Label: Default`, `Recruiting Setting Name: Default` | Created `29/12/2026, 11:01 pm` with `Max Active Applications = 1`, `Stale After Days = 14` |
| **`17.2` Reader Class** | `RecruitingSettings.apxc` (`with sharing`, API `v68`, 14 lines) | `@TestVisible` static cache, `Recruiting_Setting__mdt.getInstance('Default')`, fallback defaults `(3, 14)`; zero Problems |
| **`17.3` Trigger Logic** | `ApplicationTriggerHandler.apxc` + `ApplicationTrigger.apxt` (API `v68`) | Added `limitActiveApplications` (lines `38-58`, class ends line `59`) using `AggregateResult` (`Stage__c NOT IN ('Hired', 'Rejected')`) and invoked it on line `4` after `blockDuplicates`; zero Problems |
| **`17.3` Test Job Opening** | `Admin Consultant` (`Orbit Fintech`, `Open`) | Created `29/12/2026, 11:08 pm` (`Applicant Count: 0`) |
| **`17.3` Test 1 (Limit `1`)** | New Application: `Arjun Reddy` on `Admin Consultant` (`Applied`) | Blocked with `This candidate already has 1 active applications (limit 1).` (`Applications (0)`) |
| **`17.3` Metadata Update** | Edited `Default` record in Setup (`29/12/2026, 11:10 pm`) | Changed `Max Active Applications` from `1` to `2` (`Stale After Days = 14`, no code changed) |
| **`17.3` Test 2 (Limit `2`)** | Retried Application save on `Admin Consultant` | Allowed cleanly; `Related` tab updated to `Applications (1)` with `APP-0606` |

### Apex Code (API Version `68`)

**`RecruitingSettings.apxc`**
```apex
public with sharing class RecruitingSettings {
    @TestVisible private static Recruiting_Setting__mdt cached;

    public static Recruiting_Setting__mdt current() {
        if (cached == null) {
            cached = Recruiting_Setting__mdt.getInstance('Default');
        }
        if (cached == null) {   // record missing: fall back to safe defaults
            cached = new Recruiting_Setting__mdt(
                Max_Active_Applications__c = 3, Stale_After_Days__c = 14);
        }
        return cached;
    }
}
```

**`ApplicationTriggerHandler.apxc` (added method)**
```apex
    public static void limitActiveApplications(List<Application__c> incoming) {
        Integer maxActive = RecruitingSettings.current().Max_Active_Applications__c.intValue();
        Set<Id> candidateIds = new Set<Id>();
        for (Application__c a : incoming) {
            candidateIds.add(a.Candidate__c);
        }
        Map<Id, Integer> active = new Map<Id, Integer>();
        for (AggregateResult row : [SELECT Candidate__c c, COUNT(Id) n FROM Application__c
                                    WHERE Candidate__c IN :candidateIds
                                    AND Stage__c NOT IN ('Hired', 'Rejected')
                                    GROUP BY Candidate__c]) {
            active.put((Id) row.get('c'), (Integer) row.get('n'));
        }
        for (Application__c a : incoming) {
            Integer count = active.containsKey(a.Candidate__c) ? active.get(a.Candidate__c) : 0;
            if (count >= maxActive) {
                a.addError('This candidate already has ' + count
                    + ' active applications (limit ' + maxActive + ').');
            }
            active.put(a.Candidate__c, count + 1);
        }
    }
```

**`ApplicationTrigger.apxt`**
```apex
trigger ApplicationTrigger on Application__c (before insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationTriggerHandler.blockDuplicates(Trigger.new);
        ApplicationTriggerHandler.limitActiveApplications(Trigger.new);

    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
    }
}
```

### One Problem & Fix
- Everything compiled and worked on the first run; the main edge cases are configuration pitfalls: the record API name must match `'Default'` exactly (otherwise `getInstance('Default')` returns `null` and silently falls back to `3`), and leaving `Max_Active_Applications__c` blank on an existing record would throw a null pointer on `.intValue()`. Keeping `Default` exact and populated avoided both.

### Bonus: Why `Default` Custom Metadata?
- Unlike a hard-coded constant in Apex, admins update `Default` directly in Setup without editing code, running tests, or redeploying.
- Unlike Custom Setting data rows (which are treated as data and do not deploy with metadata packages), Custom Metadata records deploy as metadata across orgs (sandbox/test org to production) and are visible in Apex tests without `SeeAllData=true`.

### What I Learned
To avoid hard-coding business rules, store configurable limits in Custom Metadata paired with safe fallback defaults in case a record is missing.

### LinkedIn Proof
- [View Day 17 LinkedIn Post](https://lnkd.in/p/daBqc-zY)

### Next
Day 18 (Coming Soon...)

**Day 17 Challenge Completed.**

---

## Day 18/30: Work in the Background (Queueable Apex)

### Objective
Calculate candidate profile scores asynchronously without blocking recruiter saves by adding `Profile_Score__c`, building `CandidateScoringJob` (`Queueable`), verifying a manual enqueue via `Apex Jobs`, and wiring `CandidateTrigger` (`after insert`) for automatic background scoring.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 30, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`18.1` Score Field** | `Profile Score` (`Profile_Score__c`) on `Candidate__c` | `Number(3, 0)` (25 pts each: Email, Phone, `Total_Experience__c > 0`, >= 1 `Application__c`) |
| **`18.1` Queueable Class** | `CandidateScoringJob.apxc` (`with sharing`, `API v68`) | `implements Queueable`; queries candidate fields + `Applications__r LIMIT 1`, sets `Profile_Score__c`, calls `update people;`; zero Problems |
| **`18.2` Manual Enqueue** | Execute Anonymous (`12/30/2026, 12:04:05 AM`) | `00:04:05:085` Debug Only: `Queued job 707aj00001e0AFx` |
| **`18.2` Apex Jobs Check** | `Setup > Apex Jobs` (`30/12/2026, 12:04 am`) | Job Type: `Queueable`, Status: `Completed`, Failures: `0`, Submitted By: `ZODAPE, PRATHAM`, Job ID: `707aj00001e0AFx` (`1` / `250,000` async ops, `0%`) |
| **`18.3` Trigger** | `CandidateTrigger.apxt` (`after insert` on `Candidate__c`) | Enqueues `new CandidateScoringJob(Trigger.newMap.keySet())` |
| **`18.3` Auto-Score Test** | New Candidate `Rz` (`30/12/2026, 12:09 am`) | `Email`: `rz@example.com`, `Phone`: `9874563215`, `Total Experience`: blank -> `Profile Score = 50` after refresh |
| **`Bonus` Test Class** | `CandidateScoringJobTest.apxc` (`@IsTest`, `API v68`, `TestRun @ 12:13:03 am`) | `scoresCandidateInBackground` passed `1/1` (`0:00`, `0` failures), asserting `75`; coverage: `CandidateScoringJob` `94%` (`16/17`), `CandidateTrigger` `100%` (`1/1`), `Overall` `13%` |

### Apex Code (API Version `68`)

**`CandidateScoringJob.apxc`**
```apex
public with sharing class CandidateScoringJob implements Queueable {
    private final Set<Id> candidateIds;

    public CandidateScoringJob(Set<Id> candidateIds) {
        this.candidateIds = candidateIds;
    }

    public void execute(QueueableContext context) {
        List<Candidate__c> people = [SELECT Id, Email__c, Phone__c, Total_Experience__c,
                                     (SELECT Id FROM Applications__r LIMIT 1)
                                     FROM Candidate__c WHERE Id IN :candidateIds];
        for (Candidate__c c : people) {
            Integer score = 0;
            if (String.isNotBlank(c.Email__c)) {
                score += 25;
            }
            if (String.isNotBlank(c.Phone__c)) {
                score += 25;
            }
            if (c.Total_Experience__c != null && c.Total_Experience__c > 0) {
                score += 25;
            }
            if (!c.Applications__r.isEmpty()) {
                score += 25;
            }
            c.Profile_Score__c = score;
        }
        update people;
    }
}
```

**`CandidateTrigger.apxt`**
```apex
trigger CandidateTrigger on Candidate__c (after insert) {
    System.enqueueJob(new CandidateScoringJob(Trigger.newMap.keySet()));
}
```

**`CandidateScoringJobTest.apxc` (Bonus)**
```apex
@IsTest
private class CandidateScoringJobTest {
    @IsTest
    static void scoresCandidateInBackground() {
        Candidate__c c = new Candidate__c(
            Name = 'Queueable Test',
            Email__c = 'queueable@test.com',
            Phone__c = '9999999999',
            Total_Experience__c = 2
        );
        insert c;

        Test.startTest();
        System.enqueueJob(new CandidateScoringJob(new Set<Id>{ c.Id }));
        Test.stopTest();

        Candidate__c result = [SELECT Profile_Score__c FROM Candidate__c WHERE Id = :c.Id];
        Assert.areEqual(75, result.Profile_Score__c.intValue());
    }
}
```

### One Problem & Fix
- Everything compiled and executed cleanly on the first run; the key design trap is recursion. Because `CandidateScoringJob.execute()` runs `update people;`, putting `CandidateTrigger` on `after update` would cause the job's own save to re-fire the trigger and chain duplicate jobs repeatedly. Keeping the trigger strictly on `after insert` prevents that loop.

### Bonus: `after insert` vs. `after update`
- `CandidateTrigger` runs only on `after insert` because `CandidateScoringJob` updates `Candidate__c` to write `Profile_Score__c`; firing on `after update` would trigger an unwanted async recursion loop.
- `CandidateScoringJobTest` wraps `System.enqueueJob(...)` between `Test.startTest()` and `Test.stopTest()` so asynchronous execution finishes before `Assert.areEqual(75, ...)` checks the saved score.

### What I Learned
Move scoring and future external callouts into Queueable Apex so recruiter saves stay fast while background work finishes reliably.

### LinkedIn Proof
- [View Day 18 LinkedIn Post](https://lnkd.in/p/d9eskidj)

### Next
Day 19 (Coming Soon...)

**Day 18 Challenge Completed.**

---

## Day 19/30: The Night Shift (Batch & Scheduled Apex)

### Objective
Automatically flag untouched active applications every night by adding `Is_Stale__c`, building `StaleApplicationBatch` (`Database.Batchable<SObject>` + `Schedulable`) powered by `RecruitingSettings`, verifying an immediate batch run, and scheduling it for 2:00 AM daily.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 30, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`19.1` Stale Flag** | `Is Stale` (`Is_Stale__c`) on `Application__c` | `Checkbox` added to Object Manager and page layout (`Developer Edition`) |
| **`19.2` Batch & Schedule Class** | `StaleApplicationBatch.apxc` (`with sharing`, `API v68`) | Implements `Database.Batchable<SObject>, Schedulable`; reads `Stale_After_Days__c` from `RecruitingSettings.current()`; zero Problems |
| **`19.3` Manual Batch Run** | `Stale After Days = 0`, ran `Database.executeBatch(..., 200)` | `Apex Jobs` (`30/12/2026, 9:58 pm`): `Batch Apex`, `Completed`, `1/1` batches, `0` failures, Job ID `707aj00001eHZxx` (`0%` async ops banner) |
| **`19.3` Record Verification** | Opened `APP-0606` (`Admin Consultant`, `Arjun Reddy`, `Applied`) | `Is Stale` checked; `Last Modified By: PRATHAM ZODAPE, 30/12/2026, 9:58 pm` |
| **`19.3` Metadata Restore** | `Recruiting Setting` > `Default` (`30/12/2026, 10:01 pm`) | `Max Active Applications = 2`, `Stale After Days = 14` restored |
| **`19.3` Nightly Schedule** | `System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());` | `Scheduled Jobs`: `Nightly stale check`, Submitted `30/12/2026, 10:01 pm`, Next Scheduled Run `31/12/2026, 2:00 am`, Cron Trigger ID `08eaj00001KfRQ4` |
| **`Bonus` Weekday Cron Check** | `System.schedule('Weekday 7 AM test', '0 0 7 ? * MON-FRI', new StaleApplicationBatch());` | `Scheduled Jobs` (`2%` / `100` during check): `Weekday 7 AM test`, Submitted `30/12/2026, 10:08 pm`, Next Scheduled Run `31/12/2026, 7:00 am` (Thu), Cron Trigger ID `08eaj00001KeZuS` |
| **`19.3` Cleanup Check** | Deleted `Weekday 7 AM test` from `Scheduled Jobs` | `1%` (`1` of `100` scheduled Apex jobs); only `Nightly stale check` (`08eaj00001KfRQ4`) remained active |

### Apex Code (API Version `68`)

**`StaleApplicationBatch.apxc`**
```apex
public with sharing class StaleApplicationBatch
        implements Database.Batchable<SObject>, Schedulable {

    public Database.QueryLocator start(Database.BatchableContext context) {
        Integer days = RecruitingSettings.current().Stale_After_Days__c.intValue();
        Datetime cutoff = Datetime.now().addDays(-days);
        return Database.getQueryLocator([
            SELECT Id FROM Application__c
            WHERE Stage__c NOT IN ('Hired', 'Rejected')
            AND Is_Stale__c = false AND LastModifiedDate <= :cutoff]);
    }

    public void execute(Database.BatchableContext context, List<Application__c> scope) {
        for (Application__c a : scope) {
            a.Is_Stale__c = true;
        }
        update scope;
    }

    public void finish(Database.BatchableContext context) {
        System.debug('Stale application check finished');
    }

    public void execute(SchedulableContext context) {
        Database.executeBatch(new StaleApplicationBatch(), 200);
    }
}
```

**Execute Anonymous (Test & Schedule)**
```apex
// Run immediately (with Stale After Days temporarily set to 0)
Database.executeBatch(new StaleApplicationBatch(), 200);

// Schedule nightly at 2:00 AM (after resetting Stale After Days back to 14)
System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());
```

### One Problem & Fix
- Salesforce cron expressions tripped me up initially: you cannot set both Day of Month (slot 4) and Day of Week (slot 6) together. Using `?` as the "ignore" placeholder in the unused slot clarified both schedules, along with restoring `Stale After Days` back to `14` after testing with `0` and removing the temporary weekday test job.

### Bonus: Cron Expression Breakdown
- `0 0 2 * * ?`:
  - `0` seconds, `0` minutes, `2` AM (hour), `*` every day of month, `*` every month, `?` ignore day of week.
- Every weekday at 7:00 AM: `0 0 7 ? * MON-FRI` (`?` replaces `*` in Day of Month because `MON-FRI` is specified in Day of Week). Verified live in `Scheduled Jobs` (`08eaj00001KeZuS`, Next Scheduled Run `31/12/2026, 7:00 am`) before deleting the test job.

### What I Learned
Use Batch Apex for high-volume or recurring processing (up to 50 million records, 200 per batch by default) and pair it with Schedulable Apex for automated nightly runs.

### LinkedIn Proof
- [View Day 19 LinkedIn Post](https://lnkd.in/p/d73kQSYM)

### Next
Day 20 (Coming Soon...)

**Day 19 Challenge Completed.**

---

## Day 20/30: Talking to Other Systems (HTTP Callouts, JSON & Mock Tests)

### Objective
Look up a candidate's city and state from India Post's public PIN code API via HTTP GET callout, parse the untyped JSON response, update a `Candidate__c` record, and test both success and failure branches offline with `HttpCalloutMock`.

### What I Built & Verified
Configured and verified in `orgfarm-7daa66e733-dev-ed.develop.my.salesforce.com` (`prathamz.talentbridge@sf30.dev`, API Version `68`) on December 31, 2026.

| Step | Configuration / Action | Verified Result |
| :--- | :--- | :--- |
| **`20.1` Candidate Fields** | `PIN Code`, `City`, `State` on `Candidate__c` | `PIN_Code__c` (`Text(6)`), `City__c` (`Text(80)`), `State__c` (`Text(80)`) added (`11 Items`, `Developer Edition`) |
| **`20.1` Remote Site Setting** | `Setup > Security > Remote Site Settings` | `PostalPinCode`, URL `https://api.postalpincode.in`, `Active` checked (`31/12/2026, 2:45 pm`) |
| **`20.2` Callout Service** | `PinCodeService.apxc` (`with sharing`, `API v68`) | `GET` callout (`10000` ms timeout), `EncodingUtil.urlEncode`, `JSON.deserializeUntyped`, custom `PinCodeException`; zero Problems |
| **`20.2` Live Debug Lookup** | Execute Anonymous (`500081`) before DML | `Log @12/31/2026, 2:49:08 PM` (`Debug Only`): `{city=Hyderabad, state=Telangana}` |
| **`20.2` Record Update** | Updated Candidate `Arjun Reddy` (`arjun.reddy@example.com`) | `PIN Code = 500081`, `City = Hyderabad`, `State = Telangana` (`Last Modified: 31/12/2026, 2:49 pm`) |
| **`20.3` + `Bonus` Mock Tests** | `PinCodeServiceTest.apxc` (`HttpCalloutMock`, `API v68`) | `TestRun @ 2:53:48 pm`: `returnsCityAndState` and `throwsForUnknownPin` passed (`2/2`, `0` failures); `PinCodeService` coverage `94%` (`17/18` lines) |

*(The single uncovered line in `PinCodeService` is likely the non-200 HTTP status exception branch.)*

### Apex Code (API Version `68`)

**`PinCodeService.apxc`**
```apex
public with sharing class PinCodeService {
    public class PinCodeException extends Exception {}

    public static Map<String, String> lookup(String pinCode) {
        HttpRequest req = new HttpRequest();
        req.setEndpoint('[https://api.postalpincode.in/pincode/](https://api.postalpincode.in/pincode/)'
            + EncodingUtil.urlEncode(pinCode, 'UTF-8'));
        req.setMethod('GET');
        req.setTimeout(10000);
        HttpResponse res = new Http().send(req);
        if (res.getStatusCode() != 200) {
            throw new PinCodeException('PIN service returned ' + res.getStatusCode());
        }
        List<Object> body = (List<Object>) JSON.deserializeUntyped(res.getBody());
        Map<String, Object> first = (Map<String, Object>) body[0];
        List<Object> offices = (List<Object>) first.get('PostOffice');
        if (offices == null || offices.isEmpty()) {
            throw new PinCodeException('Unknown PIN code: ' + pinCode);
        }
        Map<String, Object> office = (Map<String, Object>) offices[0];
        return new Map<String, String>{
            'city' => (String) office.get('District'),
            'state' => (String) office.get('State')
        };
    }
}
```

**`PinCodeServiceTest.apxc`**
```apex
@IsTest
private class PinCodeServiceTest {
    private class Mock implements HttpCalloutMock {
        public HttpResponse respond(HttpRequest req) {
            HttpResponse res = new HttpResponse();
            res.setStatusCode(200);
            res.setBody('[{"Status":"Success","PostOffice":'
                + '[{"District":"Hyderabad","State":"Telangana"}]}]');
            return res;
        }
    }

    private class UnknownPinMock implements HttpCalloutMock {
        public HttpResponse respond(HttpRequest req) {
            HttpResponse res = new HttpResponse();
            res.setStatusCode(200);
            res.setBody('[{"Status":"Error","Message":"No records found","PostOffice":null}]');
            return res;
        }
    }

    @IsTest
    static void returnsCityAndState() {
        Test.setMock(HttpCalloutMock.class, new Mock());
        Map<String, String> place = PinCodeService.lookup('500081');
        Assert.areEqual('Hyderabad', place.get('city'));
        Assert.areEqual('Telangana', place.get('state'));
    }

    @IsTest
    static void throwsForUnknownPin() {
        Test.setMock(HttpCalloutMock.class, new UnknownPinMock());
        try {
            PinCodeService.lookup('000000');
            Assert.fail('Expected PinCodeException to be thrown');
        } catch (PinCodeService.PinCodeException e) {
            Assert.isTrue(e.getMessage().contains('Unknown PIN code'));
        }
    }
}
```

### One Problem & Fix
- Salesforce forbids HTTP callouts after uncommitted DML in the same transaction, and Apex tests cannot call real external endpoints. Ran `PinCodeService.lookup('500081')` before updating `Arjun Reddy`, and used `HttpCalloutMock` to verify both success and `PostOffice:null` failure branches offline.

### Bonus: Named Credentials vs. Remote Site Settings
- Named Credentials (paired with External Credentials) encrypt keys/passwords outside Apex, auto-handle auth headers and OAuth token refresh, use `callout:Name` across environments, and replace separate Remote Site Settings.

### What I Learned
Use `HttpCalloutMock` to test integrations offline across one success case and failure branches (`94%` / `17/18` lines covered on `PinCodeService`).

### LinkedIn Proof
- [View Day 20 LinkedIn Post](https://lnkd.in/p/dpj-aU76)

### Next
Day 21 (Coming Soon...)

**Day 20 Challenge Completed.**
