====================================================
DRY AT HOME - ANDROID APK SETUP PACKAGE (CAPACITOR)
====================================================

Is ZIP folder mein aapki HTML app (Min Order Rs. 299 ke saath)
Android APK banane ke liye ready setup kar di gayi hai.

--- FOLDER STRUCTURE ---
- www/index.html        -> Aapki main HTML app (Min Order Rs. 299)
- package.json          -> Capacitor dependencies
- capacitor.config.json -> App Name ("Dry at Home") & Package ID
- .github/workflows/build-apk.yml -> Free Cloud APK Builder (GitHub Actions)

--- TAREEKA 1: BINA COMPUTER / ANDROID STUDIO KE (FREE CLOUD APK) ---
1. GitHub.com par ek free account banayein aur ek naya repository (e.g., dry-at-home) banayein.
2. Is ZIP ke andar ki saari files (www folder, package.json, capacitor.config.json, .github folder) upload karein.
3. GitHub par "Actions" tab mein jayein -> "Build Android APK" -> "Run workflow" par click karein.
4. 2-3 minute mein aapki installable `DryAtHome-debug-apk` file download ke liye ready ho jayegi!

--- TAREEKA 2: APNE PC / LAPTOP PAR (ANDROID STUDIO SE) ---
1. Node.js aur Android Studio install karein.
2. Is folder ko extract karke terminal/CMD kholein aur run karein:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. Android Studio khulne par upar menu mein:
   Build -> Build Bundle(s) / APK(s) -> Build APK(s) par click karein.
4. APK file `android/app/build/outputs/apk/debug/app-debug.apk` mein ban jayegi.

--- TAREEKA 3: INSTANT PWA INSTALL (BINA APK BUILD KIYE) ---
1. `www/index.html` ko Netlify Drop (app.netlify.com/drop) ya GitHub Pages par host karein.
2. Phone ke Chrome browser mein link kholein -> "Install App" button dabayein.
3. Yeh phone mein bilkul native app ki tarah install ho jayega!
