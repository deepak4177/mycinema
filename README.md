# My Cinema – WebView APK प्रोजेक्ट

एक सिंपल Android ऐप जो अंदर आपकी वेबसाइट खोलती है। फ़ोन और Android TV / Mi Box दोनों पर चलती है।

## URL और नाम बदलना
फ़ाइल खोलो: `app/src/main/res/values/config.xml`

- `app_name` → ऐप का नाम
- `start_url` → आपकी वेबसाइट का URL (अभी `https://test.com` है)
- `block_external_navigation` → `true` रखोगे तो ऐप दूसरी साइट्स पर नहीं जाएगी

## GitHub से APK बनवाना
1. github.com पर अकाउंट बनाओ और **New repository** से नई रिपॉज़िटरी बनाओ।
2. इस zip को **पहले extract** करो (GitHub zip फ़ाइल नहीं खोलता)।
3. रिपॉज़िटरी में **Add file → Upload files** पर जाओ और extract हुए फ़ोल्डर के **अंदर की सारी फ़ाइलें और फ़ोल्डर** (`app`, `.github`, `build.gradle`, `settings.gradle`, `gradle.properties`) खींचकर डालो। फिर **Commit changes** दबाओ।
4. ऊपर **Actions** टैब खोलो। "Build APK" चलता दिखेगा, 3–6 मिनट रुको।
5. हरा ✓ आने पर उस run पर क्लिक करो, नीचे **Artifacts** में `MyCinema-APK` डाउनलोड करो। उसे extract करने पर `app-debug.apk` मिलेगी।

अगर **Actions** टैब में कुछ नहीं चला, तो शायद `.github` फ़ोल्डर अपलोड नहीं हुआ (हिडन फ़ोल्डर)। तब **Add file → Create new file** में नाम `.github/workflows/build.yml` लिखो और इस प्रोजेक्ट की `build.yml` फ़ाइल का पूरा टेक्स्ट पेस्ट कर दो।

## URL बदलकर दोबारा बनाना
GitHub में `config.xml` खोलो → ✏️ (Edit) दबाओ → `start_url` बदलो → Commit। APK अपने आप दोबारा बनेगी।

## Mi Box / फ़ोन पर इंस्टॉल
- **फ़ोन:** APK खोलो, "Install unknown apps" की अनुमति दो, इंस्टॉल करो।
- **Mi Box:** APK को pendrive में डालकर या Send Files to TV जैसी ऐप से भेजो, फिर फ़ाइल मैनेजर से इंस्टॉल करो (Settings → Security & restrictions → Unknown sources चालू करना पड़ सकता है)। ऐप TV के होम स्क्रीन पर "My Cinema" नाम से दिखेगी।

## ध्यान रखें
- TV रिमोट से चलाने के लिए आपकी वेबसाइट के बटन D-pad से चुनने लायक (focusable) होने चाहिए।
- यह debug APK है, जो इंस्टॉल करने के लिए बिल्कुल ठीक है। Play Store पर डालने के लिए अलग से signed release बिल्ड चाहिए होगी।
