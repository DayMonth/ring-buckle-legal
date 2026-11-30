# Ring Buckle: Rotate Unlock — legal pages

Live site: **https://daymonth.github.io/ring-buckle-legal/**

These are the targets of the in-app legal links, of the App Store Connect **Privacy Policy URL**
field, and of the Google Play **Privacy Policy** field.

| Page | URL | File |
| --- | --- | --- |
| Landing | `/` | `index.html` |
| Privacy Policy | `/privacy-policy.html` | `privacy-policy.html` |
| Terms of Service | `/terms-of-service.html` | `terms-of-service.html` |
| Support | `/support.html` | `support.html` |

## App facts these pages are written against

- Bundle ID / package: `com.ring.rotategodot`
- Platforms: iOS, Android (Godot 4.7, GL Compatibility)
- Offline single-player; no accounts, no login, no ads, no in-app purchases, no attribution SDK
- One third-party SDK: **GameAnalytics** (anonymous gameplay analytics only) — disclosed in
  section 3 of the Privacy Policy
- Local save only (`user://` on device): progress, skins, acorns/props, streak, nickname + preset
  avatar, sound/music/haptics preferences

If the SDK set changes (ads, IAP, crash reporting, cloud save), update the Privacy Policy **before**
shipping that version, then commit here.

Contact: whiteblacktasks@gmail.com

To update: edit the HTML file, commit, push to `main`. Pages redeploys automatically.
