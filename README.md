# দেনা-পাওনার খাতা | Debt & Credit Tracker

অফলাইনে চলা একটা সহজ দেনা-পাওনা হিসাব রাখার অ্যাপ, [Capacitor](https://capacitorjs.com/) দিয়ে Android অ্যাপ (APK) হিসেবে প্যাকেজ করা।

## 📦 APK কোথায় পাবেন

এই রিপোতে **push** হলেই GitHub Actions স্বয়ংক্রিয়ভাবে APK বিল্ড করে দেয়। বিল্ড হওয়া APK ডাউনলোড করতে:

1. উপরে **Actions** ট্যাবে যান
2. সর্বশেষ সফল (✅ সবুজ টিক) workflow run-এ ক্লিক করুন
3. নিচের দিকে **Artifacts** সেকশনে `dena-paona-debug-apk` পাবেন — ওখানে ক্লিক করলে একটা zip ডাউনলোড হবে, ভেতরে `app-debug.apk` থাকবে
4. এই APK ফোনে কপি করে ইনস্টল করুন (Play Store ছাড়া ইনস্টল করতে "Unknown sources" অনুমতি লাগতে পারে)

## 🛠️ লোকালি চালাতে চাইলে (Android Studio)

```bash
npm install
npx cap sync android
```

তারপর `android/` ফোল্ডারটা Android Studio-তে **Open** করুন এবং `Build → Build APK(s)`।

## 📁 প্রজেক্ট স্ট্রাকচার

```
www/                  → আসল অ্যাপ (HTML/CSS/JS) — এখানে কোড এডিট করবেন
android/              → Capacitor-জেনারেটেড Android প্রজেক্ট
.github/workflows/    → GitHub Actions দিয়ে অটো-বিল্ড কনফিগ
capacitor.config.json → অ্যাপের নাম, আইডি, রঙ ইত্যাদি সেটিংস
```

## ✏️ অ্যাপ আপডেট করার নিয়ম

1. `www/` ফোল্ডারের ভেতরের `index.html`, `app.js`, বা `styles.css` এডিট করুন
2. GitHub-এ push করুন
3. Actions ট্যাব থেকে নতুন APK ডাউনলোড করুন — ব্যস, আর কিছু করতে হবে না
