# Jarvish AI — Android पर इंस्टॉल करने योग्य PWA

## इस पैकेज में क्या है
- `index.html`: Jarvish का मोबाइल इंटरफेस, हिंदी speech input/output
- `manifest.webmanifest`: ऐप इंस्टॉल पहचान
- `sw.js`: बेसिक offline app shell

## जरूरी सीमा
आपकी मूल HTML फाइल Claude के `claude.use('sample')` और `claude.use('dictation')` पर निर्भर थी। वे सामान्य Chrome/PWA में उपलब्ध नहीं होते। इस संस्करण में UI और ब्राउज़र-आधारित आवाज़ रखी गई है, लेकिन असली AI जवाब के लिए सुरक्षित HTTPS backend जरूरी है।

## मोबाइल से इंस्टॉल कैसे करें
1. इन फाइलों को किसी HTTPS static hosting पर अपलोड करें (उदाहरण: GitHub Pages)।
2. अपने Android फोन में Chrome से वेबसाइट खोलें।
3. Chrome मेन्यू (⋮) → **Install app** या **Add to Home screen** चुनें।
4. Jarvish होम स्क्रीन पर ऐप की तरह खुलेगा।

## AI जवाब चालू करने के लिए
- एक HTTPS backend बनाना होगा जो `POST` JSON `{ "message": "..." }` स्वीकार करे और `{ "reply": "..." }` लौटाए।
- Backend में AI provider की API key secret/environment variable में रखें।
- API key को `index.html` में कभी न डालें।
- Backend तैयार होने पर `index.html` में `const API_URL = "";` को अपने backend endpoint से बदलें।

## क्या यह APK है?
नहीं। यह installable PWA package है, native APK नहीं। PWA को Chrome से ऐप की तरह इंस्टॉल किया जा सकता है। Native APK बनाने के लिए Android build environment/online build pipeline की जरूरत होगी।
