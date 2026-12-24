# AutoAuth privacy policy — release candidate 0.9.2

AutoAuth by Nikpole stores account names, usernames, passwords, groups, favorites and preferences in browser-local extension storage. No AutoAuth cloud account, analytics or advertising service is used. Local storage is not encrypted by AutoAuth.

The extension detects potential login fields on HTTP/HTTPS pages locally. On explicit account selection and confirmation it fills login fields or responds to a pending top-level HTTP authentication challenge. Websites can read filled fields; HTTP may expose credentials in transit. AutoAuth does not submit ordinary HTML forms itself.

Manual clipboard actions copy credentials to the system clipboard. Export creates a local JSON file, optionally encrypted using AES-GCM with a password-derived key. Unprotected exports contain plaintext credentials. Imports are processed locally. Delete accounts in the extension or remove extension data through the browser; exported files and clipboard contents must be managed separately.

An explicit version check contacts the public GitHub API without sending saved accounts. GitHub receives ordinary connection metadata. External GitHub and Boosty links open their respective services, which have separate privacy policies. Donations are optional and do not unlock functionality.

Contact: https://github.com/golovanovnv-art/autoauth/issues — never include passwords or export files in reports.

This candidate policy reflects static source review; final browser testing remains pending.
