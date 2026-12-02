# Sankalp 2.0 — Consolidated OYMS Module Specification

This specification combines the supplied Scouts Info India / troop-app screenshots with the Sankalp form workflow and the OYMS requirements discussed previously. It is a school-unit management workspace, not an official BSG or KVS portal.

## Product principles

- One responsive portal with a public information page and a separate secure leader login.
- Keep the existing purple KVS/Samagam-inspired OYMS theme; use only approved BSG, KVS, PM SHRI and school-unit artwork supplied by the owner.
- Do not display the school identity on the public landing page; show authorised unit details after sign-in.
- Regular Scouts/Guides are member records, not login accounts. Only authorised leaders and administrators sign in.
- Preserve existing records. Archive/disable records rather than hard-delete them.
- Keep OYMS member progression and CBT exam eligibility as separate workflows.
- Never claim that a screen is operational until its database action, access policy and end-to-end test are complete.

## Access roles

1. **Super Admin** — portal configuration, role/account creation, homepage slides, notices, final approvals, audit review and controlled record-unfreeze decisions.
2. **Admin** — member verification, BSG UID checks, unit/patrol setup, attendance oversight, reports and approved operational corrections.
3. **Troop / Company / Pack / Flock Leader** — manages only the assigned unit, leader records, patrols/sixes, member submissions, attendance and monthly continuation.
4. **Patrol Leader / Sixer** — manages only the assigned patrol/six; completes their own leader profile, adds member records, enters URNs, and submits attendance/monthly updates.

Role names should be configurable by section. No public self-registration and no member password/login should be shown in the normal login selector.

## Sankalp registration workflow

## Sankalp registration form — exact field order confirmed by user

The form is entered by the Patrol Leader. The Patrol Leader's own record is entered first and is assigned the first URN in that patrol.

