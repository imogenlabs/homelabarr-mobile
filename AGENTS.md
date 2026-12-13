# AGENTS.md: HomelabARR Mobile

HomelabARR Mobile is the iOS companion app for HomelabARR CE (`imogenlabs/homelabarr-ce`):
an Expo SDK 58 and React Native app whose WebView opens the user's own HomelabARR dashboard.
The whole app is one file, `App.tsx`; the dashboard does the real work. It is live on the
App Store, built by Imogen Labs. Nothing in this file is secret.

## Commands

This repo has no CI, no test suite and no lint script. The commands in `package.json` and
the README are:

```bash
npm install            # also applies patches/ through patch-package (postinstall)
npx expo start         # run it with Expo Go
```

Builds are made with EAS (`eas build --platform ios`) or with `npx expo prebuild
--platform ios` and Xcode. Nothing automated checks a change here, so say exactly what you
ran and what you saw; "could not check" is not "works".

## Rules

- The app is live on the App Store: a change can reach real users. Ask the owner before a
  release or a store submission.
- The server address and API key come from the user. Never hardcode a server, a key or a
  credential. The API key lives in the device keychain (`expo-secure-store`), never in
  plain storage.
- Only pages on the user's configured server open inside the app; every other link opens in
  the system browser. Keep it that way.
- The app depends on how the CE dashboard signs in and calls its API. A change to the
  dashboard's login or request flow in `homelabarr-ce` can break this app; check here too.
- Keep `patches/expo-modules-jsi+58.0.21.patch`; it fixes an iOS build error on current
  Xcode. Update it only when Expo is upgraded.
- Never commit `/ios`, `/android` (generated) or store listing drafts (see `.gitignore`).
- Store screenshots in `fastlane/screenshots/en-US` are the real app against the public demo.
  Never replace them with mock-ups.

## Branches and pull requests

- One change per branch and pull request, against `main`: `type/KEY-short-slug` (or
  `type/short-slug` where there is no ticket), title `type: KEY imperative subject`.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...                  | Read                                          |
|-------------------------------------------|-----------------------------------------------|
| Build for the App Store                   | README.md "Build" and eas.json                |
| Retake store screenshots                  | README.md "Store screenshots", fastlane/maestro/ |
| Change the release notes                  | fastlane/metadata/en-US/release_notes.txt     |
| Report a security problem                 | SECURITY.md                                   |
