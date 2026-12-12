# Privacy Policy for Re:Player

**Last updated:** December 13, 2026

**Re:Player** ("we", "our", or "the application") is an open-source media player for Android TV designed to browse and play media from local UPnP/DLNA servers and user-provided IPTV playlists and EPG feeds.

## 1. Information Collection and Storage
- **No Personal Data Collected:** Re:Player does not operate any centralized analytics, advertising, or tracking servers. We do not collect, sell, or monetize your personal information or viewing habits.
- **No Third-Party Account Integrations:** Re:Player does not integrate with Google Drive or other cloud accounts and does not request OAuth tokens or account permissions.
- **Local App Storage:** Playlist URLs, EPG URLs, favorite folders/channels, playback progress, selected UPnP/DLNA server info, and application preferences are stored locally on your device inside private application storage (`SharedPreferences` and internal files).

## 2. Network Requests
Re:Player performs network requests only for core user-initiated functionality:
- **Local Network (UPnP/DLNA):** Discovering and streaming media from servers on your local network.
- **IPTV & EPG:** Fetching `.m3u` / `.m3u8` playlists, `.xml` / `.xml.gz` EPG data, channel icons, and media streams from URLs provided by you.
- **App Updates:** Checking GitHub Releases (`github.com` / `api.github.com`) for new versions when checking for or downloading updates.
- **Optional Diagnostics:** Crash logs and breadcrumbs are stored locally on the device (`CrashReporter`). They are sent to a configured Telegram chat only if you explicitly trigger sending or enable automatic crash reporting with Telegram credentials configured.

## 3. Data Retention and Deletion
You can clear stored playlists, EPG caches, history, and crash logs at any time by clearing application data or uninstalling Re:Player in Android TV system settings.

## 4. Contact
For any questions regarding this Privacy Policy, please contact the developer via GitHub:
https://github.com/SuperiorMor/Re-Player
