# TetraPak Production Analytics — Fresh Android Project

এই প্রজেক্টটি 29 November 2026-এ আপলোড করা `TetraPak_Production_Analytics_Final_Updated_v3 (1).html` ফাইল থেকে তৈরি।

## সাদা স্ক্রিন এড়াতে কী করা হয়েছে
- HTML ফাইলটি APK-এর ভেতরে `app/src/main/assets/index.html` হিসেবে রাখা হয়েছে।
- অ্যাপ চালু হলে `file:///android_asset/index.html` থেকে HTML খোলে।
- কোনো GitHub Pages বা বাহ্যিক ওয়েবসাইট থেকে অ্যাপের মূল HTML লোড করার প্রয়োজন নেই।
- JavaScript ও DOM Storage চালু আছে, যাতে HTML-এর UI এবং localStorage কাজ করতে পারে।

## ফোন দিয়ে APK Build
1. ZIP ফাইলটি GitHub repository-তে upload করুন (Extract করে সব ফাইল repository-র root-এ দিন)।
2. Repository-র Actions tab খুলুন।
3. `Build TetraPak APK` workflow নির্বাচন করুন।
4. `Run workflow` চাপুন।
5. Build শেষ হলে workflow run-এর নিচে Artifacts থেকে `TetraPak-Production-Analytics-debug-apk` ডাউনলোড করুন।
6. ZIP extract করে `app-debug.apk` ফোনে install করুন।

## গুরুত্বপূর্ণ
- এটি Android source project; APK আগে থেকে তৈরি করা নেই।
- GitHub Actions-এ প্রথম build-এ dependency download ও build হতে কিছু সময় লাগতে পারে।
- এই build-এ Firebase যুক্ত করা হয়নি। Firebase Authentication/Firestore/Storage এবং local data sync আলাদা ধাপে করতে হবে।
- HTML/JavaScript syntax check করা হয়েছে; Android device-এ runtime test এখনো করা হয়নি।
