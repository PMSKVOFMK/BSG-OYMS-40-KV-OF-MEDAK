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
- [x] Link to existing CBT portal
- [x] Consolidate the Sankalp 2.0 module requirements and implementation order in `SANKALP-2.0-MODULE-SPECIFICATION.md`
- [ ] Wire remaining OYMS module screens to tested database operations
- [ ] Connect OYMS and CBT to a deliberately unified Supabase schema/auth model
- [ ] Test role-based access and data migration before using real member records

Do not put Supabase service-role keys or other secrets in this public repository. A shared database requires schema and access-policy migration, not just copying a URL/key into both frontends.
