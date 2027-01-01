# মোবাইল দিয়ে Passport AI APK তৈরি

এই প্রজেক্টটি সোর্স কোড; ZIP ফাইলটি নিজে ইনস্টলযোগ্য APK নয়। Android ফোনের Chrome ব্রাউজার দিয়ে GitHub Actions ব্যবহার করে APK তৈরি করা যাবে।

## ধাপ
1. GitHub অ্যাকাউন্টে সাইন ইন করুন: https://github.com
2. `New repository` দিয়ে `PassportAI` নামে একটি Public বা Private repository তৈরি করুন।
3. এই ZIP Extract করে ভেতরের `PassportAI` ফোল্ডারের সব ফাইল ও `.github` ফোল্ডারসহ repository-তে upload করুন। `.github/workflows/build-apk.yml` ফাইলটি অবশ্যই একই পথেই থাকতে হবে।
4. Repository-তে `Actions` ট্যাব খুলুন। প্রথমবার GitHub Actions চালু করতে বললে Enable করুন।
5. `Build Passport AI APK` workflow নির্বাচন করে `Run workflow` চাপুন।
6. Build শেষ হলে সবুজ Success চিহ্ন আসবে। নিচে `Artifacts` থেকে `PassportAI-debug-APK` ডাউনলোড করুন।
7. ডাউনলোড করা ZIP খুলে `app-debug.apk` বের করুন। APK-তে চাপ দিয়ে Install করুন। Android চাইলে Chrome/Files-এর জন্য `Install unknown apps` অনুমতি দিন; ইনস্টল শেষে অনুমতিটি বন্ধ করে দিতে পারেন।

## গুরুত্বপূর্ণ
- Build ব্যর্থ হলে Actions-এর লাল failed run খুলে error log দেখতে হবে; log পাঠালে ঠিক করতে সাহায্য করা যাবে।
- এটি debug APK, Play Store release নয়।
- এই build workflow APK compile করে; অ্যাপের সব AI ফিচার বা ছবি-প্রসেসিং সঠিকভাবে কাজ করছে কি না, তা আলাদা করে বাস্তব ফোনে পরীক্ষা করতে হবে।
