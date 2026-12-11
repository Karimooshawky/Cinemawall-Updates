# Feshora 1.0.1: permissions and user data (for the Google Play Data safety form)

Package name: `com.feshora.app`.

## Permissions in the app
| Permission | Why |
|---|---|
| INTERNET | Plays the user's own IPTV streams, loads channel logos and match times, checks for updates |
| ACCESS_NETWORK_STATE | Notices when the connection drops, to retry playback |
| WAKE_LOCK | Keeps the screen on while a video plays |
| REQUEST_INSTALL_PACKAGES | Installs in-app updates from this repo. Google Play does not allow apps to update themselves, so a Play build must drop this and the updater |

## Data the app keeps
All of it stays on the device, in the app's private storage. Nothing is sent to the developer, and there are no ads, analytics or crash-reporting services.
- IPTV account details the user types in: server address, user name, password, playlist link. They are sent only to that same IPTV server.
- Profiles (name, colour, kids mode, optional PIN), favourites, watch progress, recently watched, settings.
- The last error message, shown under Settings > About. The user can choose to email it from there; the app doesn't send it by itself.

## Other servers the app contacts (no user data sent)
- raw.githubusercontent.com (this repo): update check and the update file.
- iptv-org lists on GitHub: channel names and logos.
- picons on GitHub (raw.githubusercontent.com): its channel index and logos.
- The logo addresses those lists give (various image hosts): the logo pictures.
- ESPN's public scoreboard: today's football matches.

## Likely Data safety answers
- Data collected: none (the account details go only to the IPTV server the user chooses).
- Data shared: none.
- Data encrypted in transit: depends on the user's IPTV server; many use plain http.
- Users can delete data: yes, by removing the account or clearing the app's data.

## Needed before a Google Play release
- A current target Android version (the app targets Android 6 to keep plain-http IPTV servers working on old projectors), with a network setting that still allows http servers.
- A Play build without the in-app updater and REQUEST_INSTALL_PACKAGES.
- An AAB, signed with an upload key kept out of every repo, using Play App Signing.
- A privacy policy page with the points above.
