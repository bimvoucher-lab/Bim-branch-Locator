# BIM Branch Locator - handover

Last updated: 26 Dec 2026.

## Live product

- App: https://bimvoucher-lab.github.io/Bim-branch-Locator/
- Repo: https://github.com/bimvoucher-lab/Bim-branch-Locator (public, branch `main`, Pages built from `/`)
- Build at handover: `c400719c4e59da79f6169bac3c0be2ec961af227`
- Source of truth in the workspace: `BIM-Branch-Directory-served.html`; the published copy is `pages/index.html` (plus `pages/manifest.webmanifest`, `pages/sw.js`, `pages/icons/`). They are identical files; keep them in sync.

## Apps Script backend

- Deployment (JSON API, used by the page): `https://script.google.com/macros/s/AKfycbztDAxAISKieAoTWUDVgQIbjftbHnaaol1iOC4pk8kTPzGq1auzYzFGrw5_Dq9-9tA/exec`
- Deployment ID: `AKfycbztDAxAISKieAoTWUDVgQIbjftbHnaaol1iOC4pk8kTPzGq1auzYzFGrw5_Dq9-9tA`
- Version at handover: 5 (Dec 25 2026, 5:50 PM). Execute as: Me. Access: Anyone.
- Project: https://script.google.com/home/projects/1VvlhmWi0hBTsXzGJ7LcuB_sGz4ZnXNTiZ7bSgkFEFUVBohcp7Wq-vEkj/edit (account `bim.voucher@gmail.com`)
- Script source: `Code.gs` in the workspace. It answers `GET ?api=1&action=users` and `POST {action: addUser | setActive | deleteUser | ...}` with `text/plain` bodies.

### Redeploy steps

1. Open the project above, paste the current `Code.gs` into the editor, save ("Save project to Drive").
2. Deploy -> Manage deployments -> pencil (edit) on the existing deployment -> Version: **New version** -> Deploy.
3. Keep the same deployment ID: the page's default write URL depends on it.
4. Verify: `GET <deployment>?api=1&action=users` returns the header row plus the accounts, and a `POST {"action":"setActive","username":"nobody","active":"FALSE"}` answers `no such user` (not `unknown action`).

## Sheet

- Spreadsheet: `1GUm-cEmMJVsEbc9hMw5IIl16cuPVpRo4GDYJWOxz_4Y`
- `Sheet1`: 466 branch rows (the branch data - do not restructure).
- `Users` tab contract, columns in this order:
  `username | passwordHash | displayName | phone | permissions | active | updatedAt`
  - `passwordHash` = lowercase hex SHA-256 of `bim-branch-locator-v1:` + the plain password. Plain passwords are never written anywhere.
  - `permissions` = comma list of `branches,map,phones,internet,distances,add,edit,admin`.
  - `active` = `TRUE` / `FALSE`. Sign-in is refused when it is not TRUE; the check re-reads this tab on every sign-in, so disabling an account takes effect on all devices at once.
- The sheet is readable by link, so the login is an access gate, not a secret store. Anyone with the link can read the hashes.

## Behaviour that matters

- Accounts come from the `Users` tab. When it answers, it is the whole list; accounts that exist only in a device's local storage are not shown. The local store is used only when the sheet is unreachable, with a notice on the sign-in card.
- Write endpoint default: the `/exec` URL above (`DEFAULT_WRITE_URL` in the page). Reads of branch data use the sheet CSV/API.
- Never navigate to a Google page after login: the script.google.com account conflict breaks the app on Taha's Android browsers.
- Theme: light/dark toggle in the top bar, only after sign-in; saved per device as `bim.theme`; follows the device setting when nothing is saved. The sign-in screen keeps its own day/night scene and is deliberately not themed.

## Still per-device (localStorage, not in the sheet)

- Theme choice (`bim.theme`), language (`bim.lang`), session (`bim.session`).
- Passkey enrolment.
- Distance hub choice and its data.
- Store on/off state and profile photos in the store panel.
- The add-branch queue and retry list (branches added offline before they reach the sheet).

## Open items

- Official BIM logo asset from Taha: the current logo is a placeholder image plus CSS-drawn marks.
- Store on/off state and profile photos are still per device; they are not in the sheet yet.
- No self-registration: only an admin can add accounts, and only from Settings -> Users.
- Permission flags hide UI and search results; they are not server-side enforcement.
- `fatima.ahmed` exists in the `Users` tab without a password hash until an admin sets one.

## Publishing

Push the files under `pages/` to the repo root (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`) and poll `https://api.github.com/repos/bimvoucher-lab/Bim-branch-Locator/pages/builds/latest` until `status` is `built`. Credentials for that repo are held in the agent sandbox, not in this repo. Always syntax-check every `<script>` block in `pages/index.html` before pushing.
