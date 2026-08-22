# ClipSky2 Privacy Policy

Last updated: August 22, 2026

Cool Sky ("we," "us," or "our") sets out the following privacy policy regarding the handling of user information in the Windows desktop application "ClipSky2" (the "App").

## 1. Information We Collect

The App does **not collect or transmit** any personal information from users.

The only data the App handles is the clipboard text history that the user has copied, which is processed as follows:

- Clipboard history is stored only in a local folder on the user's own PC (`%LOCALAPPDATA%\ClipSky2\`).
- The stored file is encrypted using the Windows Data Protection API (DPAPI, `CurrentUser` scope) and can only be decrypted when signed in with the same Windows user account.
- This data is never transmitted to our servers or to any third-party server.
- The App does not perform any internet communication (it currently has no update checks, usage analytics, ad delivery, or crash reporting features).

## 2. Cookies and Tracking Technologies

The App does not use cookies, tracking technologies, analytics tools, or advertising SDKs of any kind.

## 3. Disclosure to Third Parties

As described above, because the App does not transmit information externally, no information is disclosed or shared with third parties.

## 4. Deleting Your Data

Clipboard history can be deleted at any time by any of the following methods:

- Deleting individual entries from the history list within the App
- Manually deleting `%LOCALAPPDATA%\ClipSky2\history.dat`
- Uninstalling the App

## 5. Permissions

The App runs with standard user privileges (asInvoker) and does not require administrator rights. It reads clipboard contents and monitors keyboard input (for the global hotkey and auto-paste features), but as described above, this information is used only for local storage and is never transmitted externally.

## 6. Age Rating

The App is intended for all ages and does not collect information or impose restrictions based on age.

## 7. Changes to This Policy

If future feature additions (e.g., cloud sync, usage analytics) change how data is handled, this policy will be revised, and the update date will be clearly noted both within the App and on this page.

## 8. Contact

For questions regarding this policy, please contact:

- Email: cool.sky.ys@gmail.com

---

[日本語版](privacy-policy.md)
