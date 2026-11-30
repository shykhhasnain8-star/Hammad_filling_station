# Hammad Filling Station: Guide (Roman Urdu)
Developed by Hasnain

## Files
`index.html` (poori app, logo andar hi hai), `sw.js` (offline), `manifest.webmanifest` aur `icons/` (phone install / APK).
Sirf index.html se local features chalte hain. Offline install ke liye saari files saath rakhein.

## 1. Pehli dafa setup (isi tarteeb se)
1. Fuel Prices: Petrol aur Diesel ki price. Purani date ki entries karni hon to "Effective date" bhi purani rakhein.
2. Stock: tanks (opening stock, uski khareed cost, low limit).
3. Nozzles: tank aur starting meter.
4. Phir customers, suppliers, employees.

Zaroori usool:
- Meter reading se cash sale khud banti hai. Udhaar ya individual sale pehle enter karein aur us mein **nozzle chunein**, warna litres do dafa count ho sakte hain.
- Reading wali sale badalni ho to Nozzles > History se aakhri reading delete karein.
- Salary/advance ko Expenses mein dobara na likhein.
- Supplier payments pehle opening balance, phir sab se purani purchase par lagti hain.

## 2. Chrome mein test (computer)
`index.html` par double-click se local features khul sakte hain, lekin Google login aur offline install nahi chalenge. Is liye:
1. Python install karein. ZIP extract karein.
2. Us folder mein terminal kholein aur likhein: `python -m http.server 8000`
3. Chrome mein kholein: `http://localhost:8000`
4. Ek sample sale karein, page refresh karein; record rehna chahiye. Offline test: F12 > Network > Offline, phir reload.

Test ka data asli data se alag rakhein. Test ke baad Settings > Reset application.

## 3. Google OAuth setup (console.cloud.google.com)
Wahi project kholein jis mein yeh Client ID bana hai:
`60512324814-krqn87ltgtd33af8iobc7uhbos6icm3i.apps.googleusercontent.com`
1. APIs & Services > Library > **Google Drive API** > Enable.
2. Google Auth Platform > Branding: app name aur support email.
3. Audience: app "Testing" mein ho to apna Gmail **Test users** mein add karein.
4. Data Access: scope `https://www.googleapis.com/auth/drive.appdata` add karein.
5. Clients > apna **Web application** client > **Authorized JavaScript origins**:
   - `http://localhost`
   - `http://localhost:8000`
   - `https://YOURNAME.github.io`  (sirf origin: repo ka naam aur aakhri `/` nahi)
6. Is app ko Client Secret ki zaroorat nahi. Secret kabhi HTML mein na dalein.
Save ke baad change lagne mein kuch waqt lag sakta hai. `origin_mismatch` aaye to address bar ka origin list se milayein.
(Google Console ke menu names kabhi badal sakte hain.)

## 4. Drive backup test
1. Sign in > Settings > **Backup Now** > permission allow karein (wahi Gmail chunein).
2. "Last successful backup" mein time aana chahiye.
3. Test data badlein > **Restore** > pehla backup chunein > check karein.
4. Doosre phone/browser par isi account se sign in karke **Sync Now** try karein.
Notes: Backup Drive ke hidden app folder mein hota hai (My Drive mein nazar nahi aata). Har backup nayi file hai; aakhri 15 aur 30 backup-dinon ki aakhri copy rakhi jati hai, baqi delete hoti hain. Do devices ke records **merge nahi** hote: behtar hai ek waqt mein ek hi device par entry karein. Auto backup sirf app khuli aur Drive session active hone par chalta hai.

## 5. GitHub Pages par publish
1. github.com par naya repository banayein, jaise `hammad-filling-station` (free account par Pages ke liye Public).
2. Add file > Upload files: `index.html`, `sw.js`, `manifest.webmanifest`, `README.md` aur poora `icons` folder (ZIP nahi, extract ki hui files; folder upload computer se aasaan hai).
3. Settings > Pages > Source: **Deploy from a branch** > `main`, `/ (root)` > Save.
4. Link: `https://YOURNAME.github.io/hammad-filling-station/`
5. Section 3 mein origin add karein.
Backup/export JSON files repository mein **kabhi upload na karein**.
Update karte waqt: pehle app se backup lein, files replace karein, `sw.js` mein `VERSION` barhayein (jaise `hfs-v1.0.1`).
localhost, GitHub link aur har phone ka data **alag** hota hai. Shift karne ke liye Export JSON > Import JSON.

## 6. Android
Abhi: phone Chrome mein link kholein > menu > **Add to Home screen / Install app**. Yeh web app (PWA) hai, native APK nahi.
Baad mein APK:
1. https://www.pwabuilder.com par apna link dalein > Android package banayein (Trusted Web Activity). Bubblewrap bhi option hai.
2. Package ke saath milne wali `assetlinks.json` ko domain ki root par `/.well-known/assetlinks.json` rakhna hota hai. GitHub par iske liye `YOURNAME.github.io` naam ki repo chahiye (us mein `.nojekyll` file bhi rakhein).
3. Signing key aur password mehfooz rakhein; GitHub par upload na karein.
4. Simple WebView wrapper use na karein: Google sign-in us mein block hota hai.
5. APK mein Google login, print, file export aur offline ko asli phone par dobara test karein.

## 7. Hisaab ke assumptions
- Fuel cost: weighted average, fuel type ke hisaab se. Gross profit = sales − bike hue fuel ki cost.
- Net = gross ± stock adjustment (cost par) − operating expenses − salary/advance (jis din ada) − other expenses.
- Purani date ki entry ya edit se purane periods ka profit dobara calculate hota hai.
- Tax, depreciation, loan khud shamil nahi.

## 8. Security
Google sign-in app ka lock **nahi** hai. Jis ke paas phone hai woh records dekh aur badal sakta hai. Phone par screen lock rakhein. Alag staff roles/PIN is version mein nahi.

## 9. Testing ki sachai
Headless Chrome (desktop, 360px mobile size) mein automated tests pass hue: calculations, forms, stock/nozzle rules, reports, CSV, export/import/reset/undo, reload, offline reload.
Drive backup/sync/restore ka logic sirf **nakli (mock) Google server** par test hua.
**Test nahi hua:** asli Google login aur Drive, asli Android phone, GitHub Pages, asli printer/PDF output, auto backup timer, APK. Print sirf yeh check hua ke Reports ka button print command chalata hai.
Asli business mein lagane se pehle kuch din apne register ke saath hisaab milayein.
