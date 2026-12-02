# SANKALP OYMS 2.0 — Dashboard Expansion & Protection Plan

Prepared: 2 December 2026

This plan expands the existing dashboard using ideas verified from World Scouting (WOSM), The Bharat Scouts and Guides (BSG) OYMS circulars, and standard school-management workflows. It is an independent school-unit portal and must not be presented as an official WOSM, BSG or KVS platform.

## 1. Dashboard protection and security — essential

- Enforce role permissions in Supabase Row Level Security (RLS), not merely by hiding navigation items.
- Scope every query and mutation by institution, district, group/unit and patrol/six as applicable.
- Use least-privilege roles; separate read, create, edit, approve, export and delete permissions.
- Keep service-role secrets server-side; browser code may use only the publishable key with strict RLS.
- Require strong passwords; enable MFA for Super Admin and administrators where available; support account suspension, session revocation and password reset.
- Record audit events for sign-in, failed sign-in, record creation/edit, approval/rejection, transfer, export, permission change and sensitive-record access.
- Keep immutable history for membership, patrol transfers, progression, attendance and approvals. Archive rather than hard-delete operational records.
- Add backup status, last successful backup, database health and failed-job indicators to the Super Admin overview. Do not expose secrets or raw database diagnostics to ordinary roles.
- Protect children’s information: collect the minimum necessary, restrict guardian/contact/health details to approved roles, mask sensitive values, log exports and avoid public directory exposure.
- Do not collect Aadhaar by default. Any future collection requires a documented lawful/official purpose, guardian notice and an approved secure process.
- Provide safe incident reporting with restricted case access, confidentiality, designated responsible adults and clear escalation procedures. Never show incident details in general dashboards.
- Add activity/event risk-assessment and emergency-contact readiness checklists. Keep sensitive response plans restricted to authorised adults.
- Validate uploads (type, size, storage permissions); use private buckets and short-lived signed links for private documents.
- Add confirmation for destructive or irreversible actions, approval workflow for unlocking records and clear error/empty/loading states.

## 2. Recommended dashboard structure

### Super Admin
- Portal overview: total members, active groups/units, patrols/sixes, leader accounts, pending approvals and monthly census status.
- User and role administration; role assignment history; account disable/revoke.
- Institution, district, group and unit configuration.
- Homepage slideshow, banners, notices, circulars and portal links.
- Verification/approval centre and controlled record-unfreeze queue.
- Audit log, export log, security alerts and backup/health status.
- System configuration, academic/Scout year, role labels and data-retention settings.

### Admin / Group
- Group-wise member and unit overview.
- Leader appointments and transfers; member verification and BSG UID follow-up.
- Attendance and monthly Continue/Left review.
- Progression, badges, activities, camps and event oversight.
- Group notices, document/circular library and reports.
- Correction approvals and scoped export tools.

### District Administrator (optional appointment)
- District-only dashboard with unit/member totals, leader coverage, pending verification, UID completion, monthly continuation, attendance and progression summaries.
- District events/notices and district reports.
- No cross-district browsing and no unrestricted access to personal or safeguarding records.

### Unit Leader
- Unit overview, troop/company/pack/flock records and patrol/six management.
- Leader appointments, member directory, registration review and transfers.
- Attendance, monthly census, progression review, activities/camps, event calendar and unit notices.
- Unit reports and pending actions.

### Patrol Leader / Sixer
- Assigned patrol/six member list only.
- Member registration drafts, URN register and submission status.
- Attendance and monthly continuation submissions.
- Activity participation, patrol meeting notes and correction requests.
- No access to other patrols or administrative personal-data fields.

### Member / Scout / Guide (if individual member login is enabled)
- My Profile, permitted profile corrections, My ID Card, My Certificates.
- My Examinations, admit cards and results after publication.
- My LMS courses, learning progress and eligible certificates.
- My activities, badges/progression and personal logbook.
- Only the member’s own information; no other member directory.

## 3. Functional modules to include

1. **Membership & registration:** section/category, guardian details where necessary, BSG UID, distinct Login ID and URN, unit/patrol assignment, membership status and controlled corrections.
2. **Member directory:** search, filters, member detail, duplicate checks, archived records and transfer history.
3. **Units, groups and patrols/sixes:** create/edit/archive, configurable naming, leader assignment, unassigned-member queue and transfer workflow.
4. **Monthly census:** April–March cycle, Continue/Left, mandatory leaving reason, monthly snapshots, late submission and approval status.
5. **Attendance:** meeting/event/camp sessions; Present/Absent/Late/Excused; duplicate prevention; corrections with audit trail.
6. **Progression & badges:** personal progression timeline, requirement checklist, evidence, assessor, completion date and remarks. Use only approved official requirements; never invent assessment criteria or award completion from a percentage alone.
7. **Youth programme planner:** annual plan, learning objectives, age/section-appropriate activities, Scout Method reflections, team/patrol participation and community-service projects.
8. **Activities, camps & events:** calendar, registration/participant list, consent checklist, attendance, risk checklist, post-event report and photo permissions.
9. **Adult volunteers & training:** leader directory, role/designation, appointment history, training courses, course attendance, competency records and renewal reminders. Keep this distinct from youth-member progression.
10. **Safe from Harm / safeguarding:** restricted reporting route, designated coordinator, confidential case workflow, response status, training completion and policy acknowledgements. Only specifically authorised safeguarding personnel can access case details.
11. **Safety & event readiness:** event risk assessment, emergency plan checklist, first-aid/medical readiness confirmation, supervision plan and incident reporting. Do not expose sensitive plans broadly.
12. **Parent/guardian communication:** approved notices, event information, consent requests, read receipts and contact-update requests. Do not expose private phone/email details to other families or members.
13. **Notices & circulars:** official BSG circular links, internal notices, target audience, publish/expiry dates, pinned notices and read receipts.
14. **Court of Honour / meetings:** agenda, attendance, minutes, decisions, responsible person, due date and follow-up status.
15. **Digital logbooks & achievements:** activity record, learning reflection, service record, evidence and approved recognition.
16. **Document centre:** approved forms, circulars, manuals, training resources, templates and controlled downloads.
17. **Reports & analytics:** member strength, section/unit/patrol totals, UID completion, monthly census, attendance, progression, training, event participation, verification and export history.
18. **CBT connection:** exam assignment, patrol/date/time, admit cards, exam window, retests and publication-controlled results. Keep CBT records and database separate until a backed-up, tested identity-linking integration is approved.
19. **LMS (future phase):** course catalogue, lessons/resources, progress, completion checks and certificates. Apply the agreed CBT + LMS completion condition only to courses configured to require both.
20. **Help & support:** role-based how-to guides, FAQs, report-a-problem form and administrator contact instructions without publishing personal contact details.

## 4. Research basis — what is adapted

### World Scouting / WOSM
- The Scout Method and youth programme emphasise learning by doing, personal progression, team system, adult support, nature and community involvement. These inform the youth-programme planner, patrol/team activity records, personal learning reflections and progression evidence.
- WOSM’s policy framework connects Youth Programme, Youth Leadership, Adults in Scouting and Safe from Harm. The portal should therefore connect youth activities, youth participation, adult training and safeguarding rather than treating them as unrelated screens.
- Safe from Harm materials stress safety, inclusion, confidentiality, need-to-know access, online safety and clear reporting/response arrangements. These inform restricted safeguarding workflows, adult training tracking, event safety checklists and privacy protections.
- ScoutPass describes digital badges, learning journeys, achievement recognition and troop-level organisation/measurement. These inform the badge/achievement and troop summary ideas; they are not a mandate to copy ScoutPass or claim interoperability.
- WOSM Services and Scoutship provide resources and adult-volunteer learning/training. These inform the resource centre and adult training module.

### The Bharat Scouts and Guides — OYMS
- BSG/KVS circular dated 15 March 2024 relays OYMS Phase II updates: OYMS v2.5 supports transfer of an “Other Member” to a Unit Leader role at State, District, Local Association and Group levels; v2.6 supports volunteers appearing for Basic Course or Beginners Course, with later transfer to a group where applicable.
- This supports adding leader appointment/transfer history and an adult-volunteer training/candidate register, while retaining the Indian OYMS hierarchy concepts.
- The local portal must not claim that these features are official BSG OYMS functions beyond what the cited circular states.

