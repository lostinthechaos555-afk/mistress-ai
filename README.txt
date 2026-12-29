MISTRESS AI — ANDROID PHONE PROTOTYPE v0.2

WHAT THIS BUILD DOES
- Runs a configurable session timer.
- Shows active/rest phases based on your interval settings.
- Lets you set total session length, cycles, active seconds, pause seconds, intensity, and a pattern preference.
- Saves settings locally in your browser.
- Has an immediate STOP button.

IMPORTANT
This is a timer prototype, NOT a connected Lovense controller. The Hush 2 and Gush 2 status labels are placeholders. No toy commands are sent.

WHY THE TOKEN IS NOT IN THIS ZIP
Lovense explicitly says its developer token must stay server-side, never in client-side JavaScript. A web integration needs a small secure backend to obtain a user auth token, then the Lovense socket connection / QR pairing flow. This ZIP intentionally does not ask you to paste the developer token into the app.

INSTALL ON ANDROID
1. The app files need to be hosted on an HTTPS website. A ZIP file itself cannot be installed as an APK.
2. Open that HTTPS address in Chrome on your Android phone.
3. Tap Chrome menu (three dots) > Add to Home screen or Install app.
4. Open the new home-screen icon.

PHONE-ONLY NEXT STEP
To add real toy control, the next stage is to deploy a small private HTTPS backend (for example a Cloudflare Worker) that stores the Lovense developer token as a secret. Then the web app can use Lovense's official Standard Socket API. Do not send the token in chat or put it into index.html.

OFFICIAL REFERENCES
Lovense Standard Socket API:
https://developer.lovense.com/docs/standard-solutions/socket-api
Lovense Standard API:
https://developer.lovense.com/docs/standard-solutions/standard-api
Lovense Android SDK:
https://developer.lovense.com/docs/native-sdks/android-native-sdk

SAFETY
Use the physical toy controls / Lovense Remote stop controls if needed. The STOP button in this prototype stops only the timer because toy control is not integrated yet.


VERSION 0.3: Adds 192x192 and 512x512 PNG app icons and declares them in the manifest to improve Chrome installability. Replace the repository root files with the contents of this ZIP, then wait for GitHub Pages to redeploy.


VERSION 0.4: Adds local Lovense Game Mode connection, GetToys discovery, a low-strength 1-5 second vibration test, and STOP. No developer token is embedded. Keep Lovense Remote open with LAN enabled on the same Wi-Fi. Enter the current Local IP shown in Game Mode. Browser CORS/certificate behavior can vary. Commands are sent only after the user taps the brief test button.
