# KK Alor Gajah MO Hub

A web app for the clinic's medical officers: annual leave (max 3 a day), sick leave, emergency leave, courses and meetings, a daily duty list that copies to WhatsApp, a fair lunch call rotation and a yearly MCH rotation.

- `index.html` is the whole app. Data is kept in Firebase (Cloud Firestore) and people sign in with Google.
- Only Google accounts that the admin adds under **MOs & settings > Who can sign in** can open the data. Access is enforced by the Firestore security rules in the Firebase console.
- `manifest.webmanifest`, `sw.js` and the icons let people add the app to their phone home screen.

After changing any file, bump `VERSION` in `sw.js` so installed phones pick up the update.