### School-management practices adapted
- Academic/Scout-year calendar, role-based dashboards, announcements, parent/guardian communications, document library, attendance, events, consent, reports, approvals, audit trail and help/support.
- These are recommended operational patterns, not claims that a particular school-management vendor or official school portal uses this exact design.

## 5. Source links
- WOSM Youth Programme policy: https://policy.scout.org/policies/youth-programme
- WOSM Safe from Harm policy: https://policy.scout.org/policies/safe-from-harm
- WOSM Child and Youth Safety: https://www.scout.org/what-we-do/member-organizations/child-and-youth-safety
- WOSM Services: https://www.scout.org/what-we-do/member-organizations/wosm-services
- ScoutPass: https://www.scout.org/scoutpass
- Scoutship Learning Zone: https://scoutship.scout.org/learning-zone/
- BSG OYMS Phase II modules update (KVS circular, 15 March 2024): https://cdnbbsr.s3waas.gov.in/s3kv011a358a349e495ac2b52530f9158b/uploads/2024/03/2024032340.pdf
- BSG official circulars: https://www.bsgindia.org/circular.php

## 6. Build and release order
1. Back up both OYMS and CBT databases; create a rollback point.
2. Inspect and test existing RLS policies and authentication before adding new routes.
3. Implement role-based dashboard routing and server-enforced scope.
4. Complete membership, unit/patrol, monthly census, verification and attendance.
5. Add progression, youth programme, events, adult training, document centre and reports.
6. Add safeguarding workflows only with an approved responsible-adult process and restricted access.
7. Add CBT identity linking only after a tested integration design; do not merge or overwrite databases casually.
8. Add LMS and member certificates in a later phase.
9. Test each role on Android and desktop with positive and negative permission tests before calling it live.

## 7. Implementation status
This document is a requirements/research plan. It does not mean these modules have been implemented or connected to the database. Existing repository pages include a number of module shells and previews; they must be wired to secure backend actions and tested individually.


## 8. LMS and digital learning design — WOSM-inspired, locally managed

The portal should include its own LMS area rather than merely linking away to external platforms. Use publicly described WOSM learning concepts as design inspiration, while writing original local course content and respecting third-party copyright.

### Learning sources reviewed
- **WOSM Learning Zone:** a centralised online learning platform and resource library connected with WOSM's member-support ecosystem. WOSM describes e-learning courses and resources for member organisations. https://scoutship.scout.org/learning-zone/ and https://www.scout.org/what-we-do/member-organizations/wosm-services
- **Scoutship:** WOSM's digital resource for adult volunteers, with learning paths and downloadable resources. It is useful as a model for adult-leader learning paths and searchable resources, not a replacement for our own course delivery system. https://scoutship.scout.org/ and https://scoutship.scout.org/frequently-asked-questions/
- **ScoutPass:** WOSM describes this as a platform for earning, collecting and sharing digital badges and recognising progress along a learning journey. Adapt the idea of a personal badge/achievement wallet; do not imply SANKALP credentials are official ScoutPass badges. https://www.scout.org/scoutpass
- **BSG Digital Resources:** BSG provides a digital resource/document portal and lists its official portals. Use it as a source of approved reference links and documents; do not copy restricted material. https://documents.bsgindia.org/

### Proposed SANKALP LMS modules
1. Learning Home: continue learning, assigned courses, deadlines, announcements and progress.
2. Course Catalogue: age/section-appropriate youth courses and separate adult-volunteer courses.
3. Learning Paths: Cubs/Bulbuls, Scouts/Guides, Rovers/Rangers and Adult Leaders, with role-specific sequencing.
4. Course Units: video, original text, PDF/resource links, activities, reflection prompts and knowledge checks.
5. Assignments & Assessments: submission, assessor feedback, attempts and completion criteria.
6. Live/Offline Learning Records: instructor-led training attendance and manually recorded approved learning.
7. Progress Tracker: not started, in progress, submitted for review, completed, needs revision.
8. Certificates: downloadable local completion certificates only after the configured completion requirements are met.
9. Digital Achievement Wallet: local badges/achievements with evidence and approval history, clearly labelled as SANKALP-issued.
10. Adult Leader Learning: Scoutship-inspired learning paths, leader induction, role development, training attendance and refresher reminders.
11. Resource Library: searchable manuals, circulars, approved links and downloadable learning materials.
12. Course Administration: authorised LMS managers create courses, lessons, cohorts, assignments, due dates, quizzes and completion rules.
13. Learner Support: course FAQs, accessibility notes, report-content issue and help request.
14. Analytics: enrolment, course progress, completion, overdue learning and assessment outcomes, aggregated by authorised scope.

### LMS roles
- Super Admin: global LMS settings, LMS manager appointment and audit.
- LMS Manager / Admin: create/publish courses, enrol cohorts, review progress and issue local certificates.
- Instructor / Assessor: manage assigned courses, mark work and provide feedback.
- Unit Leader: assign approved courses and monitor their unit's progress.
- Patrol Leader / Sixer: view only assigned learning tasks and submission status where authorised.
- Member: access own courses, learning progress, submissions, achievements and certificates.

### LMS completion safeguards
- Course completion rules must be explicit and visible before enrolment.
- Do not award official BSG/WOSM qualifications or claim external accreditation unless a recognised authority has formally approved the course and assessment.
- Keep youth and adult learning pathways distinct.
- Safeguarding learning should be available as an approved course, while sensitive safeguarding case records remain in the separate restricted workflow.
- Store evidence privately; use least-privilege access and audit all assessment and certificate actions.
- External WOSM/Scoutship links may be provided as references. Do not scrape, reproduce, or automatically import restricted course content or assume single sign-on/API integration.

## 9. One-time Aadhaar correction request and manual OYMS update workflow

This is a controlled correction-and-follow-up workflow, not an automatic update to the official BSG OYMS system.

### Member-facing steps
1. Member/authorised leader submits one Aadhaar-related correction request through the portal, with only the minimum necessary correction metadata.
2. After submission, the request is locked against repeated submissions. If a genuine mistake must be corrected, the member asks an authorised administrator to reopen it; every reopen is audited.
3. The request appears in the designated Super Admin / authorised OYMS operator's queue.
4. The operator manually checks the supporting information through the institution-approved process and performs the corresponding update in the official OYMS system outside SANKALP.
5. While awaiting the manual official-system update, the member sees **In Progress**.
6. After the operator confirms the official OYMS update has been completed, the operator marks the request **Done** and records completion date and a non-sensitive reference/note.
7. The member sees **Done** and the completion date. The member must not be able to mark their own request complete.

### Status values
- Draft (not submitted)
- Submitted (locked; awaiting operator review)
- In Progress (being checked / official OYMS update pending)
- Needs Information (returned to member/leader with a reason; reopening/resubmission controlled and audited)
- Done (operator confirms the official OYMS update is complete)
- Rejected / Unable to Process (reason recorded; operator/admin decision)

### Data protection requirements
- Do not store or display the full Aadhaar number in ordinary member profiles, lists, reports, logs or notifications.
- Prefer not to store Aadhaar images or full-number copies in SANKALP. If an authorised official process genuinely requires evidence, use an approved secure channel and restrict access to specifically authorised personnel.
- Show only masked references where absolutely necessary. Do not include Aadhaar values in email, push notifications, audit-log descriptions or exported reports.
- Record who submitted, who handled, timestamps, status changes and the completion confirmation without duplicating sensitive identity data.
- The portal tracks the manual workflow only; it does not claim to connect to, verify against, or update the official OYMS database automatically.
- Collect/process Aadhaar information only where the institution has confirmed a lawful, necessary and approved basis, with appropriate notice and guardian involvement for minors.



## 10. Reports, date filters and Excel/PDF export

The Reports & Analytics area must include date-aware filters and downloadable reports. Export is a core feature, not just a future decorative button.

### Date filters
- Preset filters: Today, Yesterday, This Week, This Month, Previous Month, This Quarter, This Scout/Academic Year and Custom Date Range.
- Custom range: From Date and To Date, with validation that the end date is not earlier than the start date.
- Report-specific filters: district/group/unit, troop/company/pack/flock, patrol/six, section/category, member status, event/activity, progression and verification status, subject to the user's permissions.
- Show the selected date range and applied filters on screen and on every exported report.
- Use the correct event/record date for each report (for example attendance date, event date, monthly census month or update completion date); do not silently substitute the export/download date.

