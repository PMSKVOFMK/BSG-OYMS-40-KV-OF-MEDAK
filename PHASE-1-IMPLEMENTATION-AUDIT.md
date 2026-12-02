# SANKALP OYMS 2.0 — Phase 1 implementation audit

Date: 2 December 2026
Branch: `phase-1-secure-foundation`

## Scope and evidence

This is a read-only audit of the current repository files `index.html`, `README.md`, and `SANKALP-2.0-MODULE-SPECIFICATION.md`. No production database, authentication policy, storage policy, or member record was changed. The live GitHub Pages URL could not be independently fetched during this check.

The repository is a small static GitHub Pages application, not a conventional package-managed React/Vite project. The application UI and JavaScript are currently in the root `index.html`.

## Verified current state

- A public homepage, separate login screen, role-based portal shell, module preview pages and a link to the separate CBT portal exist.
- The frontend initializes Supabase using the OYMS project URL and a publishable key. No service-role key was found in the inspected source.
- Login uses Supabase email/password authentication, then reads `user_profiles` for role and institution details.
- Member dashboard reads one `bsg_members` row linked to the signed-in user.
- Member registration is explicitly preview-only: the submit handler displays an alert and does not save a record.
- Several module screens are placeholders or explanatory previews; they do not yet perform the described workflows.
- Homepage slide management calls Supabase Storage and the `oyms_homepage_slides` table for upload, edit, publish/unpublish, ordering and deletion. Its actual safety depends on database RLS and Storage policies, which have not yet been verified.
- Member records are queried from `bsg_members`; the frontend relies on backend policies for data scoping.
- The source contains a `create-member-login` Edge Function invocation and a Member role/dashboard. This conflicts with the consolidated product decision that ordinary members are records only and do not receive portal accounts.
- The login form asks for an email address and includes a role selector. The intended leader-only account model and seven-digit Login ID convention are not yet implemented in the inspected login flow.
- The member registration fields in `index.html` do not match the exact registration field order and scope in the consolidated module specification.
- The dashboard metrics currently show em-dash placeholders rather than live database counts.
- The public homepage contains a generic crest character rather than approved official artwork. No replacement logo should be invented.
- The CBT portal is linked as a separate service. The README explicitly says shared authentication/database integration and automatic result transfer are not complete.

## Critical issues to resolve before operational use

1. **Backend authorization:** verify RLS policies on every table and Storage bucket. Client-side role checks and hidden navigation are not security controls.
2. **Role model:** remove the ordinary Member login path and member-account creation flow in line with the agreed four-tier account model, after confirming the existing database relationships.
3. **Login identifier:** design a secure mapping from the seven-digit Login ID to Supabase authentication without exposing account existence or storing plaintext passwords.
4. **Registration data model:** reconcile the current demo form with the approved specification before enabling writes.
5. **Slide manager:** verify Super Admin-only table and Storage policies, safe URL validation, file limits and archive/delete behavior before relying on it.
6. **Database compatibility:** inspect existing tables, columns, constraints, triggers, Edge Functions and RLS policies before preparing any migration. Do not reset or recreate the project.
7. **CBT separation:** preserve the separate CBT Supabase project. No shared database or identity migration should be attempted in this phase.

## Recommended implementation order

### Phase 1A — backend and authentication audit
- Inspect the OYMS Supabase schema, RLS policies, Storage policies, Edge Functions and Auth configuration read-only.
- Identify current Super Admin and administrator role records without exposing credentials.
- Produce a migration plan and backup/rollback checklist; do not apply schema changes yet.

### Phase 1B — secure account model
- Implement Super Admin, Admin, Unit Leader and Patrol Leader/Sixer roles.
- Enforce all permissions server-side with RLS and, where appropriate, trusted server-side role claims.
- Remove member self-login and member account creation from the product flow; retain member profile pages only as authorised leader/admin views until a member-facing access policy is separately approved.
- Support seven-digit Login ID mapping, secure password reset, forced first-login password change and session revocation.

### Phase 1C — Super Admin dashboard
- Replace placeholder metrics with scoped, database-backed counts and clear empty/loading/error states.
- Add role/account management, organisation structure, audit view and system status only after their backend operations and policies pass tests.
- Verify homepage slide controls against database and Storage policies.

