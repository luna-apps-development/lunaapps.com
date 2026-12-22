# lunaapps.com

Static website for Luna Apps, published with GitHub Pages at
<https://www.lunaapps.com/>.

## Pages

| Path | Content | Source of truth |
| --- | --- | --- |
| `/` | Home page | This repository |
| `/time-tracker/privacy/` | Time Tracker privacy policy | `docs/privacy-policy.md` in the private `time-tracker` repository |

Published URLs are permanent. Apps and store listings link to them, so never
move or rename a published page.

## Updating a privacy policy

1. Change the canonical policy in the app repository, including its effective
   date.
2. Copy the same text into the page here. Keep the wording identical.
3. Publish the page before releasing an app build that depends on it.

## Hosting

GitHub Pages serves the `main` branch root. `CNAME` sets the custom domain
`www.lunaapps.com`; `.nojekyll` disables Jekyll processing. DNS for
`lunaapps.com` is managed at the domain registrar. Mail records (MX) are
unrelated to this site and must not be changed when updating web records.