### Export formats
- **Excel (.xlsx):** data tables suitable for sorting/filtering and further analysis; clear column headings, date formats, totals and separate sheets where useful.
- **PDF:** clean print-ready report with portal/report title, generated date, selected date range, applied filters, page numbers, and totals/summary. Use landscape orientation for wide tables.
- Optional CSV may be offered for raw-data workflows, but Excel and PDF are the required user-facing formats.
- Provide separate exports for Member Directory, Monthly Membership/Census, Attendance, Progression & Badges, Activities/Events, Verification & UID follow-up, Adult Training, CBT results (only after publication and within authorised scope), LMS progress/completion and OYMS Update Queue.
- Provide a combined summary report for authorised higher-level roles.

### Export permissions and safety
- Export only records the signed-in role is authorised to view; enforce this in the backend as well as the UI.
- Mask or omit Aadhaar and other sensitive personal data from all standard exports. Never export safeguarding case details in general reports.
- Record who exported, when, which report, date range and filters; avoid logging sensitive row contents.
- Show a preview and row count before download; large exports should be generated securely and made available through short-lived authorised downloads.
- Do not describe an export as complete until the file has actually been generated successfully.


## 11. Expanded reporting and export catalogue

Exports must be available contextually from the relevant module as well as from a central Reports & Analytics centre. A report builder should let authorised users choose a report, permitted columns, filters, grouping and sort order, preview the result, and download Excel or PDF.

### Additional reports to add
- **Membership changes:** new registrations, reactivations, transfers in/out, left/withdrawn, archived, pending and rejected registrations; compare two date periods.
- **Membership snapshots and census:** month-end and Scout-year snapshots, section-wise/age-band totals where appropriate, unit/patrol strength, historical growth/decline and census submission status.
- **Data quality:** possible duplicate members, missing mandatory fields, invalid formats, unassigned members, duplicate Login IDs/URNs/BSG UIDs, incomplete profiles and records awaiting verification. Show record references, not sensitive values.
- **Leader and appointment register:** current appointments, appointment history, vacancies, expiry/renewal reminders and training status.
- **Patrol/Six register:** patrol-wise strength, leader, member list, attendance, activity participation and movement history.
- **Attendance analytics:** session-wise and member-wise attendance, absent/late/excused summaries, attendance percentage over a selected period and unmarked sessions.
- **Events and camps:** registrations, consent checklist completion, participant list, attendance, cancellations, post-event completion and feedback summary. Keep health/emergency details out of standard exports.
- **Progression and awards:** requirement status, evidence awaiting review, badges earned/pending, assessor decisions and award recommendation readiness. Do not export confidential evidence links by default.
- **Adult training:** course nominations, attendance, completion, assessment status, refresher due dates and leader training matrix.
- **Communications:** notices published, audience, delivery/read status and consent-request response totals; do not export private contact data unless separately authorised.
- **Documents and forms:** document issue/expiry, acknowledgement status, form submission and approval queue.
- **CBT:** exam roster, admit-card issue, attendance, attempt status, retest list, marks and pass/fail summary only after configured result publication.
- **LMS:** course enrolment, progress by lesson, assignment submission, review status, completion, overdue learners, badges and certificates issued.
- **Aadhaar correction queue:** request count by status, age of pending requests, handler, completion date and non-sensitive reference only.
- **Audit and security:** sign-in/activity summaries, permission changes, approvals, failed actions, exports and sensitive-record access. Restrict to authorised administrators; never export passwords, tokens, secrets or raw authentication data.
- **Operational dashboard:** pending tasks by role/unit, overdue approvals, census completion, upcoming events, training renewals and unresolved support tickets.
- **Custom report builder:** saved report definitions, permitted field selection, filters, grouping, sorting, totals and reusable templates. Saved reports must re-check current permissions whenever opened or exported.

### Export usability
- Excel workbook: separate, clearly named sheets for summary and detail where useful; frozen header row, filters, readable date formats, totals and a data dictionary/legend sheet for status codes.
- PDF: report cover/header, organisation/unit scope, date range, filter summary, generated timestamp, page numbering, repeat table headers, totals and signature/approval area only where the workflow requires it.
- CSV: optional machine-readable export for authorised data workflows.
- Print view: printer-friendly layout without requiring a file download.
- Export current filtered view, selected rows, or all rows within the user's permitted scope; clearly label which option was chosen.
- Column chooser: default to minimum necessary fields; sensitive columns are hidden unless the user has a separate permission and a justified workflow.
- Large exports: background generation, progress indicator, expiry time and secure download link.
- Scheduled reports: optional recurring monthly/quarterly reports for approved recipients, with a preview and permission re-check at delivery time.
- Report comparison: compare current month/Scout year with previous month/year and show count changes.
- Export history: status, file format, report, date range, requester, completion/expiry and download event.
- Failed exports must show a useful error and must not produce partial files labelled as complete.

### Aadhaar field and export rule — restricted exception only
The ordinary Member Directory, Excel/PDF reports, combined exports and scheduled reports must continue to mask or omit Aadhaar. Do not include a full Aadhaar number in any general-purpose workbook, PDF, CSV, email, dashboard, print view, audit description or notification.

If, after written institutional/legal review, the organisation confirms a specific lawful purpose and an approved process that permits an Aadhaar number to be handled and disclosed for that purpose, provide a separate **Restricted Aadhaar Export** workflow only for the minimum records and fields necessary. This is not a general bulk-export permission and must remain disabled until that review is documented.

Required controls for any approved restricted workflow:
- Verify the purpose, authority, applicable UIDAI requirements and required consent/guardian consent before enabling it; do not assume that a school/unit role alone authorises collection or disclosure.
- Require a separately granted, least-privilege permission; Super Admin status by itself must not bypass the documented approval.
- Prefer masked Aadhaar by default. If full-number output is specifically permitted and genuinely necessary, require a second authorised approval and explicit confirmation of the recipient and purpose.
- Encrypt the export in transit and at rest; use a short-lived, access-controlled download; do not email the file or place it in a public/shared bucket.
- Limit the export to selected records and necessary columns; no unrestricted “export all Aadhaar” button.
- Log requester, approver, stated purpose, selected record count, time, file expiry and download event, but never log the Aadhaar values themselves.
- Apply retention/deletion rules to generated files and temporary copies; provide an auditable deletion/expiry outcome.
- Never export or store core biometric information. Never publish or display Aadhaar numbers publicly.
- If no approved basis or secure implementation exists, block full-number export and offer masked values or a non-sensitive request/reference report instead.

UIDAI's published Aadhaar Act and Sharing of Information Regulations describe purpose limits, consent in applicable collection/authentication contexts, restrictions on further disclosure, and security/confidentiality requirements. The portal's implementation must be reviewed against the current law and the organisation's exact role and purpose before enabling any full-number export: https://uidai.gov.in/en/aadhaar-act and https://uidai.gov.in/images/The_Aadhaar_Sharing_of_information_regulation_2016.pdf

### Research references for reporting patterns
- WOSM NSO Data Portal census guidance describes membership census trends, historical submissions and export for record keeping, with access limited to authorised appointees: https://support.scout.org/en-US/kb/article/279/organisation-membership-census-on-the-data-portal
- BSG Digital Resources includes annual census returns, group registration, camp registration and training/assessment forms: https://documents.bsgindia.org/
- BSG's OYMS circular describes the role hierarchy and UID importance: https://www.bsgindia.org/images/circulars/Circular%20No.%20124%20-%20Modules%20for%20OYMS.pdf
- UIDAI Aadhaar Act and sharing regulations: https://uidai.gov.in/en/aadhaar-act and https://uidai.gov.in/images/The_Aadhaar_Sharing_of_information_regulation_2016.pdf
- BSG award-application workflow example includes leader review/approval and Excel download at approval levels: https://ksbsg.kerala.gov.in/wp-content/uploads/2026/04/Rash-Test-2025-Circular.pdf


## 12. Public Circulars, official notices and Samagam-style presentation

Create a dedicated **Public Circulars** page inspired by the public circular listing on the official Bharat Scouts and Guides website. This is a presentation/workflow reference; SANKALP is not an official BSG or KVS portal and must not imply endorsement.

### Public circular listing — BSG-style fields
The official BSG circular page presents circulars in a table with date, circular number, subject, download and view actions, with a separate Old Circulars archive. Reproduce the useful information architecture in an original SANKALP/Samagam-inspired interface:
- Date issued
- Circular number / reference number
- Subject / title
- Issuing authority / source (BSG NHQ, KVS, Hyderabad Region, school/unit or other verified source)
- Category / section
- Applicable audience / level
- Publication date and, where relevant, effective date
- Attachments count and file type
- View circular and Download attachment actions
- Current / Archived status
- Optional deadline / action-required label only when explicitly stated in the source

