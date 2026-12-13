**Effective date:** December 13, 2026

**Applies to:** Awin Helper for Chrome and Edge, version 3.1 and later. You can check your version on your browser's extensions page.

Awin Helper is a community-developed, open-source extension maintained by its developer, Andrew Niziolek. **It is not made, owned, operated, or endorsed by Awin.** The code is public at [github.com/andrewNiziolek/Aw-Helper-Extension](https://github.com/andrewNiziolek/Aw-Helper-Extension) (AGPL-3.0-or-later), so anyone can check this policy against it.

This policy covers the extension only: the toolbar popup ("Glance"), the side panel ("Dock"), and the scripts it runs on pages. Websites you visit, Awin, Salesforce, the extension stores, and pages the extension opens for you (such as release notes) have their own policies.

## In short

- Page analysis happens in your browser. **Nothing the extension reads from a page leaves your browser.** There are no accounts.
- Opt-in usage analytics is **used only to learn which features help and which need work, never to see what you are doing or which sites you visit.** It counts feature use (for example, "Test URL was clicked"). It never sends URLs, site names, advertiser IDs (MIDs), page content, or anything you type.
- Analytics is **off until you allow it**. You are asked once; you can change your answer anytime in **Settings → Privacy**. When it is off, nothing is sent.

## What the extension reads on web pages

A detection script runs on `http` and `https` pages to show what technology a site uses. It reads:

- **Script and resource addresses** and **page markup** (the generator meta tag, specific elements, and inline script text up to 50,000 characters per script), to recognize platforms, tag managers, the Awin MasterTag, and consent banners.
- **Specific first-party cookies** visible to the page (`document.cookie`): Awin tracking cookies, and cookies from OneTrust, Cookiebot, Iubenda, Osano, SourcePoint, and Shopify to show which consent categories are accepted. It cannot read HttpOnly cookies and does not use the cookies permission.
- **Shopify store address** (`myshopify.com`), requesting the site's own `/meta.json` if needed.
- **App IDs** for iOS and Android, from app-store meta tags and the site's web app manifest if linked.

The `/meta.json` and manifest requests go to the site you are already on, not to the developer. Results are kept in session storage for that tab, shown in Glance and Dock, counted on the toolbar badge, and logged to that page's developer console on your device.

**Salesforce (`*.lightning.force.com`):** On case pages the extension reads the MID from the "Program (Signed Product) Details" card and the record ID from the page address, then adds a shortcut panel and fills the Dock tools. The MID is kept in session storage for that tab only.

**Awin UI (`ui.awin.com`, `app.awin.com`) and other tabs:** When Glance or Dock is open, the extension reads the active tab's address to show its host name, find an MID in it, and match detection results to the tab. The address is not stored or sent.

**Clipboard:** Some buttons copy text (for example, a Shopify address or Awin click cookie) when you click them. The extension never reads your clipboard.

## What it stores on your device

Everything is in your browser's extension storage. Browser sync storage is not used.

| What | Key(s) | Kept until |
|---|---|---|
| Clipboard boxes (Merchant ID, Commission Rate, Network Fee) and when they were last saved | `awh_MIDSave`, `awh_CRSave`, `awh_NFSave`, `awh_clip_saved_at` | You press **Clear**, auto-clear runs (if set), or you remove the extension |
| Tech/Simple view | `awh_modeSwitch` | You remove the extension |
| Theme (also cached in the extension's `localStorage`) | `awh_theme_mode`, `awh_theme_cache` | You remove the extension |
| Dismissed announcements | `awh_dismissedAnnIds` | You remove the extension |
| Settings: Market, update notes, Salesforce panel, toolbar badge, Glance cards, tab-group options, clipboard auto-clear (off, 1, 8, or 24 hours), analytics, and feedback, plus whether you have answered the analytics prompt | `awh_` setting keys, `awh_analytics_prompted` | You remove the extension |
| Random install ID | `awh_install_id` | You remove the extension |
| Feature-flag cache, feedback prompt counters, and whether you have used an Awin-specific feature | `awh_flags_cache`, `awh_feedback_last_shown`, `awh_feedback_count`, `awh_seen_awin_workflow` | You remove the extension |
| Detection results per tab (session) | `awh_det_<tab id>` | The tab reloads or closes, or the browser closes |
| MID on a Salesforce tab (session) | `awh_sf_mid_<tab id>` | The tab closes or the browser closes |
| Analytics session and failed-send count (session, only when analytics is on) | `awh_ga_session`, `awh_ga_fail_count` | The browser closes |

Removing the extension deletes all of it.

## Usage analytics

### Why it exists

Analytics answers one question: **which features are used, and how often, in which regions and browsers**, so effort goes to what helps people. It is not built to monitor anyone. It cannot tell which sites you reviewed, which advertisers you worked on, or what you typed.

### How it works

- Events go from the extension's background script straight to **Google Analytics 4** (Measurement Protocol, `https://www.google-analytics.com/mp/collect`). No Google script is loaded into any page.
- Only events and values on a fixed allowlist can be sent; anything else is dropped. If a build has no analytics configuration, analytics stays off.
- Events are sent only when you use Glance, Dock, or the Salesforce panel, when you change a setting, when the extension installs or updates, or when the extension itself hits an error. Ordinary browsing sends nothing.
- **Analytics is opt-in and off by default.** The first time you open Glance or Dock after installing or updating, you are asked whether to share usage stats. Nothing is sent unless you choose **Allow**. You can change this anytime with the usage analytics switch in **Settings → Privacy**, and turning it off stops sending immediately. "Was this helpful?" prompts have their own switch.
- Analytics is pseudonymous: a random install ID, created the first time it is needed, is sent as the GA `client_id` so events from one installation can be counted together. It is not linked to your name, email, or any account. Reinstalling creates a new one.

### What is sent

| Event | Contains | When |
|---|---|---|
| `surface_open` | popup or side panel | Glance or Dock opens |
| `tool_used` | which tool (New Implementation tabs, Internal Review tabs, Test URL, Provider Area, Open Dock, copy Shopify address, clipboard save/clear, Salesforce fill or MID link, or a docs chip), which view, and for a docs chip the detected technology it belongs to (for example `shopify`) | You use a tool |
| `theme_change` | `system`, `light`, or `dark` | You change the theme |
| `setting_changed` | setting name and new value (lists only as a count) | You change a setting |
| `ext_lifecycle` | `update` (an install is never sent, because analytics is off until you allow it) | The extension updates |
| `extension_error` | where (popup, side panel, Salesforce, background) and the error's type name only | An unexpected error |
| `feedback_given` | the tool, and up/down/dismiss | You answer "Was this helpful?" |
| `detection_feedback` | detector name, and `false_positive` or `missed` | You report a wrong or missing detection |
| `announcement_view` / `announcement_dismiss` | announcement ID | You see or dismiss one |
| `flag_exposure` | feature flag name | A rolled-out feature is first used |
| `review_context` | page type (advertiser site, Awin UI, Salesforce, shop admin, other) and categories for platform, tag manager, consent tool, and whether the MasterTag is present (for example "Shopify", "OneTrust"). **Never which site.** | Once per tab each time Glance or Dock opens on it |

Every event also carries the local hour (0–23), the day of week, and a session ID (the time your current session started, which resets after 30 minutes of inactivity), plus: Market setting, time zone, browser language, extension version, browser (Chrome, Edge, other), rollout group (0–99), active feature flags, and audience (`awin_workflow` once you have used an Awin-specific feature, otherwise `general`). A country code is derived on your device from your time zone for a fixed list of time zones (for example `America/Chicago` → `US`). No location services or IP lookups are used by the extension.

### What is never sent

MIDs, Salesforce IDs, URLs, host or site names, page titles, clipboard contents, the per-site list of detected technologies, cookie values, anything you type, error messages, or stack traces. The page address is used on your device to decide the page type, then discarded.

### When analytics is off (the default)

- **No analytics requests are sent** to Google or anyone else. Nothing is queued, so turning it back on does not send past activity.
- **"Was this helpful?" prompts are not shown.**
- **Still kept on your device only:** the install ID if one was created (used locally to place you in a rollout group), your settings, and whether you have used an Awin-specific feature. None of these leave your device while analytics is off.
- **Still downloaded:** the public announcements and feature-flag files described below. They carry no data about you beyond standard request information such as your IP address.
- Every other feature works the same either way.

### Google

When analytics is on, Google receives the request from your browser, which includes your IP address as with any web request. The extension never sends your IP address in the analytics data itself. How Google uses the IP address, which may include estimating your location, is governed by Google's privacy policy.
Retention: Google Analytics keeps this data for 14 months.
Google signals, User-ID, user-provided data collection, and enhanced measurement are turned off for this Google Analytics property.
See [Google's privacy policy](https://policies.google.com/privacy).

## Other network activity

Apart from analytics (when on), the extension's own network requests are:

1. **Announcements:** each time Glance opens, it downloads the public file `https://www.andrewniziolek.com/aw-announce.json`. Announcements may target by Market, browser, version, or rollout group; matching happens on your device.
2. **Feature flags:** it downloads the public file `https://www.andrewniziolek.com/aw-flags.json` when the background script starts and when its cached copy is over 6 hours old. Flags are matched on your device by rollout group, version, Market, and browser.
3. **The site you are viewing:** the `/meta.json` and manifest requests described above.

The two andrewniziolek.com downloads are small, read-only text files used only for display and settings. They include no data about you or your browsing, but like any web request the server sees your IP address and standard browser headers. The site is hosted on Vercel, and any request logs are kept only under [Vercel's privacy policy](https://vercel.com/legal/privacy-policy).

The extension also opens pages when you click a link (Awin UI, test clicks, Awin docs, the wiki, the developer's site) and opens release notes on Notion after an update.

## Permissions

| Permission | Why |
|---|---|
| `storage` | Saves your clipboard boxes, settings, and per-tab results |
| `tabs` | Reads the current tab's address (host name, MID lookup) and opens shortcut tabs |
| `tabGroups` | Groups the tabs opened by New Implementation, Internal Review, and the update notice |
| `sidePanel` | Shows the Dock |
| Access to all `http`/`https` sites | Runs detection on whatever site you are reviewing and adds the Salesforce panel |

A script, icon, styles, and fonts are made available to Salesforce Lightning pages to draw the panel. The extension does not use the cookies, web request, scripting, history, downloads, identity, or clipboard-read permissions.

## Third parties and sharing

- **Google Analytics** receives the analytics above when it is on. No other third party receives data from the extension.
- Announcements and feature flags are hosted at andrewniziolek.com, run by the developer.
- Data is never sold, used for advertising, or shared with Awin, Salesforce, or data brokers.

## Chrome Web Store Limited Use

Awin Helper's use of information received from the browser adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies), including the Limited Use requirements. Data is used only to provide and improve the extension, is not sold, is not used for advertising or creditworthiness, and is not read by humans except as that policy allows.

## Security, children, and changes

- The code is open source. Analytics keys are kept out of the public repository and added only to release builds. Other websites cannot read the extension's storage.
- Awin Helper is a work tool, is not directed at children, and does not knowingly collect information from children.
- This page is updated before or when data practices change, with a new effective date. Past versions are in the wiki's page history.

## Contact

Open an issue at [github.com/andrewNiziolek/Aw-Helper-Extension/issues](https://github.com/andrewNiziolek/Aw-Helper-Extension/issues). Issues are public, so leave out personal or confidential information.
