## In short

**Automatic cookie extraction does not work in most modern browsers.**  
Browsers like Chrome, Edge, and Brave encrypt and lock cookies, which prevents Open Video Downloader from accessing them.

**If it doesn’t work, export cookies manually instead**:  
https://github.com/jely2002/youtube-dl-gui/wiki/Tutorial:-Private-videos-&-playlists

---

Open Video Downloader can automatically extract cookies from some web browsers to support downloading **private videos, members-only content, or age-restricted videos**.

However, **automatic cookie extraction is limited** and does **not work in many modern browsers** due to security and technical restrictions.

## Why automatic cookie extraction is limited

Most modern browsers, especially Chromium-based ones, store cookies in a way that makes them **inaccessible to external applications**:

- Cookies are **encrypted using OS keychains**
- The cookie database is often **locked while the browser is running**
- Browsers intentionally prevent third-party tools from reading session data

These limitations are **by design** and cannot be bypassed safely or reliably by Open Video Downloader or yt-dlp.

Related technical discussions:
- https://github.com/yt-dlp/yt-dlp/issues/15401
- https://github.com/yt-dlp/yt-dlp/issues/7271

## Browsers with limited or no support

Automatic cookie extraction is **often unreliable or unsupported** in:

- Google Chrome (modern versions)
- Microsoft Edge
- Brave
- Chromium-based browsers in general
- Browsers running with active profiles or background processes

Even if extraction appears to work, it may:
- Fail silently
- Return expired or partial cookies
- Stop working after a browser update

## Recommended approach

For private videos or playlists, we **strongly recommend exporting cookies manually** and loading them into Open Video Downloader.

This method:
- Works across all browsers
- Avoids encryption and locking issues
- Is stable and future-proof

### Tutorial: Exporting cookies manually

Follow this step-by-step guide:

**https://github.com/jely2002/youtube-dl-gui/wiki/Tutorial:-Private-videos-&-playlists**

Once exported, you can select the cookie file in Open Video Downloader under the authentication settings.