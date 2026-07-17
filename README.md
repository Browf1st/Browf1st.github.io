# browf1st.github.io

The public pages GymPal needs. This repo exists because two of these files only
work from the **root of the domain**, never a subdirectory:

- `app-ads.txt` - AdMob crawls it from the root of the developer website on the
  Play listing, and ignores it anywhere else.
- The Play declarations need a privacy policy URL that resolves without a login.

The GymPal source stays private in `Browf1st/FitnessApp`; only these pages are
public.

## Hosting

GitHub Pages, **Settings -> Pages -> Deploy from a branch -> master / (root)**.

| File | URL |
| --- | --- |
| `index.html` | https://browf1st.github.io/ |
| `privacy-policy.html` | https://browf1st.github.io/privacy-policy.html |
| `account-deletion.html` | https://browf1st.github.io/account-deletion.html |
| `version.json` | https://browf1st.github.io/version.json |
| `app-ads.txt` | https://browf1st.github.io/app-ads.txt |

Two URLs are hard-coded in the app: `PRIVACY_URL` in `src/app/settings.tsx` and
`VERSION_URL` in `src/lib/appUpdate.ts`. If hosting moves, change them there.

## version.json

```json
{ "minVersionCode": 1, "latestVersion": "1.5.2", "storeUrl": "..." }
```

`minVersionCode` is the oldest `versionCode` allowed to keep running. It ships
at `1`, which blocks nobody. Raise it to the `versionCode` of a build only when
an older one genuinely must stop - a wrong number here bricks the app for
everyone below it, and the app has no way to override it remotely.

The check fails open: an unreachable file, a timeout, a malformed body or an
unreadable local version code all let the user through, because GymPal is meant
to work with no network at all.

## Before the ads earn anything

- Put the real AdMob publisher ID in `app-ads.txt`.
- The privacy policy's advertising section describes the UMP consent form; it is
  accurate only once the ads build is live.