### 1. Existing identifiers
- Existing BSG UID number (separate from URN; allow **Not Known / Pending** until supplied).
- Existing seven-digit Login ID (allow **Not Known / Pending**; Patrol Leader may enter it if already known, otherwise Troop/Company Leader or Admin assigns it).
- URN number: first record in each patrol is the Patrol Leader, ending in **S-01**. Subsequent records increment **S-02**, **S-03**, etc. If patrol name is part of the naming convention, format as **PANTHER-S-01**, **PANTHER-S-02**. Keep the short form **S-01** where the unit does not use a patrol-name prefix. Prevent duplicates within the unit and never reuse a retired URN.
- Member type: prefill from the leader/member role already selected (for example, a Patrol Leader's member type is automatically set to Scout); show the applicable existing type and do not ask the user to re-enter it unnecessarily.

### 2. Personal details
- First Name — required.
- Middle Name — optional.
- Last Name — required.
- Nickname — optional.
- Date of Birth — required.
- Gender — required.
- Blood Group — user requests required; restrict visibility to authorised roles because it is sensitive personal information.

### 3. Parent / guardian details
- Father's Full Name — required.
- Father's Occupation — optional.
- Mother's Full Name — required.
- Mother's Occupation — optional.

### 4. Address details
- Residential Address — user requests this section.
- Town / Village — required.
- District — required.
- State — required.
- PIN Code — required and format-validated.

### 5. Contact details
- Primary Contact Number — required.
- WhatsApp Number — required.
- Alternative Contact Number — optional.
- Emergency Contact Number — required.
- Emergency Contact Person Relationship — required.
- Email ID — optional unless the administrator establishes a valid need; display the instruction **“Please double-check the email ID. Ask the parent/guardian to verify it once again.”**
- Do not add a separate contact-verification step.

### 6. Aadhaar privacy safeguard
The user requested Aadhaar Number as a compulsory field. Because this form may contain children's data, do not make Aadhaar mandatory or collect/store the full Aadhaar number in this portal without a documented legal/official requirement, parent/guardian notice and an approved secure handling process. For the initial implementation, omit the field or make it optional with restricted access only after the organisation approves the purpose. Never display Aadhaar in directory views, reports, exports or ordinary leader screens.

### 7. Form scope
The user explicitly requested only the fields above for this form. Do not add photo, class, progression, joining date, investiture date, document upload, or contact-verification fields to this particular registration form. Those can remain separate modules if later required.

### 8. Member login issuance
Every member receives an individual seven-digit Login ID. The Patrol Leader enters it if known; otherwise it remains pending for the Troop/Company Leader or Admin to issue. Every member's BSG UID is also recorded separately. After an authorised leader/admin issues both identifiers, the initial password may be the BSG UID, with a mandatory password change at first login. Store only a secure password hash; never store the UID as plaintext password material.


### A. Leader profile
Collect the leader's name, contact details, section, unit, patrol/six, role/designation, joining date, and optional photograph. Collect only personal data genuinely needed for administration. Aadhaar should not be collected in this local portal unless a documented official requirement and approved secure process are provided. Blood group should be optional and access-restricted if there is a genuine safety reason.

### B. Member record
Capture full name, parent/guardian name, date of birth, section, class/section, contact details where appropriate, unit, patrol/six, joining date, investiture date, current progression, membership status and optional photo/document uploads. BSG UID is a separate field and may initially be marked **UID not yet known**. Keep URN separate from BSG UID.

### C. URN register
Generate or enter a unique patrol-specific URN (for example, PATROL-01). Prevent duplicates within the institution and preserve URN history when a member moves patrols.

### D. Review states
Draft → Submitted → Under Review → Needs Correction / Verified → OYMS Update Pending → Verified by Admin / Final Approved. A rejection or correction request must include a reason. Submitted records lock; a leader requests unfreeze and an authorised Admin/Super Admin decides. Keep an immutable audit trail of who changed what and when.

### E. Monthly census
Provide an April–March academic/Scout year view, monthly Continue / Left status, mandatory reason for Left, patrol-wise totals, unit totals, pending submissions and downloadable reports. Keep historical membership snapshots so previous months do not change when a member transfers or leaves.

## Modules to build

### 1. Dashboard
Role-specific summary cards: total members, Scouts/Guides/Cubs/Bulbuls, active units, patrols/sixes, pending verification, UID pending, attendance today, monthly continuation due, upcoming events and recent notices.

### 2. Member directory
Search by name, URN and BSG UID; filters for section, unit, patrol, age/class, status and progression; member detail page; safe profile correction workflow; patrol transfer history; CSV/PDF export restricted to authorised roles.

### 3. Unit and patrol management
Create/edit/archive units and patrols; configurable Troop/Company/Pack/Flock and Patrol/Six labels; assign leaders; manage unassigned members; transfer members without deleting their history; prevent leaders from seeing or editing outside their assigned scope.

### 4. Attendance
Create a meeting/event/camp session with title, date, unit and optional patrol. Show the selected patrol's member list with one-tap Present / Absent / Late / Excused controls and a Save action. Prevent duplicate member entries in the same session. Allow authorised correction with audit history.

### 5. Attendance reports
Meeting/date selector; patrol-wise Present, Absent, Late, Excused and Total columns; unit-wide totals; member attendance history; monthly and event-wise summaries; print/PDF/CSV export. Match the supplied screenshot's compact table layout.

### 6. Progression and badges
Member advancement timeline with badge artwork, completion percentage, evidence, assessment status, assessor, completion date and remarks. Show Pravesh, Pratham Sopan, Dwitiya Sopan, Tritiya Sopan and applicable awards for the selected section. Do not mark a level complete merely because a percentage is entered. Keep a requirement checklist and evidence review. Use official programme requirements supplied by authorised leaders; do not invent BSG assessment criteria.

### 7. Activities, events and digital logbooks
Annual April–March calendar; activity/event notices; participation lists; attendance link; member learning reflections; evidence attachments; achievements and service records; event/camp history.

### 8. Notices, announcements and message centre
Admin/Super Admin notices with audience targeting (whole unit, section, troop/company, patrol/six or selected leaders), publish/expiry dates, read receipts and pinned urgent notices. Keep an internal announcement feed; do not expose personal contact details publicly.

### 9. Court of Honour and meeting records
Meeting date, attendance, agenda, minutes, decisions, responsible person and due date. Searchable history and PDF print view.

### 10. Verification and audit centre
Separate queues for new submissions, UID pending, correction requested, frozen records and final approvals. Show field-level change history and the approving officer. No silent overwrites.

### 11. Reports and census
Member strength by section/unit/patrol, age/class distribution, BSG UID completion, monthly Continue/Left, attendance, progression, event participation, pending verification and export history.

### 12. CBT integration
Keep CBT exams, assignments, admit cards, exam windows, retests and published results in their own module. Link candidates to OYMS member records using a verified stable identifier (prefer BSG UID; use a controlled linking queue where it is missing). Do not copy marks manually into progression. CBT progression options must exclude Rashtrapati as previously specified. Keep CBT's current database and records untouched until a tested migration/backup plan is approved.

### 13. LMS and certificates — future phase
Course catalogue, lessons/resources, learner progress, completion checks, certificates and downloadable learning history. Certificate eligibility should follow the agreed both-completion rule (CBT + LMS) only where the relevant course/exam is configured that way.

### 14. Homepage and portal settings
Super Admin-managed slides (image/video), captions, links, order, publish/unpublish and delete confirmation; circulars; contact/help instructions; portal version; role titles; unit branding. Public page should contain useful links and the CBT link but no private school/member details.

## Security, privacy and reliability requirements

- Enforce role and institution/unit/patrol scope in Supabase Row Level Security; hiding a button is not security.
- Keep service-role secrets server-side only. Browser code may use only the publishable/anon key with strict RLS.
- Use MFA for Super Admin where available; strong passwords and account disable/revoke controls for all leaders.
- No member accounts by default; remove member login UI only after confirming no existing member workflow depends on it.
- Keep private photos/forms in a private storage bucket with signed access, file-type checks and size limits.
- Minimise children's personal data; restrict exports and log every export. Avoid collecting Aadhaar or other highly sensitive identifiers without a documented necessity.
- Back up the database before schema changes or any CBT/OYMS consolidation. Test migrations on a development copy first.
- Provide loading, empty, success and clear error states; test on Android mobile and desktop.

## Current implementation notes (checked 2 December 2026)

- The connected GitHub workspace exposes `PMSKVOFMK/BSG-OYMS-40-KV-OF-MEDAK` and the CBT repository; a separate repository named `BSG-OYMS-Portal` was not visible in the connected account.
- The OYMS repository's `index.html` already contains several module shells, a public slideshow, a leader/member role selector and a member-login path. The member-login path conflicts with the latest leader-only access decision and should be removed only after confirming account/data dependencies.
- The OYMS Supabase project already has institutions, user profiles, units, patrols, members, attendance sessions/records, notices, patrol responses and homepage slide tables. The OYMS member/attendance tables currently show zero rows; four homepage slides exist.
- The CBT application is connected to a separate Supabase project containing existing profiles, exams, questions and LMS content. Do not merge, reset or overwrite it as part of the UI work. A shared database migration needs a tested backup, schema mapping, RLS review and identity-linking plan.
- Several visible OYMS pages are currently placeholders or preview-only; a visible form is not proof of persistence. Each module must be wired to the schema and tested before it is described as complete.

## Suggested build order

1. Confirm repository/production target and create a rollback point.
2. Finalise roles and secure RLS; remove member login path after dependency review.
3. Finish leader/member/URN registration, verification and monthly census.
4. Wire member directory, unit/patrol management and transfers.
5. Implement attendance marking and reports using the existing OYMS attendance tables.
6. Add progression evidence, events/logbooks, notices and Court of Honour.
7. Add report exports and audit views.
8. Plan CBT identity linking and any shared-database migration separately.
9. Build LMS/certificate phase after CBT and OYMS data paths are stable.

## Official references checked

- BSG OYMS Circular 124/2021: membership registration and BSG UID importance, and official training links for State, District, Local Association, Group and Unit levels: https://www.bsgindia.org/images/circulars/Circular%20No.%20124%20-%20Modules%20for%20OYMS.pdf
- BSG Circular 51/2024: BSG UID and progression/award timing context: https://www.bsgindia.org/upload/65f27d0de1cc2.pdf
- BSG official website and circulars: https://www.bsgindia.org/


## Latest dashboard and access clarification — 2 December 2026

This section records the later decisions and supersedes conflicting earlier access statements above.

### Login roles and dashboards

1. **Super Admin Dashboard**
   - Global portal settings, homepage slideshow, role/account administration, notices, final approvals, audit logs, backup/health overview and controlled record-unfreeze decisions.
   - Full institution-wide control, subject to secure backend permissions.

2. **Admin / Group Dashboard**
   - Group-level member and unit oversight, leader assignments, verification queues, BSG UID follow-up, attendance oversight, monthly continuation, reports and approved corrections.
   - Scope limited to the groups assigned to that administrator.

3. **District Dashboard (additional level)**
   - Retained as an additional role only where an authorised District Administrator is appointed.
   - District-wise unit/member strength, pending verification, UID completion, monthly continuation, attendance summaries, progression summaries, events/notices and district reports.
   - Read/management scope limited to the assigned district; no access to other districts or unrestricted sensitive personal data.

4. **Unit Dashboard**
   - Troop / Company / Pack / Flock Leader workspace.
   - Manage assigned unit, unit profile, patrols/sixes, leader assignments, member submissions, member directory, attendance, monthly continuation, activities, progression review, notices and unit reports.
   - Cannot access another unit's records.

5. **Patrol / Sixer Dashboard**
   - Patrol Leader / Sixer workspace.
   - Manage assigned patrol/six only; enter member registration records, maintain URNs, submit monthly continuation and attendance, view correction requests and track submission status.
   - Cannot view or edit other patrols/sixes.

6. **Member Login — My Member Dashboard**
   - Later user decision: members are to have an individual login. This supersedes the earlier leader-only login statement.
   - Members can view their own profile and membership details, view/download their ID card, view/download issued certificates, see assigned CBT exams and admit cards, view results after publication, open LMS courses/resources, track learning progress and access eligible downloadable learning certificates.
   - Members can edit only permitted profile fields; they cannot view other members' records or administrative screens.

### Member dashboard sections

- My Profile
- My ID Card — view/download
- My Certificates — view/download certificates already issued
- My Examinations — assigned exams and admit cards
- My Results — visible after the configured publication date
- My LMS — course catalogue, lessons/resources and progress
- My Learning Certificates — available when the configured completion conditions are met; the agreed default eligibility rule is CBT + LMS completion where applicable
- Account Settings — password change and permitted profile corrections

### Common role-dashboard modules

Dashboard summary cards should be calculated only from the user's permitted scope. Relevant cards include member strength by section, active units/patrols, pending verification, BSG UID pending, attendance summaries, monthly continuation due, upcoming events and recent notices. Higher-level dashboards aggregate lower-level summaries; lower-level roles cannot browse upward or sideways beyond their assigned scope.

### Important implementation status

This is the agreed functional structure, not a claim that every dashboard or member feature is already implemented. The current repository still needs the dashboard routing, district role and permissions, member ID card/certificate/LMS pages, and secure data integrations to be built and tested. Existing OYMS and CBT databases must remain intact during this work.
