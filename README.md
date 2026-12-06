# Slipstream Wilderness First Aid website

Static site published through Netlify. No build step. Publish directory: repository root.

- Pages are plain HTML in folders (for example `membership/index.html`). Styles are in `assets/styles.css`.
- Forms (`join`, `waitlist`, `team-quote`, `collapse`, `pro-application`) use Netlify Forms. Turn on form detection in the Netlify project settings.
- Pro sign in uses Netlify Identity. In Netlify: enable Identity, set registration to invite only, invite each approved pro, and give them the role `pro`. The rules in `_redirects` serve `/pro/rates/` only to that role.
- `assets/pro-auth.js` is a bundled copy of `@netlify/identity` plus the sign-in page logic.
- Every page carries a `noindex` tag while the site is in preview. Remove it at launch.
- All prices are provisional until approved.
