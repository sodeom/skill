# Use Sodeom in every browser

Sodeom is a normal website, so it works in every browser. What varies is whether
the browser lets you make it the **default** search engine.

| Browser | Set as default? | Method |
| --- | --- | --- |
| Chrome | Yes | Custom site search |
| Chromium | Yes | Custom site search |
| Edge | Yes | Custom search engine |
| Brave | Yes | Custom search engine |
| Vivaldi | Yes | Custom search engine |
| Opera | Yes | Custom search engine |
| Firefox | No, but keyword search | Bookmark keyword |
| Zen | No, but keyword search | Bookmark keyword |
| Safari (macOS) | No | Favorite |
| Safari (iOS/iPadOS) | No | Home Screen web app |
| Arc | Varies by build | Site, pinned tab, or Chromium site search |
| Mobile Chrome/Firefox/Brave | Usually no custom default | Home Screen shortcut |

The URL pattern is always:

```
https://sodeom.com/?q=%s
```

`%s` is replaced by the query. If a browser asks for a URL without `%s`, it will
open Sodeom but will not pass the search terms.

## Chrome and Chromium

1. Open `chrome://settings/searchEngines` (Chromium uses the same address).
2. Find **Site search** (older versions: **Search engines**).
3. Click **Add** next to **Site search**.
4. Fill in:
   - **Search engine:** `Sodeom`
   - **Shortcut:** `s` (or `sodeom`)
   - **URL:** `https://sodeom.com/?q=%s`
5. Click **Save**.
6. Open the three-dot menu next to Sodeom and choose **Make default**.
7. Type `s flask sse` in the address bar to test.

If **Make default** is missing, your browser build or enterprise policy blocks
custom defaults. You can still use the `s` shortcut for site search.

## Microsoft Edge

1. Open `edge://settings/searchEngines`.
2. Click **Add** under **Search engines**.
3. Name: `Sodeom`; Shortcut: `s`; URL: `https://sodeom.com/?q=%s`.
4. Save, open the three-dot menu, and choose **Make default**.
5. Test with `s flask`.

## Brave

1. Open `brave://settings/searchEngines`.
2. Click **Add**.
3. Name: `Sodeom`; Shortcut: `s`; URL: `https://sodeom.com/?q=%s`.
4. Save and choose **Make default** from the three-dot menu.
5. Test with `s flask`.

## Vivaldi

1. Open **Settings → Search** (or `vivaldi://settings/search/`).
2. Under **Search engines**, click the **+** button.
3. Name: `Sodeom`; Nickname: `s`; URL: `https://sodeom.com/?q=%s`.
4. Save, then set Sodeom as the default in the search engine list.
5. Type `s flask` in the address bar.

## Opera

1. Open **Settings → Search** (or `opera://settings/search`).
2. Click **Manage search engines → Add**.
3. Name: `Sodeom`; Shortcut: `s`; URL: `https://sodeom.com/?q=%s`.
4. Save and choose **Set as default**.
5. Type `s flask` in the address bar.

## Firefox

Sodeom does not publish an OpenSearch descriptor, so Firefox will not offer
"Add Sodeom" from the site. Use a bookmark keyword instead. This works on
Firefox desktop.

1. Open `https://sodeom.com` and bookmark it (`Ctrl+D`, or `Cmd+D` on macOS).
2. Open **Bookmarks → Manage bookmarks** (`Ctrl+Shift+O`, `Cmd+Shift+O`).
3. Find the Sodeom bookmark, right-click, and choose **Edit Bookmark**.
4. Set:
   - **Name:** `Sodeom`
   - **Location:** `https://sodeom.com/?q=%s`
   - **Keyword:** `s`
5. Save.
6. Type `s flask sse` in the address bar and press Enter.

Firefox may show the bookmark in the toolbar; that is fine. The keyword is what
matters. If `s` conflicts with another bookmark keyword, use `so` or `sod`.

Optional extra keywords for other verticals:

| Vertical | Location | Keyword |
| --- | --- | --- |
| Images | `https://sodeom.com/images?q=%s` | `si` |
| News | `https://sodeom.com/news?q=%s` | `sn` |
| Videos | `https://sodeom.com/videos?q=%s` | `sv` |