### Phase 1D — release checks
- Test each role against allowed and denied actions, including cross-unit and cross-patrol access attempts.
- Test on Android and desktop.
- Verify backups and restore procedure before using live member data.
- Deploy only after acceptance tests pass; then verify the public URL and record the deployment result.

## Current completion status

This audit is a planning and inspection artifact only. It does not mean authentication, database permissions, dashboard modules or deployment have been fixed. The next safe technical action is a read-only inspection of the existing OYMS Supabase schema and policies.


## Supabase backend inspection — read-only findings

Project checked: `ohfbxmiwioqlxhqdaxgb` (`KVS-OYMS-SHARED-DB`), status `ACTIVE_HEALTHY`, PostgreSQL 17. The separate CBT project remains `azeeowmwxbgppepyiotb`; it was not modified.

### Schema and data footprint
- The public schema currently has the core tables: `institutions`, `institution_applications`, `user_profiles`, `bsg_units`, `bsg_patrols`, `bsg_members`, `attendance_sessions`, `attendance_records`, `notices`, `patrol_responses`, and `oyms_homepage_slides`.
- RLS is enabled on each of these listed public tables.
- The operational tables reported zero rows at the time of inspection; `oyms_homepage_slides` reported four rows. No member names, email addresses, credentials or other member-row contents were queried.
- Existing migrations include the multi-institution foundation, notices, helper-function grants, member profile/linking, patrol-leader field restrictions and homepage slideshow.
- Existing roles in `user_profiles.role` include `super_admin`, `institution_admin`, `unit_leader`, `patrol_leader` and `member`. The database check constraint therefore still permits the member role.

### Existing access policies
- Member records have scoped SELECT policies for Super Admin, institution Admin, assigned Unit Leader and assigned Patrol Leader, plus a linked-member self-read policy.
- Member INSERT is limited to records with no linked user and Super Admin / institution Admin / assigned Unit Leader.
- Member UPDATE is limited to Super Admin / institution Admin / assigned Unit Leader.
- Unit and patrol policies include role and institution/unit/patrol scope checks.
- Attendance policies restrict reads and writes by role and assigned unit/patrol.
- User profile reads are own-profile or manager-scope; inserts/updates use the private `can_manage_user_profile` helper.
- Homepage slide table management is Super Admin-only. Published slide rows are publicly readable.
- The `oyms-homepage-slides` Storage bucket is public, has a 12 MiB limit and permits PNG, JPEG, WebP, MP4 and WebM. Storage INSERT/UPDATE/DELETE policies restrict writes to Super Admin accounts; public read is enabled for that bucket.

These policy definitions look deliberately scoped, but RLS being enabled and policies existing do not by themselves prove the entire authorization model is correct. Role-by-role positive and negative tests are still required.

### Active Edge Functions
- `manage-leader-account`: active, JWT verification enabled. Its source validates the caller's role and restricts account creation to the intended hierarchy: Super Admin creates institution Admin; institution Admin creates Unit/Patrol Leaders; Unit Leader creates Patrol Leaders for its assigned unit.
- `create-member-login`: active, JWT verification enabled. Its source explicitly creates ordinary Member Auth accounts and links them to member rows. This is inconsistent with the latest leader-only account decision. Do not invoke it for new member accounts; remove or retire it only after confirming no existing process depends on it.

### Security advisory
Supabase's current security checks report one warning: **Leaked Password Protection is disabled**. Enable it in Auth password security settings before production use, then re-run security checks. This was observed as a warning; no Auth setting was changed during this audit.

### Next technical gate
Before changing schema or auth:
1. Confirm the intended first Super Admin account and recovery contact through the Supabase dashboard (do not send passwords or keys in chat).
2. Review the existing `manage-leader-account` function's full lifecycle and test it with non-production accounts.
3. Decide whether the Member role is removed from the database constraint now or retained only for legacy linked records; the agreed normal workflow must not create member accounts.
4. Test RLS with representative accounts for every role, including cross-institution, cross-unit and cross-patrol denial cases.
5. Prepare a reviewed migration and rollback/backup plan. No production DDL or Edge Function deployment has been performed in this audit.
