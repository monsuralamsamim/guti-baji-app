# গুটি বাজি — Android পাবলিশ গাইড

Monsur, আগের অ্যাপগুলোর মতোই ধাপে ধাপে করো। পুরোনো BD Ludo King রিলিজ হবে না — এটা নতুন নাম **গুটি বাজি**, নতুন লোগো আর নতুন ভয়েসসহ।

## 1. GitHub repository
নাম:
```
guti-baji-app
```
Description:
```
Guti Baji - offline Bengali Ludo game for friends. Single, Double and Team 2v2 modes with funny Bengali voices.
```
Public রেখে Create করো। খালি repository হলে upload হবে না — প্রথমে README.md তৈরি করো: repository পেজে "creating a new file" / Add file → Create new file, নাম দাও `README.md`, ভেতরে শিরোনাম লিখে Commit changes চাপ দাও (popup এলে আবার সবুজ Commit changes)। "Remove README.md file" popup এলে Cancel চাপ দেবে, README মুছবে না।

## 2. ZIP ডাউনলোড ও unzip
`guti-baji-android.zip` ডাউনলোড করে unzip করো। ZIP-টা নিজে upload করবে না, ভেতরের ফাইলগুলো upload করবে।

## 3. ফাইল upload (প্রতিটা ফোল্ডার আলাদা লিংকে)
- মূল ফাইল (package.json, package-lock.json, capacitor.config.json, privacy.html, README-BN.md): https://github.com/monsuralamsamim/guti-baji-app/upload/main
- www/index.html: https://github.com/monsuralamsamim/guti-baji-app/upload/main/www
- www/assets-এর সব ফাইল (লোগো, তোমার ছবি, 11টা ভয়েস): https://github.com/monsuralamsamim/guti-baji-app/upload/main/www/assets
- resources/icon.png: https://github.com/monsuralamsamim/guti-baji-app/upload/main/resources

প্রতিবার Commit changes চাপ দাও। ফোনের upload-এ ফোল্ডার ভেঙে যায়, তাই প্রতিটা ফোল্ডারের ফাইল তার নিজের লিংকেই দেবে।

## 4. Secret বসাও (নতুন আলাদা পাসওয়ার্ড, খাতায় লিখে রাখো, কাউকে পাঠিও না)
https://github.com/monsuralamsamim/guti-baji-app/settings/secrets/actions
```
KEYSTORE_PASSWORD
```
মান: তোমার নতুন আলাদা পাসওয়ার্ড (আগের অ্যাপের পাসওয়ার্ড ব্যবহার করবে না)
```
KEY_ALIAS
```
মান:
```
guti-baji
```
```
KEY_PASSWORD
```
মান: একই নতুন পাসওয়ার্ড আবার

পাসওয়ার্ড কারো সঙ্গে শেয়ার করবে না, স্ক্রিনশটও পাঠাবে না।

## 5. build ফাইল সবার শেষে
Downloads থেকে পুরোনো build-apk.yml থাকলে মুছে, নতুনটা ডাউনলোড করে upload করো:
https://github.com/monsuralamsamim/guti-baji-app/upload/main/.github/workflows

## 6. APK ডাউনলোড ও পরীক্ষা
Actions-এ সবুজ টিক এলে দুটো ডাউনলোড করো:
- **guti-baji-release-apk** — APKPure-এ জমা দেবে (ZIP Extract করে ভেতরের .apk)
- **keystore-backup-encrypted** — চাবির ব্যাকআপ, যত্নে রাখো, কাউকে পাঠিও না

আগে নিজের ফোনে release APK install করে খেলে পরীক্ষা করো: ছক্কা ঘুরে থামে কিনা, ভয়েস আসে কিনা (কানা, ছক্কা, স্টারে "সাহস থাকলে কেটে দেখা"), খেলার মাঝে বের করে দেয় কিনা। debug APK (guti-baji-apk) শুধু নিজের পরীক্ষার জন্য, APKPure-এ দেবে না।

## 7. Privacy Policy চালু
https://github.com/monsuralamsamim/guti-baji-app/settings/pages
Branch: main, ফোল্ডার: / (root), Save। লিংক হবে:
```
https://monsuralamsamim.github.io/guti-baji-app/privacy.html
```
লিংকটা খুলে দেখে নেবে যে পেজটা আসছে।

## 8. APKPure
Developer Console → ADD APPLICATION
Package Name:
```
com.monsuralamshamim.gutibaji
```
App name:
```
গুটি বাজি
```
Type:
```
App
```
Category:
```
Games - Board
```
Content Rating:
```
Everyone
```
আইকন: icon-512-alpha.png, Feature Graphic: feature-graphic-1024x500.png, স্ক্রিনশট: listing-screenshots-এর 5টা ছবি।

Privacy Policy URL:
```
https://monsuralamsamim.github.io/guti-baji-app/privacy.html
```
Short Description:
```
Offline Bengali Ludo - Single, Double and Team 2v2 with funny voices
```
Description:
```
গুটি বাজি (Guti Baji) is a free offline Ludo game for playing with friends on one phone - no internet needed!

• Single mode vs computer, Double mode for 2 players, Team 2v2 mode
• 3 and 4 friends modes on the same phone
• Funny Bengali voice shouts for every dice roll - "Kana!", "Chhakka!" - plus capture, safe-star and win lines
• Dice tumbles and tokens hop around the board, just like real Ludo
• Sound ON/OFF and voice test in settings
• Fits any mobile or tablet screen automatically
• Free, no ads, no account, fully offline

App Creator: Monsur Alam Samim
```
What's new:
```
First release - Single, Double and Team 2v2 modes with funny Bengali voice dialogues. Fully offline.
```
সব বসিয়ে, Extract করা release .apk upload করে Publish করো। অনুমোদনে কয়েক দিন লাগতে পারে, অনুমোদনের আগে public পেজ live হবে না।
