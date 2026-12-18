# Maintaining this repo

This page is for the Tensor team. The README is for students.

## Releasing a new APK

Each release is tagged with the version shown on the app's sign-in screen. The APK is always uploaded as `hivy.apk`, so the download link (`releases/latest/download/hivy.apk`) never changes.

1. Copy the release APK and name it `hivy.apk`. Upload only production builds (package `app.tensor.hivy`), never staging builds.
2. Create the release:

   ```
   gh release create v0.16.18 hivy.apk --title "Hivy 0.16.18" --notes "What changed, in a few lines"
   ```

   The newest release becomes "Latest", and the download link serves it automatically. Tag it with the app's version as `vX.Y.Z` and never as a pre-release: the app only offers releases tagged that way, and only when the version is higher than the one installed.
3. Attach the update manifest. From the Hivy app repository, with `gh` signed in:

   ```
   pnpm release:manifest v0.16.18 --dry-run   # check what phones will see
   pnpm release:manifest v0.16.18
   ```

   It adds `latest.json` to the release. The Android app reads it from `releases/latest/download/latest.json` to find updates; without it, phones fall back to GitHub's API, which allows only 60 requests an hour per network, so most update checks on campus Wi-Fi would fail.
4. Update the landing page:
   - add the release at the top of the `timeline` list in `index.html`, and move the `tl--latest` class and the "Latest" tag to it;
   - update the version in the "Download the APK" card;
   - update "What's new" in the README.

## Editing the landing page

The page is plain HTML and CSS with no build step. Pushing to `main` publishes it at https://sujay-197.github.io/hivy_tensor/ within a minute or two.

To preview it locally, run `python -m http.server 5180` in this folder and open http://localhost:5180.

| What | Where |
|---|---|
| All page content | `index.html` |
| Styles | `css/site.css`. It uses only design tokens, never raw colours or sizes |
| Design tokens and fonts | `css/tokens.css`, `css/fonts.css`, `fonts/`. These are copies from the app's design system; copy them again when it changes |
| Screenshots | `img/`, taken from the brochure |
| Brochure | `hivy-beta-brochure.pdf` |

## Feedback forms

Both forms belong to the Hivy Tensor Google account. Read responses in each form's Responses tab, or link it to a Google Sheet there. Screenshots from bug reports land in that account's Drive.

- Bug report: https://docs.google.com/forms/d/e/1FAIpQLSewViMEDhxQ4_1w6PyKngQjFw5Aox8ha734wy07MVtF_oEINg/viewform
- Feedback: https://docs.google.com/forms/d/e/1FAIpQLSfgvnN7cQgxgrO-DG7T2UCtlOnrMVs4zhS9GwcYzi2xWNrKnA/viewform

Still to do: add a contact email, if you want one, to the contact section of `index.html`.

The fonts are under the SIL Open Font License; see `fonts/OFL-*.txt`.