### Circular page controls
- Search by circular number, subject keywords or issuing authority.
- Filter by date range, year, category, source, section and current/archive status.
- Sort newest first and allow pagination.
- Separate tabs or filters for Latest Circulars, BSG Circulars, KVS/Samagam references, Hyderabad Region, Unit Notices and Old Circulars.
- Show the original source and a clear “Open official source” link for externally published circulars.
- Preserve original PDF/document as supplied; do not silently rewrite official wording or remove annexures.
- Provide accessible PDF viewing, open-in-new-tab and download actions; show file size/type when known.
- Support multiple attachments per circular, each with its own title and download.
- Display source date and retrieval/last-checked date; flag broken or unavailable source links rather than inventing replacements.
- Keep an archive; do not delete superseded circulars. Mark corrigenda, amendments and superseded notices with explicit relationships when verified.
- Allow users to bookmark/favourite circulars and mark them read; read status is personal, not public.
- Allow optional “Action required” task creation with deadline and responsible role, only when an authorised administrator enters the action and verifies the circular.
- Admin can create internal notices separately from imported/public official circular records; visibly distinguish “Official source document” from “Internal SANKALP notice”.

### Circular management for administrators
- Super Admin / authorised Circular Manager can add a circular manually with source URL, number, date, subject, category, audience and attachments.
- Prefer official source links and original PDFs. Do not scrape protected content, bypass access controls or automatically republish copyrighted manuals.
- Verify the source domain and document before publishing; require a second review for a circular marked official.
- Maintain version history, uploaded-by, reviewed-by, publication time, edit history and archive reason.
- Avoid claiming an external circular is applicable to this unit unless an authorised leader has reviewed its applicability.
- Public visitors may view approved public circular metadata and documents; private internal notices require login and role scope.
- Include circular records in the Reports & Analytics export, with date filters, source, category, status and attachment metadata. Export only public or role-authorised records.

### Verified BSG reference material reviewed for the portal design
- Official BSG “All Circulars” page lists Date, Number, Subject, Download and View, with an Old Circulars archive: https://www.bsgindia.org/circular.php
- BSG Old Circulars page contains historical circular entries and attachment links: https://www.bsgindia.org/old_circular.php
- BSG homepage has a Latest Circulars area and an All Circulars link: https://www.bsgindia.org/
- BSG Digital Resources includes Annual Census Return (Scout and Guide wings), Group Registration Form, camp registration, awards, training and assessment forms: https://documents.bsgindia.org/
- BSG Schedule of Events distinguishes Youth Programmes and Adult Training Programmes and describes the April–March programme year: https://www.bsgindia.org/schedule_of_events.php
- BSG Circular 51/2024 (13 March 2024) says BSG UID is mandatory for members from joining and for specified regional/national/international events and awards; model UID follow-up as a membership-data quality workflow, but verify current rules before treating old circulars as current policy.
- BSG Circular 216/2025 (23 September 2025) describes Smart Jamboree ID Cards and checking names/BSG UID before printing; this supports profile spelling review and ID-card preview/verification before print.
- BSG public materials include census submission, training courses, award applications, event registrations and membership/UID guidance. Add corresponding portal workflows as described in the modules above, but do not infer requirements beyond each circular/form.

### Samagam-inspired visual design
Use the KVS Samagam portal only as a visual/interaction reference, not as a source of school branding or a claim of official connection:
- A clear dashboard header with compact identity area and role-aware navigation.
- Dashboard cards for Announcements and Important Letters/Circulars, each with “View All”.
- Purple-accented primary navigation and restrained complementary blue section headers; clear contrast and readable typography.
- Card-based summaries, consistent tables, visible search/filter controls and responsive mobile layouts.
- Separate public landing page and login experience; after login show the correct role dashboard.
- Keep the SANKALP OYMS 2.0 identity and agreed tagline; do not use KVS logos or imply the portal is operated by KVS. Any BSG/KVS logos must only be used when their use is authorised and assets are verified.
- Do not copy Samagam screens pixel-for-pixel; create an original, accessible design inspired by its information hierarchy.

### Source distinction
BSG circular pages and documents are the source for BSG-issued information. KVS Samagam pages/manuals are the source for the Samagam interface references. SANKALP feature suggestions are design adaptations, not official BSG/KVS requirements. Each imported circular must retain its original source link and issue date.


## 13. Rashtrapati / President Award application readiness and mock application

Add a dedicated **Rashtrapati Application Preparation** module for Scouts, Guides, Rovers and Rangers. It is a preparation, completeness-check and leader-recommendation workflow inside SANKALP; it is not the official BSG award portal and must never submit an application to BSG on the candidate's behalf.

### Official-source findings to respect
- BSG's awards information states that a candidate must have served as a Rajya Puraskar Scout/Guide/Rover/Ranger for at least twelve months before the President/Rashtrapati certificate route. The exact section-specific and current-year rules must be checked against the latest BSG circular and official portal before an application is marked ready: https://www.bsgindia.org/awards_%26_recognition.php
- The BSG Rashtrapati portal describes signing in with BSG UID and OTP, completing profile and section details, uploading supporting records/certificates, and tracking approvals through the workflow: https://rashtrapatipuraskar.bsgindia.org/rashtrapati-award/apply/
- The BSG portal's eligibility page refers to valid BSG UID, prerequisite progression, required tenure/activities/service records and approval stages: https://rashtrapatipuraskar.bsgindia.org/rashtrapati-award/eligibility/
- BSG Digital Resources lists an “Application Form – UPA Rashtrapati Award”; use the official resource as a reference and link to the current official application/form rather than copying or presenting an outdated state-specific form as the national form: https://documents.bsgindia.org/
- The live BSG award portal may open/close application and approval windows by year. SANKALP must show the official portal's current status/date only after checking the source; never invent a deadline or imply that SANKALP can accept an official submission: https://rashtrapatipuraskar.bsgindia.org/

### Candidate and leader workflow
1. **Progression record:** the Unit/Troop/Company Leader checks the member's section, verified BSG UID, Rajya Puraskar award record/date, and progression history already recorded in SANKALP.
2. **Eligibility pre-check:** SANKALP checks only the configurable, source-backed prerequisites (including the applicable Rajya Puraskar tenure requirement) and flags missing or unverified records. A green “checklist complete” means only that the local records appear complete; it is not an official eligibility decision.
3. **Leader recommendation:** the authorised leader reviews the candidate's progression and evidence and either returns it for correction or recommends it to the next configured administrative level. Keep a record of reviewer, date, decision and remarks.
4. **Candidate mock application:** after recommendation, the candidate completes a guided practice form for the correct section (Scout, Guide, Rover or Ranger). Use clear steps, save draft, review screen and correction/resubmission.
5. **Automated form checks:** flag missing required fields, invalid date formats, inconsistent dates (for example, progression dates out of order), missing document references, unsupported file types, duplicate entries and mismatches against the member's SANKALP profile. Do not fabricate missing information or automatically change a member's verified record.
6. **Correction loop:** show each issue in plain language with the relevant field; candidate edits and resubmits. Keep version history and the leader's review status.
7. **Final practice review:** generate a downloadable PDF practice application and a separate checklist of documents/records to verify before using the official portal.
8. **Official application hand-off:** show a clear link to the official BSG Rashtrapati portal and remind the candidate/leader to follow the current BSG instructions and submit there using the official account. SANKALP must not collect the official portal password or OTP.

### Mock-form design and validation
- Provide distinct section templates for Scout, Guide, Rover and Ranger. Field lists must be mapped from the latest official national form/guidelines for that section; do not assume one state association's sample form is the national form.
- Prefill only verified, permitted profile details (for example name, section, unit, BSG UID and recorded progression dates). Let the candidate review every prefilled value.
- Ask for other details and supporting records only where the current official form requires them. Keep youth personal data minimal; do not collect full Aadhaar numbers or Aadhaar images in this mock form. If an official process appears to require sensitive identity evidence, direct the family/leader to the official instructions and institution-approved secure process rather than storing it in SANKALP.
- Use field-level validation and plain-language guidance; distinguish **Required**, **Needs correction**, **Needs leader verification**, and **Ready for practice PDF**.
- Validate date ordering and completeness, but do not claim that a document is genuine or that the candidate has passed an official test.
- Include upload preview and file checks for permitted certificates/evidence; store files privately with role-based access and short-lived links.
- Include a declaration that the information is for practice and must be checked against original records before official submission.

