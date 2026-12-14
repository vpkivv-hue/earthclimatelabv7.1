# Earth and Climate Lab - APK बनाने की फ़ोल्डर (GitHub से)

इस फ़ोल्डर में सब तैयार है। आपको सिर्फ़ इसे GitHub पर डालना है; APK GitHub खुद बना देगा (मुफ़्त)।

## चरण
1. github.com पर खाता बनाएँ / लॉगिन करें।
2. ऊपर दाएँ "+" → New repository → नाम: earth-climate-lab → Public या Private → Create repository।
3. नई खाली रिपॉज़िटरी में "uploading an existing file" दबाएँ।
4. ZIP को पहले खोलें (Extract), फिर अंदर की **सभी** फ़ाइलें व फ़ोल्डर (www, assets, package.json, capacitor.config.json, .github ...) खींचकर छोड़ें → Commit changes।
5. अगर `.github` फ़ोल्डर अपलोड नहीं हुआ (छिपा फ़ोल्डर होने से कभी-कभी छूट जाता है): Add file → Create new file → नाम में लिखें `.github/workflows/build-apk.yml` → `build-apk-workflow.yml.txt` की पूरी सामग्री चिपकाएँ → Commit।
6. ऊपर "Actions" टैब खोलें → (पहली बार) "I understand my workflows, enable them" दबाएँ।
7. बाईं ओर "Build Android APK" चुनें → "Run workflow" → Run workflow। (या कोई नई फ़ाइल commit करने पर अपने आप चलता है।)
8. 6–12 मिनट में हरा ✔ आएगा। उस रन को खोलें → नीचे "Artifacts" में **EarthClimateLab-APK** दबाकर ZIP डाउनलोड करें।
9. ZIP खोलने पर **app-debug.apk** मिलेगी। इसे फ़ोन में भेजें और इंस्टॉल करें (Settings में "अज्ञात स्रोत से इंस्टॉल" की अनुमति देनी पड़ सकती है)।

## ऐप बदलना हो
`www/index.html` को नई HTML फ़ाइल से बदलें (GitHub में फ़ाइल खोलकर Edit/Upload) → Commit → APK अपने आप फिर बनेगी।

## अपडेट कैसे पहुँचाएँ (सर्वर के बिना)
- हर बार `www/index.html` बदलकर Commit करने पर GitHub नई APK बनाता है और उसे रिपॉज़िटरी के **Releases** में रख देता है।
- ऐप के होम पेज पर नीचे **"🔄 अपडेट जाँचें"** बटन है। दबाने पर ऐप GitHub से पूछता है कि नया build है या नहीं, और हो तो **डाउनलोड पेज** खोलने का बटन दिखाता है। वहाँ से नई APK डाउनलोड करके इंस्टॉल कर लें (पुरानी के ऊपर ही चढ़ जाती है, डेटा बना रहता है)।
- इसके लिए रिपॉज़िटरी **Public** होनी चाहिए।

## नोट
- यह debug-APK है: बाँटने और चलाने के लिए ठीक। Play Store पर डालने के लिए signed AAB चाहिए (अलग कदम)।
- ऐप का नाम व आइकन: नाम `capacitor.config.json` में (appName), आइकन `assets/icon-only.png` बदलकर।
