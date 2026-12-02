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