### Downloadable practice output
- Generate a clean PDF headed **“SANKALP — Rashtrapati / President Award Application Practice Form”**.
- Print a prominent watermark/header/footer on every page: **“PRACTICE / REFERENCE ONLY — NOT AN OFFICIAL BSG FORM — NOT SUBMITTED TO BSG.”**
- Include the candidate's reviewed entries, section, unit, progression summary, supporting-document checklist, candidate review date and leader recommendation status where applicable.
- Leave official-only fields, signatures, seals, official verification and approval boxes blank or label them **“For official authority use only — do not fill in this practice copy.”**
- Include the official source URL and a generated date; do not copy BSG logos/seals or imitate an official certificate/form layout unless use is expressly authorised.
- Allow the candidate to revise the mock form and regenerate the PDF. Preserve prior versions in a private audit history, subject to retention rules.

### Roles, permissions and status
- Candidate/member: create/edit own draft, view validation feedback, submit for leader review, download own practice PDF.
- Unit/Troop/Company Leader: review progression, request corrections, recommend or decline, and forward through the configured local chain.
- District/Group/Admin roles: review only candidates within their authorised scope and record the next-stage decision.
- Super Admin: configure current form versions, role permissions, source links and workflow stages; cannot bypass official BSG requirements.
- Suggested statuses: Draft → Submitted to Leader → Needs Correction → Leader Recommended → Admin Review → Returned for Correction → Locally Ready for Official Portal → Official Submission Not Verified / Candidate Confirms Submitted.
- Never label an application “Officially Submitted”, “Approved by BSG” or “Awarded” based only on a SANKALP action. Such status requires independently verified official evidence and an authorised update.

### Administration and maintenance
- Version every mock template with section, source document/URL, effective year, reviewer and last-verified date.
- When BSG publishes a new form/circular or changes eligibility, mark the old template superseded and prevent new drafts from using it; retain already generated practice copies with their version label.
- Add reports for candidates by section, Rajya date/tenure check, pending leader review, returned corrections, local readiness and official-submission confirmation. Exclude sensitive document contents from standard exports.
- Test all four section paths and all correction loops on Android and desktop before release.

### Source distinction and caution
The official BSG portal and BSG award pages are authoritative for current application instructions. The SANKALP mock is only a learning aid to help candidates prepare accurate information. Eligibility and required fields can change by section and application year; the latest official BSG circular and portal must always take precedence.


## 14. Super Admin dashboard — primary signed-in landing page (priority)

The first screen after a successful Super Admin login must be the **SANKALP OYMS 2.0 Super Admin Dashboard**. It must be a real, working dashboard, not a blank welcome page, a generic admin template, or a collection of external links. Keep all management screens and workflows inside the SANKALP portal. External official sources may be recorded as source references in the Circulars/Resources module, but the Super Admin's management actions must not redirect to external admin tools.

### Samagam-inspired screen structure to reproduce in an original SANKALP design
Use the actual KVS Samagam dashboard's information hierarchy as the reference: a clear Dashboard heading; a top navigation/role menu; an **Announcements** panel with a purple header and “View All”; and an **Important Letters / Circulars** panel with a blue header and “View All”. Keep the agreed SANKALP identity, purple accent, responsive layout and original wording. Do not copy KVS logos, government identity, exact branded artwork or imply KVS operation/endorsement.

### A. Header and navigation
- SANKALP OYMS 2.0 identity and agreed tagline, compact portal header.
- Page title: **Super Admin Dashboard**.
- Signed-in Super Admin display name and role; profile/security menu; last-login information.
- Notifications icon with unread count and an accessible notification list.
- Navigation/sidebar with Dashboard, User & Role Management, Organisation Structure, Membership, Units & Patrols, Progression & Awards, Rashtrapati Application Review, CBT Connection, LMS Management, Public Circulars, Internal Notices, Reports & Exports, Homepage/Slides Manager, Approvals & Corrections, Audit & Security, Backup & System Health, Settings, Help and Sign Out.
- Group related links into clear sections; sidebar can collapse on mobile. Do not show modules as active until their routes and permissions are implemented.
- Breadcrumbs for nested pages and a clear active-menu state.

### B. First-row overview cards
Show live, permission-safe counts with a label, count, small trend/period context where meaningful, and click-through to the filtered internal list:
- Total registered members
- Active members
- Active groups / units
- Active troops / companies / packs / flocks
- Patrols / sixes
- Active leader accounts
- Pending approvals / verification tasks
- Monthly census submissions pending
- Rashtrapati preparation cases awaiting leader/admin review
- CBT exams currently scheduled or awaiting configuration (read-only summary if CBT remains separately hosted)
- LMS active courses / learners (when LMS is enabled)
Do not invent counts or display sample numbers as real data. Show a useful empty state when no records exist and the last-refreshed time.

### C. Main content panels — match Samagam's dashboard rhythm
1. **Announcements** — purple title bar, pinned/high-priority internal announcements, date, audience, short preview, unread indicator and “View All”. Super Admin can create, edit, schedule, pin, expire and archive announcements inside SANKALP.
2. **Important Letters / Circulars** — blue title bar, recently published/important verified circular records, circular number/date/source, short subject and internal View/Download actions; “View All” opens the SANKALP Circulars page. Keep official source attribution and distinguish official documents from internal notices.
3. **Pending Action / Approval Queue** — requests awaiting Super Admin or delegated review, grouped by type and age: new leader/user requests, member verification, correction requests, record-unfreeze requests, progression/award recommendations, Rashtrapati mock applications, circular approvals and content review. Show only records the signed-in role is allowed to process.
4. **Recent Activity** — concise audit-safe timeline of important actions (new accounts, role changes, approvals, imports, exports, settings changes and failed security events); never expose passwords, tokens, Aadhaar or sensitive safeguarding details.
5. **Calendar & Upcoming Work** — upcoming events, application windows, census deadlines and configured CBT/LMS milestones. Only show a deadline if an authorised person has entered or verified it; mark source and year where relevant.
6. **System Status** — database connectivity, authentication status, storage availability, latest verified backup time, scheduled-job health and recent failed jobs. Use simple Healthy / Attention / Unavailable states with a safe explanation; never display secrets, raw connection strings or sensitive infrastructure details.

### D. Super Admin quick actions
Provide clearly labelled internal actions:
- Create Admin / Group Admin account
- Create or invite a District Administrator (only if enabled)
- Create Unit Leader account
- Create / manage role and permissions
- Add or archive a group/unit and configure its hierarchy
- Review member registration / duplicate queue
- Assign or correct BSG UID (authorised workflow only)
- Manage troop/company/pack/flock and patrol/six structure
- Review progression evidence and award recommendations
- Review Rashtrapati mock application and return it for correction / recommend onward
- Create announcement / internal notice
- Add and verify a public circular record
- Manage homepage slideshow/banner content
- Open report centre and generate permitted exports
- View audit log and backup status
All actions must open an in-portal page, modal or secure workflow. Require confirmation for high-impact changes and log the actor, timestamp, target and outcome.

### E. User and role management — Super Admin control centre
- Search/filter accounts by name, Login ID, role, organisation level, unit, status and last sign-in.
- Create, edit, suspend, reactivate and revoke sessions for accounts, subject to safeguards.
- Assign only approved roles; prevent privilege escalation and prevent a user from granting themselves higher access.
- Display the hierarchy and scope of each role before saving.
- Support role labels and selectable unit titles without changing the underlying permission model.
- Show account status (Invited, Active, Suspended, Password Reset Required) and last successful login.
- Temporary credentials must be securely generated and delivered through an approved process; never display or store plaintext passwords after creation.
- Require first-login password change for temporary credentials; provide secure password reset and session revocation.
- MFA for Super Admin and other privileged administrators where supported.
- Require re-authentication for sensitive actions such as changing Super Admin roles, exporting restricted data, changing security settings or disabling another administrator.
- Keep a full role/permission change history and notify affected administrators of material changes.

