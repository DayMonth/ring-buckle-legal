# Ring Buckle: Rotate Unlock — legal pages

Live site: **https://ringbuckle.netlify.app/legal/**

These are the targets of the in-app legal links, of the App Store Connect **Privacy Policy URL**
field, and of the Google Play **Privacy Policy** field. The game app opens them from
`scripts/ui/home_screen.gd` (`POLICY_PRIVACY` / `POLICY_TERMS`).

| Page | URL | File |
| --- | --- | --- |
| Privacy Policy | `https://ringbuckle.netlify.app/legal/privacy-policy.html` | `privacy-policy.html` |
| Terms of Service | `https://ringbuckle.netlify.app/legal/terms-of-service.html` | `terms-of-service.html` |
| Support | `https://ringbuckle.netlify.app/legal/support.html` | `support.html` |
| Landing (GitHub Pages only) | `/` | `index.html` |

A mirror of these files is still published from this repo at
`https://daymonth.github.io/ring-buckle-legal/`. Netlify is the URL of record — update both when the
text changes, or remove Pages once the Netlify site has a stable custom domain.

## App facts these pages are written against

- Bundle ID / package: `com.ring.rotategodot`
- Platforms: iOS, Android (Godot 4.8, GL Compatibility)
- Single-player, playable offline; no accounts, no login, no in-app purchases
- Free to play, supported by ads: **AppLovin MAX** with its mediation networks (AdMob, Meta
  Audience Network, Unity Ads, ironSource, Vungle, Mintegral, Chartboost, InMobi, Fyber, BIGO Ads,
  Pangle) and **AppsFlyer** install attribution — disclosed in section 7 of the Privacy Policy;
  IDFA is used only with ATT permission
- **GameAnalytics** (anonymous gameplay analytics) — disclosed in section 3 of the Privacy Policy
- Local save only (`user://` on device): progress, skins, acorns/props, streak, nickname + preset
  avatar, sound/music/haptics preferences

If the SDK set changes (ads, IAP, crash reporting, cloud save), update the Privacy Policy **before**
shipping that version, then commit here.

Contact: whiteblacktasks@gmail.com

To update: edit the HTML file, commit, push to `main`. Pages redeploys automatically.
