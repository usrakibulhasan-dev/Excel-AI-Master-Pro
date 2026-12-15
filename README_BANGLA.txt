Excel AI Master Pro — 0.1 Starter (MIT)
এটি APK নয়; Android source project ও Windows server। Android অ্যাপ শুধু ব্রাউজারে সার্ভার খোলে।
১. Windows-এ Python 3.11/3.12 ও Ollama ইনস্টল করুন (python.org, ollama.com)। Ollama চালু রাখুন।
২. server/INSTALL.bat চালান। মডেল ও লাইব্রেরি ডাউনলোডে ইন্টারনেট লাগবে।
৩. server/START.bat চালিয়ে কম্পিউটারে http://127.0.0.1:8501 খুলুন। নিজের পাসওয়ার্ড দিন।
৪. মোবাইলের জন্য শুধু বিশ্বস্ত ব্যক্তিগত Wi-Fi-তে START_LAN.bat চালান। ipconfig থেকে PC IPv4 নিয়ে ফোনের ব্রাউজারে http://IP:8501 খুলুন। Windows firewall-এ শুধু Private network অনুমতি দিন। HTTP এনক্রিপ্টেড নয়; গোপন ফাইল ব্যবহার করবেন না। ইন্টারনেটে পোর্ট খুলবেন না।
৫. APK চাইলে Android Studio (developer.android.com/studio) দিয়ে android ফোল্ডার খুলুন, SDK 35 ও JDK 17 সেটআপ করুন, Gradle sync করুন। Build > Build APK(s) থেকে debug APK তৈরি করুন। এটি কেবল browser launcher; APK ছাড়াও ফোনের ব্রাউজার দিয়ে ব্যবহার করা যায়।
সুবিধা: XLSX/CSV merge, duplicate removal, summary, group sum, Excel export, Ollama chat (প্রথম ৫ সারির নমুনা)। মূল ফাইল বদলায় না।
নেই: autonomous code execution, image/PDF/voice/web research, persistent memory, native offline AI, full formatting preservation, encrypted remote access।
Windows ও Android-এ পরীক্ষা করা হয়নি। প্রথমে নমুনা ডেটা ব্যবহার করুন।