### F. Organisation configuration
- Maintain the hierarchy used by SANKALP: organisation → district/region (if configured) → group/local association (if configured) → unit → troop/company/pack/flock → patrol/six.
- Allow the portal owner to configure which levels are active for this deployment; do not force unused levels into the UI.
- Configure section names, Scout/Guide/Rover/Ranger categories, unit title options, Scout/academic year and reporting year.
- Manage transfers, vacancies, leader appointments and archived units with history; do not erase historical records when structure changes.
- Keep all data partitioned by the correct organisational scope.

### G. Settings and content management
- Portal name, tagline, favicon/theme settings and footer disclaimer.
- Public homepage content, slideshow/banner scheduling and image validation.
- Internal announcements and notices, audience targeting, pinning, expiry and archive.
- Circular categories, source labels, document upload limits and review requirement.
- Configurable role labels and module availability.
- Notification preferences and templates, with no sensitive personal data in notification content.
- Data retention, export permissions, account/session policies and audit settings.
- Changes to global settings require confirmation and audit history; preview before publishing visual/content changes.

### H. Super Admin reports
- Portal overview, membership, role/account inventory, unit/patrol structure, pending approvals, progression/award readiness, Rashtrapati preparation workflow, CBT/LMS summaries, circular publication, exports and security/audit summaries.
- Date range and organisation filters; export only fields and rows within the Super Admin's granted scope.
- Keep Aadhaar masked/omitted and safeguarding cases excluded from general reports.
- Report downloads must be generated in-app, access-controlled, short-lived and recorded in the export log.

### I. Security and operational guardrails
- Super Admin is a powerful role, not a bypass around security policy. Apply RLS/server-side authorisation to every read and write.
- Use separate permissions for view/create/edit/approve/publish/export/archive/delete; default to no access.
- Require a second authorised approver for especially sensitive operations where configured (for example privileged role changes, restricted export or irreversible bulk action).
- Do not allow one click to permanently delete members, units, award records or audit history; use archive/restore with logged approvals.
- Keep safeguarding case details in their separate restricted system area and never surface case names or details on the general dashboard.
- Never show full Aadhaar, passwords, authentication tokens, secret keys or private storage URLs on the dashboard.
- Provide loading, empty, error, permission-denied and offline states; do not display cached counts as live without a visible stale-data warning.
- Provide responsive and accessible operation on Android mobile and desktop, with keyboard navigation, readable contrast and labelled controls.

### J. Acceptance checklist before calling Super Admin dashboard complete
- Super Admin can log in and land directly on this dashboard.
- Every visible card shows a real database-backed count or a clear “Not configured / No data yet” state.
- Every quick action opens the correct in-portal workflow and checks server-side permissions.
- Announcements and Important Letters/Circulars panels follow the agreed Samagam-inspired layout and open the SANKALP internal listing.
- User/role creation, role change, suspension and session revocation work and are audited.
- Dashboard data and all actions are protected by tested RLS/authorisation, including negative tests for lower roles.
- No external admin tool is required to manage SANKALP; no KVS branding or claim of official connection appears.
- Test on Android and desktop; verify responsive layout, loading/error/empty states and no broken links.
- Do not mark the dashboard “complete” until the acceptance checklist passes in the deployed environment.

### Reference reviewed
- Official KVS Samagam public landing page and login show the portal identity and login pattern: https://app.kvs.gov.in/ and https://app.kvs.gov.in/login
- KVS Samagam user manual (November 2026) illustrates the dashboard's Announcements panel (purple header), Important Letters/Circulars panel (blue header), and role assignment/dashboard management navigation. It is a visual information-architecture reference only; SANKALP must remain independent and must not use KVS identity or claim affiliation.


## 15. Master navigation and implementation register — use this as the build checklist

This section reorganises the requirements above into a practical, segregated build plan. It is an index and delivery control, not a claim that the features already exist.

### 15.1 Global portal areas

Keep these as separate top-level areas in the SANKALP interface:

1. **Public Website** — Home, About/Help, Public Circulars, public resources and Sign In. Do not expose private member information or admin controls here.
2. **My Workspace** — personal profile, ID card, certificates, assigned activities, personal progression and permitted requests. Show only when the relevant member role is enabled.
3. **Operations** — membership, groups/units, troops/companies/packs/flocks, patrols/sixes, attendance, monthly census and transfers.
4. **Programme & Awards** — youth programme, progression, badges, evidence, adult training and Rashtrapati practice/review workflow.
5. **Learning & Assessment** — CBT connection and LMS. Keep the CBT database separate until a documented, tested integration is approved.
6. **Communication & Documents** — announcements, internal notices, public circulars, document centre, guardian communication and read receipts.
7. **Reports & Governance** — reports, exports, approvals, audit, safeguarding (restricted), backup and system health.
8. **Portal Administration** — user/role management, organisation configuration, homepage/slides, global settings and module availability. This area is Super Admin-only unless an individual permission is explicitly delegated.

### 15.2 Role-to-dashboard separation

Each role must land on its own dashboard after login. Do not show one universal dashboard with links that users cannot access.

- **Super Admin:** full portal overview and configuration, all permitted organisation scopes, user/role control, approvals, audit, content management, system health and backup status.
- **Admin / Group Admin:** group-scoped operations, unit oversight, leader appointments, verification, census, progression, events, reports and group communications.
- **District Administrator (optional):** district-scoped oversight only; this role is hidden if the district level is not enabled.
- **Unit Leader:** own unit, sections, troops/companies/packs/flocks, patrols/sixes, member records, attendance, census, activities, progression and unit reports.
- **Patrol Leader / Sixer:** assigned patrol/six only; draft member details, attendance, continuation and activity submissions. No access to unrelated units or sensitive administrative fields.
- **Member:** own profile, ID card, certificates, progression, assigned learning/exams and own requests only.
- **LMS Manager / Instructor:** only assigned LMS courses, cohorts and assessment responsibilities; these are permissions that may be added to an existing account, not a reason to create unnecessary duplicate accounts.

A user may hold more than one authorised responsibility only through an explicit, audited role assignment. The system must calculate effective access from the permission model and organisation scope, not from a text label.

### 15.3 Build priority and release gates

**Phase 0 — inspect and protect**
- Inventory the current repository, routes, components, Supabase tables, Edge Functions, authentication flow and existing RLS policies.
- Back up the OYMS and CBT databases separately and record restore instructions.
- Identify existing working features, placeholders, duplicate screens and broken links.
- Do not make schema changes until the current data model and dependencies are understood.

**Phase 1 — sign-in and secure role foundation**
- Resolve and test login, logout, session expiry, password reset and account suspension.
- Implement role-based landing pages and server-enforced organisation scope.
- Verify that a lower role cannot read or change higher-scope data by changing URLs or API requests.
- Complete Super Admin account recovery and privileged-account protections before broad rollout.

**Phase 2 — Super Admin dashboard and portal controls**
- Build the Section 14 dashboard as the first landing page for Super Admin.
- Connect every count and queue to real data, or show “Not configured” / “No data yet”.
- Complete user/role management, organisation configuration, announcements, circulars and homepage/slideshow manager.
- Keep all management functions inside SANKALP.

**Phase 3 — core unit operations**
- Membership and member directory.
- Groups/units and troop/company/pack/flock/patrol/six structure.
- Leader appointments, transfers and BSG UID workflow.
- Monthly census, attendance, approvals and correction history.

**Phase 4 — programme and administration**
- Progression and badge evidence.
- Youth programme, activities, events and camps.
- Adult volunteer/training records.
- Document centre, notices, calendar and reports/exports.

**Phase 5 — specialist workflows**
- Rashtrapati practice application and local review, using versioned official-source references.
- Restricted safeguarding workflow only after the authorised responsible-adult process is confirmed.
- CBT connection using a separate, least-privilege integration; no casual database merge.
- LMS after the core role, course and certificate rules are approved.

**Release gate for every phase**
- Feature works end-to-end on the deployed site.
- Database reads/writes are real and permission-checked.
- Positive and negative role tests pass.
- Loading, empty, validation, offline and error states are handled.
- Android mobile and desktop layouts are checked.
- No unrelated working feature or historical record is broken.
- A backup/rollback path exists for any database or deployment change.

### 15.4 Standard module specification card

Before implementation, each module must have a short specification recorded with these fields:

