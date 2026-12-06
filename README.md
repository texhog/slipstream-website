# Slipstream Wilderness First Aid website

Static site published through Netlify. No build step. Publish directory: repository root.

- Pages are plain HTML in folders (for example `membership/index.html`). Styles are in `assets/styles.css`.
- Forms (`join`, `waitlist`, `team-quote`, `collapse`, `pro-application`) use Netlify Forms. Turn on form detection in the Netlify project settings.
- Pro sign in uses Netlify Identity. In Netlify: enable Identity, set registration to invite only, invite each approved pro, and give them the role `pro`. The rules in `_redirects` serve `/pro/rates/` only to that role.
- `assets/pro-auth.js` is a bundled copy of `@netlify/identity` plus the sign-in page logic.
- Every page carries a `noindex` tag while the site is in preview. Remove it at launch.
- All prices are provisional until approved.

## Plans and prices (December 2026)

| Plan | Per month | Three-year total | What it includes |
|---|---|---|---|
| Wilderness First Aid Plan | $9 | $324 | All online courses and online certification |
| Essential WFA | $17 | $612 | Adds the 50-hour Essential workshops, in person |
| Advanced WFA | $39 | $1,404 | Adds the 90-hour Advanced workshops, in person |
| Expedition | $75 | $2,700 | Adds 12 hours of 1:1 instruction, and a preview of Collapse |

- Each plan includes everything in the plans above it. Plans are billed monthly for 36 months.
- One-time workshop prices equal the three-year total of the matching plan: 50-hour workshop $612, 90-hour workshop $1,404.
- Online is the exception. One-time online prices stay on their own (20-hour $219, 35-hour $329). Everything online is included for $9 a month.
- Every course shows two buttons: Membership and One-time payment.
- There are no workshop fees or workshop discounts. A member who wants more moves up and pays the difference between the two plans for the full three years.
- Pro prices on `pro/rates/` are the public prices less 40% (Essential WFA and single courses), 45% (Advanced WFA), and 50% (Expedition).
- `membership/compare/` is the plan comparison page. `compare/` compares membership with a single course.
- The stylesheet link carries a version (`styles.css?v=...`). Change the version whenever `assets/styles.css` changes, so browsers load the new file.
- The membership explainer video is in `assets/video/` (video, poster image, and captions). The file names carry a version (`v1`). Use a new version number when the video changes.
