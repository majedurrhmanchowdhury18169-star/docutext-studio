DocuText Studio — নেটিভ অ্যান্ড্রয়েড (.APK) বিল্ড নির্দেশিকা
============================================================

এই প্রজেক্টটি ১০০% অফলাইন (কোনো ইন্টারনেট পারমিশন বা বিজ্ঞাপন নেই)।

পদ্ধতি ১: Android Studio দিয়ে (কম্পিউটারে)
1. ZIP ফাইলটি Extract করুন।
2. Android Studio খুলে "Open" থেকে DocuTextStudio_Android ফোল্ডারটি সিলেক্ট করুন।
3. Gradle Sync শেষ হলে উপরের মেনু থেকে: Build > Build Bundle(s) / APK(s) > Build APK(s) ক্লিক করুন।
4. তৈরি হওয়া APK পাবেন: app/build/outputs/apk/debug/app-debug.apk

পদ্ধতি ২: মোবাইল থেকেই ফ্রি Cloud Build (কম্পিউটার ছাড়াই)
1. GitHub.com-এ গিয়ে একটি নতুন Repository তৈরি করুন।
2. এই ZIP-এর ভেতরের সব ফাইল (`.github` ফোল্ডারসহ) সেখানে আপলোড করুন।
3. রিপোজিটরির "Actions" ট্যাবে গিয়ে "Build DocuText Studio APK" রান করুন।
4. ২ মিনিট পর "Artifacts" সেকশন থেকে সরাসরি `DocuTextStudio-APK` ডাউনলোড করে ফোনে ইনস্টল করুন!
