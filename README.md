# HuziFitness v0.4 — mobile web demo

This is an editable web application that runs without npm, Expo or a paid coding service. It is not a signed iOS application or production coaching service. Use fictional information only; all data is local to the browser and there is no real authentication, invitation system, privacy protection or multi-device sync. Trainer/client mode is a demo switch.

## Run from your iPhone using GitHub Pages
1. Save and unzip HuziFitness_Web_App_v0.4_Blue_Logo.zip in Files.
2. In Safari, sign into GitHub and create a public repository named huzifitness-demo. The free Pages option requires a public repository. Upload only this demo's static files (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png). Do not upload real client records, credentials, or private business information.
3. In repository Settings > Pages, choose Deploy from a branch, main, / (root), then Save. Open the website address GitHub displays after deployment. See https://docs.github.com/en/pages/quickstart.
4. In Safari, choose Add to Home Screen (from the Share or Page Menu), turn on Open as Web App where offered, then Add. The app icon opens the web demo. No native app distribution is involved.

## Try the app
Switch to Trainer demo, choose a client, edit a weekday routine and publish. Switch back to Client demo, open Workouts and choose that weekday. Start the workout, enter sample results and mark a set complete. Use the timer controls, finish the workout and inspect Progress. Meals, appointments and local messages are also available. Use Settings to change theme and units or reset demo data.

## Blue theme update
The blue visual palette is retained: navy surfaces, electric-blue actions and highlights, and bright text. Both light and dark modes remain available. The Home Screen and browser icons now use the approved navy and electric-blue HF monogram. If an old icon remains on iPhone, remove the existing Home Screen shortcut and add the site again after deployment. The local data key is unchanged, so existing demo data remains on the same browser and site origin. If upgrading an existing GitHub Pages site, replace the files in the same repository and reload after deployment. The cache version has been bumped.

## Verification and limitations
Five existing domain-engine tests passed. JavaScript syntax checks passed. Chromium UI tests passed for editing/publishing Monday routines, viewing them on the client side, recording 8/10 reps, pausing the timer, simulated storage recovery, workout history charts, and adding a meal. Browser navigation was blocked in the generation environment, so tests used injected HTML and mock local storage; service worker, live hosting and actual iPhone behavior are not verified. iOS web apps do not provide native Live Activities, widgets, Apple Health or guaranteed timer notifications while closed. Native Expo source code remains a separate project. Real accounts, secure cross-device sync, billing, video calls, calendar connections, nutrition scanning and other advanced features still require implementation, consent/safeguards, and testing.

## v0.4 verification
Both PNG icons were regenerated from the approved logo, their dimensions verified, and the service worker cache identifier updated. The prior workout code is unchanged apart from the displayed version. Live iPhone installation and icon refresh have not been tested.