- **Module name and purpose**
- **User roles allowed to view**
- **Roles allowed to create, edit, approve, publish, export and archive**
- **Organisation scope** (global, district, group, unit, troop or patrol)
- **Main screens and navigation location**
- **Data fields and validation rules**
- **Workflow statuses and who can move each status**
- **Notifications and recipients**
- **Audit events**
- **Reports/exports and excluded sensitive fields**
- **Dependencies on other modules**
- **Acceptance tests**
- **Implementation status:** Not started / UI shell only / Backend connected / Role-tested / Deployed and verified

Never label a module “complete” merely because a menu item, mock screen or preview exists.

### 15.5 Shared usability requirements

- Provide a consistent header, sidebar, breadcrumb, page title and clear active navigation state.
- Add global search only for records the signed-in user is authorised to discover.
- Use filters, sorting, pagination and saved filter defaults for large lists.
- Provide a clear record detail page with history and permitted actions; avoid overcrowded forms.
- Use confirmation and a preview for bulk changes, imports, exports, archive and publish actions.
- Provide draft/save, validation summary and review-before-submit for multi-step forms.
- Use consistent status labels and explain what the next responsible role must do.
- Support readable layouts, large touch targets and responsive tables/cards on Android.
- Keep public, member, leader and administrator interfaces visually distinct while retaining one coherent SANKALP design system.
- Do not show disabled or unfinished modules as if they are operational. Mark future modules “Coming later” or hide them until enabled.

### 15.6 Data and integration boundaries

- OYMS is the primary operational data store for SANKALP membership and unit operations.
- CBT remains a separate application/database unless a later integration is explicitly designed, backed up, approved and tested.
- LMS may be built inside SANKALP in a later phase; its user/course records must still use the shared identity and permission model.
- Use a stable internal person identifier for cross-module linking. Do not use email, phone, BSG UID or a display name as the sole database join key.
- Keep source-of-truth ownership clear for every synchronised field. Record sync direction, schedule/trigger, conflict handling, retry and audit behaviour before enabling sync.
- Do not expose database credentials, service-role keys or private storage paths in browser code.

## 16. Change control and decisions to confirm before implementation

The following defaults are recommended so development can proceed consistently. If an official or institutional instruction conflicts, record the decision and update this document before building the affected workflow.

1. **Portal identity:** SANKALP OYMS 2.0 remains an independent portal. Do not use KVS/BSG/WOSM branding in a way that suggests official ownership or endorsement.
2. **Public visibility:** public pages show general portal information and approved public circulars only. School/unit and personal details remain behind login unless specifically approved for public display.
3. **Role structure:** retain Super Admin, Admin/Group Admin, optional District Administrator, Unit Leader, Patrol Leader/Sixer and Member. Keep unit title wording configurable without changing permissions.
4. **Account policy:** individual member accounts are enabled only if the owner chooses to roll them out; otherwise the member workspace remains unavailable. Never create duplicate accounts simply to represent a second responsibility.
5. **Sensitive records:** Aadhaar-related requests follow Section 9; no full Aadhaar number or image in routine profiles, dashboard cards or standard exports. Safeguarding cases remain restricted.
6. **Official awards:** the Rashtrapati area is a practice and local-review workflow only. Current BSG rules and official submission remain authoritative.
7. **CBT/LMS:** CBT remains separately hosted initially. LMS is a later phase; certificate eligibility is enforced only according to the configured course rule.
8. **Destructive actions:** archive/restore by default; permanent deletion is exceptional, permission-gated and audited.
9. **External websites:** external links may be used for official source documents and reference material. User, role, content, approval, report and system management must remain inside SANKALP.
10. **Status transparency:** maintain a live implementation register in the repository so the owner can distinguish planned, built, connected, tested and deployed features.



## 17. Profile, launch/update notices, ID cards, report cards and examiner access

This section records the additional user-facing features requested for the portal. These are requirements until each item is implemented and tested.

### 17.1 Member profile and profile photo
- Provide a **My Profile** page for each signed-in member.
- Allow the member (or an authorised leader, where configured) to upload or change a profile photo.
- Profile photo is optional; do not block login, registration completion, ID-card generation or exam participation if no photo is provided.
- Show an image preview and crop/fit option before saving. Accept only approved image formats and size limits; reject executable or unsupported files.
- Store photos in private or appropriately access-controlled storage. Display them only to roles that need them.
- Let members edit only permitted fields. Changes to verified identity, section, unit, BSG UID or other controlled fields must go through an authorised correction workflow and audit trail.
- Provide a remove/replace option where policy permits, with a neutral placeholder avatar when no photo exists.
- Do not use a profile photo as an identity-verification method.

### 17.2 First-login launch popup and portal update announcements
- Add a centrally managed **Launch / What's New** popup for important portal launches, major updates and new features.
- Super Admin manages the popup inside SANKALP: create, edit, preview, publish, schedule, pin, expire and archive. No external content-management tool is required.
- Support heading, short message, optional image/banner, update date, audience/role targeting and an optional internal “Learn more” destination.
- **Show the launch popup on each user's first three successful logins** after that launch/update is published. Count successful authenticated logins per user and per announcement; do not count refreshes, page navigation or failed sign-ins.
- After the third display, stop showing it automatically. The user may still open it from a persistent **What's New / Portal Updates** area.
- Include a clear close/dismiss action. Do not block essential navigation or exam access.
- For later updates, create a new announcement with its own display count and audience. Do not reset the count for an old announcement unless Super Admin intentionally republishes it as a new version.
- Keep a small portal update/news area so users can revisit current and archived release notes.
- Record publish/expiry dates and the target audience; never display draft or expired announcements to users.
- If an update requires action (for example, review a changed policy), clearly state the action and deadline; do not silently force a user to accept unrelated promotional content.

### 17.3 Member ID card
- Provide an **ID Card** page in the member workspace, with view and download/print options.
- Populate the card from verified profile data only: member name, section/category, unit, troop/company/pack/flock, patrol/six, internal member identifier and BSG UID only where authorised and verified.
- Show the optional profile photo if supplied; otherwise use the approved neutral placeholder.
- Include the SANKALP identity and a clear note that it is a locally generated portal ID, not a government identity document or replacement for an official BSG identity card.
- Do not print full Aadhaar numbers, guardian contact details, private addresses or other unnecessary sensitive data.
- Allow authorised administrators to configure the card layout and fields; record reissue/correction history.
- Use a non-guessable verification reference or QR only if a secure verification page is implemented. A QR must not expose private member data publicly.

### 17.4 Report card and marks/results view
- Provide a **My Report Card / My Results** area for the member to view permitted assessment records.
- Show exam/course name, assessment type, date, maximum marks, marks obtained, grade/status where configured, publication status and authorised examiner/assessor attribution where appropriate.
- Keep draft, unverified and unpublished marks hidden from members. Display marks/results only after the authorised publication date/time or explicit publish action.
- Provide a clear “Not yet published” state rather than showing provisional marks.
- Support view, print and download of the published report card.
- Corrections to published marks require an authorised correction/revision workflow with reason, actor, timestamp and version history; never silently overwrite the original result.
- A report card is a SANKALP-generated record unless formally approved otherwise; do not imply that it is an official BSG/CBSE certificate or marksheet.

### 17.5 Examiner accounts — created and managed by Admin, separate role, same portal login
- Add **Examiner** as a distinct permission role. Examiner accounts are created/invited, assigned, suspended and reset by an authorised Admin/Super Admin through the SANKALP User & Role Management area.
- Examiners do not self-register for privileged access. Their account must be approved and assigned to specific exams, courses, sections or candidate groups.
- Examiners use the normal SANKALP sign-in page and the same authentication system; after sign-in, role-based routing opens the **Examiner Dashboard**. Do not build a separate external examiner login website.
- The examiner account is separate in role and permission from an Admin account. An examiner must not gain Admin/Super Admin permissions simply because the account was created by Admin.
- Examiner dashboard should include: assigned exams, candidate roster within assigned scope, attendance/verification where permitted, answer/evaluation queue, marks entry, save-draft, submit-for-review, returned corrections and publication status.
- Examiners may enter or assess marks only for assigned assessments and candidates. They cannot publish final results unless a separate publish permission is explicitly granted.
- Admin/Super Admin may review, approve, return or publish marks according to the configured workflow. Keep examiner attribution and full marks-change history.
- Provide secure account status, last login, temporary credential/reset flow and session revocation. Never display or store plaintext passwords.
- Apply server-side authorisation and database Row Level Security to every examiner read/write. Test that examiners cannot access other exam rosters, member profiles beyond permitted fields, role management, reports outside their scope or unpublished results belonging to other examiners.
- Support multiple examiners per exam only when explicitly assigned; record who assessed each candidate or component.