## Zen

Zen is Firefox-based, so the bookmark-keyword method above works unchanged:

1. Bookmark `https://sodeom.com`.
2. Edit the bookmark.
3. URL: `https://sodeom.com/?q=%s`; Keyword: `s`.
4. Type `s flask` in the address bar.

Zen's settings may list search engines, but Sodeom has no OpenSearch descriptor to
install. Do not expect an "Add Sodeom" button.

## Safari on macOS

Safari does not allow arbitrary third-party default search engines, and Sodeom
does not ship a Safari extension. Use one of these:

- **Favorite:** open `https://sodeom.com`, choose **Bookmarks → Add Bookmark**,
  and keep it in Favorites. Click it, then search on the page.
- **Tab group / pinned tab:** keep Sodeom open as a pinned tab.
- **Shortcut app:** create a macOS Shortcut that opens
  `https://sodeom.com/?q=` with your input, then run it from the menu bar.

Changing Safari's default search engine to Sodeom is not supported. Do not
promise it.

## Safari on iPhone and iPad

1. Open `https://sodeom.com` in Safari.
2. Tap the **Share** button.
3. Choose **Add to Home Screen**.
4. Name it `Sodeom` and add it.

The Home Screen app opens Sodeom full-screen. It does not replace Safari's
default search engine, but it is one tap away and keeps the search flow simple.

## Arc

Arc is Chromium-based, but its settings UI varies by build and platform.

- Use `https://sodeom.com` directly, or pin it as a tab.
- If your build exposes Chromium's **Manage search engines** UI, add
  `https://sodeom.com/?q=%s` with shortcut `s` and set it as default.
- If the setting is absent, do not force it; use the pinned tab or a bookmark.

## Mobile browsers

| Browser | What works |
| --- | --- |
| Chrome Android | Open sodeom.com; **Add to Home screen** from the menu |
| Chrome iOS | Share → **Add to Home Screen** |
| Firefox Android | Open sodeom.com; add a home-screen shortcut |
| Firefox iOS | Share → **Add to Home Screen** |
| Brave mobile | Open sodeom.com; add a home-screen shortcut |
| Safari iOS/iPadOS | Share → **Add to Home Screen** |
| Samsung Internet | Open sodeom.com; **Add page to → Home screen** |

Mobile browsers generally do not expose the desktop custom-search-engine UI.
Do not promise a default-engine change on mobile.

## Search shortcuts

Once Sodeom is a custom engine or bookmark keyword, you can search directly.
The public HTML routes are:

| Search | URL |
| --- | --- |
| Web | `https://sodeom.com/?q=%s` |
| Images | `https://sodeom.com/images?q=%s` |
| News | `https://sodeom.com/news?q=%s` |
| Videos | `https://sodeom.com/videos?q=%s` |

Use the web URL for the browser's default engine. Add the vertical URLs as extra
bookmark keywords if you use them often.

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Sodeom opens but the query is missing | URL has no `%s` placeholder | Use `https://sodeom.com/?q=%s` |
| `%s` appears literally | Browser expects `{searchTerms}` instead | Use the placeholder that browser documents; most accept `%s` |
| "Add" is greyed out | Managed/enterprise browser | Use a bookmark; policy is blocking custom engines |
| No "Make default" option | Browser build does not allow it | Use the shortcut or pin the site |
| Firefox keyword does nothing | Bookmark has no keyword or URL lacks `%s` | Re-edit the bookmark; keyword must be separate from the URL |
| Firefox keyword conflicts | Another bookmark uses `s` | Use `so` or `sod` |
| Safari won't add Sodeom as default | Safari limitation | Use a Favorite or Home Screen app |
| Search resets after update | Browser update or sync | Re-add the custom engine |

## Privacy note

Your browser may sync the custom search engine URL and your searches across
devices. Sodeom itself has no account and says it does not log queries, but the
public instance is behind Cloudflare and your browser/OS may keep local history.
Use a private window, a self-hosted instance, or a browser with sync disabled if
that matters to you.
