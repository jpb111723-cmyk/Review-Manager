REVIEW MANAGER - final package (Android + iOS)

FILES TO PUT IN YOUR GITHUB REPO (top level)
  index.html            the app
  branding.zip          the app icon for both platforms (one file, upload it as is)
  capacitor.config.json, package.json, debug.keystore   (unchanged)
  .github/workflows/build-apk.yml    Android build  (create it with "Add file > Create new file", type the path)
  .github/workflows/build-ios.yml    iOS build      (same way; contents are in build-apk.yml.txt / build-ios.yml.txt)

BUILD
  Android: Actions tab > Build Android APK > Run workflow > download "recall-bank-apk" from Artifacts (app-debug.apk)
  iOS:     Actions tab > Build iOS App (IPA) > Run workflow > download "review-manager-ios-ipa" (ReviewManager-unsigned.ipa)
  The iOS file is UNSIGNED. Apple only installs signed apps: sign it with Sideloadly / AltStore (needs a computer),
  TrollStore (certain older iOS versions), or use a paid Apple Developer account + TestFlight.

WHAT CHANGED IN THIS VERSION
- New logo (flashcard ladder, white front card "revmng3.1") as the app icon on both platforms, and on the welcome screen.
- Notes are hidden during an exam. A question that has a note shows "Has note" on the Note button, a note mark in the
  question header, and a dot in the question map. Notes are readable in the review after the exam, in My Questions and
  in Statistics. A question without a note can still get one during the exam.
- iPhone/iPad support: safe-area spacing, status-bar colour that follows the theme, and the Search button opens an
  in-app Safari sheet (Android keeps the half-screen Chrome sheet).

EARLIER FEATURES (unchanged): word-style equation editor in notes, question mix (problem:element), question IDs,
search window, customization, backups. Question files are in question-packs/. Logo files are in logo/.