### 17.6 Role and navigation additions
- Add **Examiner Dashboard** as a role-specific landing page.
- Add **My Profile**, **My ID Card**, **My Report Card / Results** and **What's New / Portal Updates** to the member navigation where those features are enabled.
- Add **Launch / Update Popup Manager** under Super Admin's Homepage / Content Management.
- Add **Examiner Accounts & Assignments** under the Admin/Super Admin exam-management area.
- Hide these menu items for roles that do not have the relevant permission; do not rely on hiding alone for security.

### 17.7 Acceptance tests
- A member can sign in without uploading a profile photo.
- A member can upload/change a permitted photo and sees it only in authorised places.
- A newly published launch popup appears on the user's first, second and third successful logins, then stops automatic display; the What's New area remains available.
- A user who has not yet seen the popup three times continues from the correct count on another device/session.
- Super Admin can preview, schedule, publish, target and expire a launch/update popup inside SANKALP.
- A member can view/download their own ID card and published report card only.
- Unpublished marks remain hidden from the member.
- Admin can create an examiner account and assign it to a defined assessment without giving it Admin permissions.
- Examiner signs in through the same SANKALP login page and lands on the Examiner Dashboard.
- Examiner can assess only assigned candidates; attempted access outside scope is denied by the backend.
- Marks changes, review, approval and publication are attributable and auditable.
- Test all flows on Android and desktop before marking them deployed and complete.



## 18. Additional safeguards and quality-of-life features — recommended

These additions close practical gaps across member accounts, launch notices, ID cards, examinations and day-to-day administration. They are recommended requirements, not claims of current implementation.

### 18.1 Notifications and reminders
- Add an in-portal notification centre with unread/read states, category filters and a mark-all-read action.
- Notify users about relevant account creation, profile correction status, upcoming assigned events, exam schedules, admit-card availability, result publication, course deadlines and returned submissions.
- Let users control non-essential notification preferences. Essential account/security notices cannot be disabled.
- Avoid putting marks, private profile data, guardian contact details or sensitive case information in push/email notification previews.
- Keep notifications role- and scope-aware; a user must never receive a notification that reveals another member's private record.
- Provide configurable reminder timing and prevent duplicate/repeated reminders.

### 18.2 Account security and recovery
- Provide a clear change-password flow, secure forgotten-password process, visible account status and sign-out from all sessions where supported.
- Show a user's active/recent sessions with device/browser and last activity information where available; allow the user to revoke sessions.
- Apply sensible inactivity timeouts, re-authentication for sensitive actions and rate limits on sign-in and recovery attempts.
- Do not expose whether an arbitrary Login ID belongs to a real person in password-reset messages.
- Keep a recovery procedure for Super Admin that does not depend on a single person's unavailable device or email; require documented verification and audit.
- Record security events without logging passwords, tokens or unnecessary personal information.

### 18.3 Profile privacy, photo consent and corrections
- Provide a privacy/help note explaining which profile fields are visible to the member, assigned leaders, administrators and other members.
- For minors, obtain and record the appropriate guardian/institutional permission before using a member's photograph in public-facing content; a profile photo for a private ID card must remain optional.
- Separate private profile-photo use from permission to publish a photograph in a homepage banner, gallery or public notice. One permission must not imply the other.
- Provide a correction-request route for verified fields and show request status and decision reason.
- Keep an audit history of profile changes without unnecessarily retaining old photo files or sensitive values.

### 18.4 ID card lifecycle
- Include card issue date, current status and reissue history.
- Allow an authorised member to report a lost/incorrect card and request reissue; invalidate the prior verification reference when a replacement is issued.
- If a QR verification page is offered, show only minimum non-sensitive verification information and provide a way to revoke an exposed/old QR reference.
- Make downloaded cards clearly printable and readable on mobile; avoid tiny text and unnecessary personal details.

### 18.5 Examination and marks governance
- Add exam configuration fields for assessment name/type, section/level, assigned candidates, schedule, duration, attempt rules, maximum marks, pass criteria, instructions, publication date and access end date where relevant.
- Provide a candidate-facing exam instructions page and an accessible confirmation before starting.
- Save permitted progress safely and handle interrupted sessions with a clear recovery policy; do not promise recovery unless it has been tested.
- Separate examiner mark entry, reviewer moderation, final approval and result publication permissions.
- Support a marks correction/appeal request window after publication, with a reason, supporting note where appropriate, reviewer decision and version history.
- Provide moderation checks for missing marks, duplicate submissions, out-of-range values and inconsistent totals before publication.
- Keep an exam event log for assignment, attendance/status, assessment submission, marks changes, review and publication; do not expose internal security signals to candidates.
- Give candidates a clear result status: Not started, Submitted, Under evaluation, Returned/Correction required, Published or Absent/Not assessed, as applicable.
- Define who can reopen an attempt or schedule a retest; record the reason and approval.

### 18.6 Import, export and data quality
- Provide a controlled CSV/Excel import preview with column mapping, validation errors, duplicate detection and a downloadable error report before committing records.
- Imports must be transactional or provide a safe rollback/reconciliation path; never partially overwrite verified member data silently.
- Exports must show the selected date range, organisation scope, included fields and record count before download.
- Mask or omit sensitive fields by default; require a separate permission and recorded reason for restricted exports.
- Add data-quality dashboards for duplicate member records, missing required fields, unassigned members, invalid dates and inconsistent unit/patrol mappings.
- Provide archive and restore workflows for records; retain audit history according to a documented retention schedule.

### 18.7 Accessibility and mobile usability
- Ensure keyboard navigation, visible focus, labelled form controls, readable contrast, scalable text and meaningful error messages.
- Do not rely on colour alone for status; use text and icons/labels as well.
- Make tables usable on small screens through responsive cards or controlled horizontal scrolling.
- Provide image alternatives for meaningful banners and icons; respect reduced-motion preferences for launch animations.
- Keep essential actions reachable with touch-friendly controls and avoid time-limited popups that block access.

### 18.8 Help, support and service notices
- Add role-specific Help pages with short instructions for login, profile, ID card, marks, examiner tasks, member registration and common errors.
- Provide an in-portal “Report a problem” form that captures the page/module, a user-written description and a non-sensitive diagnostic reference; warn users not to enter passwords, OTPs or full identity numbers.
- Add a service-status/maintenance notice managed by Super Admin, with start/end time, affected modules and an update message.
- Provide a safe read-only maintenance mode for planned work where feasible; preserve data and prevent incomplete writes during maintenance.
- Keep a version history/release notes page linked to the launch popup and What's New area.

### 18.9 Backup, restore and operational readiness
- Show last successful backup, backup age, backup result and next scheduled backup where available.
- Document who can initiate/approve a restore and require a second confirmation for production restore.
- Test restore procedures periodically in a non-production environment; a backup is not considered verified until restoration has been tested.
- Add a deployment checklist covering database migrations, environment variables, redirects, storage rules, rollback and post-deploy smoke tests.
- Add monitoring for authentication failures, repeated permission denials, failed background jobs, storage errors and database connectivity without exposing secrets in the UI.
- Keep OYMS and CBT backup/restore procedures separate while their databases remain separate.

### 18.10 Additional acceptance tests
- Notifications are private, correctly targeted, deduplicated and do not disclose sensitive content.
- Password recovery and session revocation work without revealing whether an account exists.
- Photo permission for private profile use is separate from public-photo permission.
- Reissued ID cards invalidate old verification references where applicable.
- Examiners cannot publish marks unless explicitly granted that permission; candidates cannot see unpublished marks.
- Marks corrections and appeals preserve the original result and complete review history.
- Import preview catches invalid/duplicate data before any database write.
- Export preview shows scope and fields; restricted data remains masked/omitted by default.
- Accessibility and responsive checks pass on Android and desktop.
- Backup restoration is successfully tested before production release.

### Security and usability references
- OWASP Application Security Verification Standard (ASVS): https://owasp.org/www-project-application-security-verification-standard/
- OWASP ASVS security logging and error handling: https://github.com/OWASP/ASVS/blob/master/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md
- OWASP ASVS session management: https://github.com/OWASP/ASVS/blob/master/5.0/en/0x16-V7-Session-Management.md
- OWASP Developer Guide — ASVS overview: https://devguide.owasp.org/en/03-requirements/05-asvs/

