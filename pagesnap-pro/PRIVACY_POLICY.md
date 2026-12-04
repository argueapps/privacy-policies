<!-- Generated from PRIVACY.md by npm run privacy. Edit PRIVACY.md instead. -->

# Privacy Policy for PageSnap Pro

**Effective date:** December 4, 2026 · **Last updated:** December 4, 2026

This policy explains how **PageSnap Pro - Full Page Screen Capture & Saver** ("PageSnap Pro", "the extension") handles information. It is written to meet the Google Chrome Web Store Developer Program Policies.

## Summary

PageSnap Pro has no server. It collects no analytics, shows no ads, and never sends your captures, page content or settings to the developer or to any third party. Everything it makes stays on your device until you choose to save or share it.

## Single purpose

PageSnap Pro captures the web page you are viewing, as a screenshot or as a saved copy of the page, and lets you annotate it and save it as an image, PDF, HTML or Markdown file.

## What the extension accesses

- **The current tab, only when you ask.** The extension reads the tab you are on only after you start a capture or export from the toolbar popup or the keyboard shortcut. It reads the page's appearance, text and structure to produce the file you asked for.
- **Nothing in the background.** It does not read your browsing history, other tabs, form entries, cookies or bookmarks, and it does not watch the pages you visit.

## What the extension stores

| Data | Where it is kept | How long |
| :--- | :--- | :--- |
| Captures being edited | Extension storage on your device (IndexedDB) | Until you close the editor tab or an instant download finishes. Anything left over is removed when the browser starts or you make another capture |
| Saved files | Your downloads folder | Until you delete them. The extension keeps no copy |
| Settings (theme, formats, PDF options, file name template) | `chrome.storage.sync` | Until you change them or remove the extension. Chrome may sync them across browsers where you are signed in |
| "What's new" notice after an update | `chrome.storage.local` | Until you close the notice |

Settings contain preferences only, never page content.

## Network requests

- **Single-File HTML** downloads the page's own stylesheets, images and fonts so it can embed them in the saved file. These requests go to the sites that host those files, the same as when you view the page, and may include that site's cookies just as the page itself would.
- **Saved HTML files** may still load some assets from the web when they open, if those assets could not be embedded.
- The extension makes no other network requests. Nothing is sent to the developer.

## Sensitive content

Screenshots and saved pages contain whatever was on the page. Password field values are never written to Single-File HTML, but a screenshot shows anything visible on screen. Use the Redact tool, which replaces the pixels with a solid black box, before you share a capture.

## Permissions

| Permission | Why it is needed |
| :--- | :--- |
| `activeTab` | Access the current tab, only after you click the extension or use its shortcut |
| `scripting` | Run the capture code in that tab |
| `downloads` | Save the files you export |
| `storage` | Keep your settings and the capture you are editing |
| `offscreen` | Build instant downloads without opening a tab |
| `debugger` | Used only for Precise Capture and Text PDF, on the current tab, while you run them. Chrome shows a banner during that time. Chrome requires this permission at install and does not allow it to be optional |
| All sites (optional, off by default) | Requested only when you turn on "Embed Assets From Other Sites" in Settings, so Single-File HTML can include files hosted on other domains. You can turn it off there at any time |

## Chrome Web Store user data policy

PageSnap Pro's use of information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements:

- It does not sell or transfer user data to third parties.
- It does not use or transfer user data for advertising, credit checks or lending.
- It does not use or transfer user data for any purpose unrelated to its single purpose.
- No person, including the developer, reads your captures or page content.

## Removing your data

Close the editor tab to delete a capture. Removing the extension from Chrome deletes its settings and any stored captures. Files you saved stay in your downloads folder until you delete them.

## Children

PageSnap Pro is a general-purpose tool. It does not knowingly collect information from anyone, including children.

## Changes to this policy

If the way PageSnap Pro handles information changes, this policy will be updated and the "Last updated" date above will change. The extension's "What's new" notice will mention any change that affects your data.

## Contact

Questions about this policy or the extension can be raised on the project's issue tracker: [github.com/drarahimi/save-full-page/issues](https://github.com/drarahimi/save-full-page/issues).
