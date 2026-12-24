MyStudyHub PWA — GitHub Pages প্রকাশের নির্দেশনা

এই প্যাকেজটি PWA হিসেবে প্রস্তুত। Install App বাটন পেতে HTTPS-এ হোস্ট করতে হবে।

GitHub Pages-এ প্রকাশ:
1. GitHub-এ সাইন ইন করে New repository তৈরি করুন (যেমন: mystudyhub)।
2. Repository-টি Public রাখুন।
3. এই ZIP Extract করে ভেতরের সব ফাইল/ফোল্ডার repository-র root-এ Upload files দিয়ে আপলোড করুন।
   নিশ্চিত করুন index.html, manifest.webmanifest, sw.js এবং icons ফোল্ডার সরাসরি root-এ আছে।
4. Commit changes করুন।
5. Repository Settings > Pages > Build and deployment থেকে Deploy from a branch নির্বাচন করুন।
6. Branch: main এবং Folder: /(root) নির্বাচন করে Save করুন।
7. প্রকাশিত https://YOUR-USERNAME.github.io/mystudyhub/ ঠিকানাটি Android Chrome-এ খুলুন।
8. কিছুক্ষণ অপেক্ষা করুন। MyStudyHub-এ “অ্যাপ ইনস্টল” বাটন আসবে; না এলে Chrome মেনু > Install app / Add to Home screen ব্যবহার করুন।

গুরুত্বপূর্ণ:
- আমি আপনার GitHub অ্যাকাউন্টে প্রবেশ বা আপনার হয়ে প্রকাশ করতে পারি না; তাই লাইভ URL এখনো তৈরি হয়নি।
- প্রথমবার অনলাইনে খুলে বই যোগ করুন। ব্রাউজারের IndexedDB-তে বই/নোট থাকবে; একই origin-এ থাকবে।
- ব্রাউজারের ডেটা মুছলে স্থানীয় বই হারাতে পারে। MyStudyHub-এর Backup বাটন দিয়ে JSON ব্যাকআপ রাখুন।
- PWA shell ক্যাশ হয়; আগে ডাউনলোড করা PDF বইগুলো অ্যাপের নিজস্ব IndexedDB-তে থাকে।
