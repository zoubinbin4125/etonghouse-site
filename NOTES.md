# ETONG website handoff

## Current release — 2026-12-27 (北京时间)

- Repository: `zoubinbin4125/etonghouse-site`; GitHub Pages branch: `main`; custom domain: `www.etonghouse.com`.
- Homepage now leads with ETONG capsule houses, factory manufacturing and complete-unit export inquiries, followed by Design Studio, real-unit walkthroughs, existing digital tools and project contact.
- Existing tool-focused homepage is preserved at `/digital-tools/`. Free kit, calculator and services remain available. Contact retains the previous tool inquiry/copy functionality and adds capsule-house/CAD inquiry access.
- E25 STEP Starter original list price USD 39: STEP frame + README only. E40-0001 R2.1 original list price USD 199: 104-file research archive with 3DM/DWG/DXF and supporting documentation. Buyer limitations and Custom License are visible before purchase links. E40 mixed-revision/S19/panel-22 limitations remain visible.
- 18 ETONG-only optimized WebP assets total 1,417,780 bytes. Source PNG files remain untouched outside the repository. Local YouTube thumbnails were downloaded from official `i.ytimg.com` URLs.
- Eight user-supplied social links appear in the homepage footer and all retained substantive pages. External links use `_blank` and `noopener noreferrer`. No tracking parameters added.
- No changes to CNAME, platform listings, site-tool prices or calculator logic.

## YouTube verification and open issue

Both video pages (`CvDZx1BLfS0`, `b4ETDKn2I4o`) return:

- `ownerChannelName` / `author`: `Just Stephanie Su 🇨🇳`
- `ownerProfileUrl`: `http://www.youtube.com/@JustStephanieSu1226`
- `channelId` / `externalChannelId`: `UCLPUinsUgctbIFRNtOKpJPQ`

The explicitly requested URL `https://www.youtube.com/@stephaniesu-etong` returned HTTP 404 on 2026-12-27. It is retained as instructed, alongside a functioning verified channel-ID link: `https://www.youtube.com/channel/UCLPUinsUgctbIFRNtOKpJPQ`. Do not describe the two handles as verified equivalents. Follow up with the owner before replacing their specified URL.

## Verification and deployment

- Static site; no bundler/build step. Validate HTML, parse CSS, syntax-check scripts, check local paths and run headless browser tests.
- Screenshots and detailed check output are stored in the ETONG validation project's `evidence_website/` folder outside the repository; original site archived in a git bundle there.
- The terminal has no GitHub login; ordinary push preflight failed. The connected GitHub plugin was verified as `zoubinbin4125`, with write permission on this repository. Deployment uses Git object creation plus a non-forced ref update with an expected-parent check. Preserve the local release commit as an audit branch and fast-forward the local main afterward.
- External checks: video URLs/verified channel and several social/store links respond 200. CGTrader product pages respond 202 (challenge), Patreon individual product pages 403, LinkedIn 999; Threads redirects to login. These are accessibility limits, not verified full product-page reads.
- Full deployment result, commit IDs, asset hashes and Chinese copy check version belong in `ETONG-Patreon-7Day-Validation-20261227/10-ETONG官网升级结果.md` and its evidence folder.

## Production verification — 2026-12-27 (北京时间)

- Release commit `5876fc11a8c4012e428216aabd6e53b951aac634`; content tree exactly matches local audit commit `24da7f462aacc35a1f09f27b7b78ce360da4c9a5`.
- GitHub Pages build and deployment run `52082117503` completed successfully.
- Public `https://www.etonghouse.com/` returns HTTP 200. Fourteen headless production browser checks passed, including responsive layouts, image loading, menus, previews, calculator updates and contact template copying.
- All 28 checked online files match the local published content byte-for-byte: homepage, retained substantive pages, CNAME, CSS/JS and all 18 WebP assets.
- Desktop/mobile production screenshots are in the validation project's `evidence_website/online-*.png`.
- Seven local tracked files temporarily matched the old baseline after switching/pulling. They were backed up, verified against the original commit and restored from the published commit; no distinct user edits were overwritten. Cause not established.

## Next

Confirm the intended YouTube handle. Keep physical-unit supply, digital research packs and custom tools as separate offers. Repeat production checks after future changes.
