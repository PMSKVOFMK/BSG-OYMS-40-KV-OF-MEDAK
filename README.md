# BSG OYMS — Combined Portal

Repository: `PMSKVOFMK/BSG-OYMS-40-KV-OF-MEDAK`

The portal contains the public OYMS landing page, role-based application shell, and a link to the existing CBT application. The consolidated feature requirements are documented in [SANKALP-2.0-MODULE-SPECIFICATION.md](./SANKALP-2.0-MODULE-SPECIFICATION.md).

## Existing CBT application
https://pmskvofmk.github.io/-BSG-CBT-EXAMINATION-PORTAL./

The CBT project currently uses the Supabase project configured in that repository. Its README describes the current database as a separate CBT database and results export as a manual process. This new OYMS landing page does not silently change that database or claim that the two applications already share tables/authentication.

## GitHub Pages
In this repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, then Save.

Expected site URL:
https://pmskvofmk.github.io/BSG-OYMS-40-KV-OF-MEDAK/

## Implementation status
- [x] Combined OYMS landing page
- [x] Separate Super Admin system-control dashboard shell (activity log and organisation hierarchy are UI placeholders pending backend tables and policies)
- [x] Remove Member Login option and member-login creation action from the normal portal UI; legacy member role remains in the database pending dependency review
- [x] Add PWA manifest, app icon, service worker and installable-app shell (Android installation and offline behaviour still require device testing)
- [x] Link to existing CBT portal
- [x] Consolidate the Sankalp 2.0 module requirements and implementation order in `SANKALP-2.0-MODULE-SPECIFICATION.md`
- [ ] Add and test District / Group organisation tables, role constraints and scoped RLS policies
- [ ] Add trusted audit-event logging and Super Admin-only audit read access
- [ ] Wire remaining OYMS module screens to tested database operations
- [ ] Connect OYMS and CBT to a deliberately unified Supabase schema/auth model
- [ ] Test role-based access and data migration before using real member records

Do not put Supabase service-role keys or other secrets in this public repository. A shared database requires schema and access-policy migration, not just copying a URL/key into both frontends.


## Current development branch status

The `phase-1-secure-foundation` branch contains the latest review work. The Super Admin now has a distinct system-control landing page with separate navigation for activity/security logs, homepage slides, organisation hierarchy and user/role management. The activity log and District/Group management screens are deliberately labelled as not connected until their database schema, trusted audit logging and RLS permissions are implemented and tested.

The Android PWA shell is present through `manifest.webmanifest`, `icon.svg` and `sw.js`. It caches only same-origin application-shell files and does not cache Supabase API traffic. Install prompt behaviour, icon compatibility and offline handling still require testing on an Android device. The public `main` branch has not been updated by this development work.

The normal UI no longer offers member sign-in or member-login creation. The legacy `member` role and `create-member-login` Edge Function have not been deleted from Supabase because existing dependencies must be checked before destructive changes. District and Group roles have not been added to the database yet; the hierarchy is currently a labelled UI specification only.
