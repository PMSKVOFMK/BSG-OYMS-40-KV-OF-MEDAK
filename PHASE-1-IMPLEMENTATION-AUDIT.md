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
