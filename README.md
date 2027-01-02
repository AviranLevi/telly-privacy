# Telly — public privacy policy

The hosted privacy policy for **Telly**, served by GitHub Pages at
<https://lipsealed.app/> (the old aviranlevi.github.io/telly-privacy/ address redirects there) and linked from the App Store listing.

This repo is public because Apple requires the policy to be reachable without
authentication. It also holds the home page and the Stremio page below.

The source of truth is `docs/privacy-policy.md` in the private `telly` repo. When that
changes, update `index.html` here to match; the URL stays the same, so nothing needs
re-submitting to App Store Connect.

## stremio/

What a public listing of the Stremio add-on needs:

- `stremio/manifest.json`: the public description of the add-on. It can't be installed
  as it is; Stremio shows a "Configure" button instead, because each person's add-on
  address is made in the app. Keep its `id`, `version` and `resources` the same as in
  `supabase/functions/stremio/index.ts` in the app's repo.
- `stremio/index.html`: the setup steps.
- `stremio/configure/`: where Stremio's "Configure" button goes. It forwards to the steps.
