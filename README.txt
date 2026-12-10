REVIEW MANAGER - final package (Android)

TO BUILD THE APK
1. In your GitHub repo, replace/add: index.html, capacitor.config.json, package.json, debug.keystore
2. .github/workflows/build-apk.yml is unchanged since the last version (no need to re-upload it)
3. Actions tab -> Build Android APK -> Run workflow -> download the APK from Artifacts
   (question-packs and native-source are for reference; they are not needed in the repo)

WHAT CHANGED IN THIS VERSION
- App name is now "Review Manager" (home-screen name comes from capacitor.config.json).
- Typeset equations in notes: stacked fractions, roots, sums, integrals. Notes -> "Equation" button.
  Type like a calculator, e.g.  eta = 1 - T_2/T_1   or   x = (-b +- sqrt(b^2-4ac))/(2a)
  Equations are written between $ ... $ (inline) or $$ ... $$ (own line) and shown typeset in the exam,
  review lists and statistics. The math typesetter (KaTeX, MIT license) is built into index.html, fully offline.
- Earlier features unchanged: question IDs, notes, search window, equation toolbar, customization.

TO LOAD THE QUESTIONS
Open the app -> import the files in question-packs (pipe.txt, mdmsp.txt, meebes.txt).

UPGRADING
Install over the previous version (same signing key). Questions, IDs, progress and notes are kept.
Old notes written with the previous equation shortcuts (x^2 -> x2 as plain text) still display as before.
