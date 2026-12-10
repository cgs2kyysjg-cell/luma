# _archive

Files kept in the repo but intentionally not served from the public site.

## investors.html

The original data-room page. Contained forward-looking claims (Lesotho MoU,
anchor pharma LOI, pilot agreements, "measured fact in our pilot") that were
aspirational, not literal. Removed from `public/` on 2026-12-10 so the live
site stays truthful for SPC reviewers.

To revive:
1. Move back into `public/`.
2. Uncomment the `/investors` route in `server.js` (and remove the 404
   middleware that blocks `/investors*`).
3. Rewrite every claim as an explicit plan ("aims to", "planned", "target")
   before making the page reachable again.
