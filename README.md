# Safalta Paper Studio — AI Question Paper Maker

**सफलता एक्सप्रेस कोचिंग सेंटर** (ओलीपुर रोड, चाँदनी चौक, नरहट) के लिए ऑटोमैटिक A4 प्रश्न-पत्र जनरेटर।

## Features
- **One-Box Paste (No MS Word Needed):** Objective (MCQ), लघु उत्तरीय (Short), और दीर्घ उत्तरीय (Long) प्रश्न एक साथ पेस्ट करें — ऑटोमैटिक 2-Column A4 फॉर्मेट में अरेंज हो जाएगा।
- **Official Coaching Header + Logo:** हर A4 पेज पर बॉर्डर, ऑफिशियल लोगो, मोबाइल नंबर और पता ऑटोमैटिक सेट रहता है।
- **Gemini AI Studio:** AI से नया पेपर बनाएं, OCR/हिंदी स्पेलिंग सुधारें, Answer Key जनरेट करें, और Hindi ↔ English ट्रांसलेट करें।
- **1-Click Export:** Print / Save as A4 PDF और MS Word (`.doc`) डाउनलोड।

## GitHub + Vercel Deploy Steps (2 Minutes)

### Step 1: GitHub पर Push करें
```bash
git init
git add .
git commit -m "Initial commit: Safalta AI Question Paper Maker"
git branch -M main
git remote add origin https://github.com/rahulkumarraj5921/safalta-paper-maker.git
git push -u origin main
```

### Step 2: Vercel पर Deploy करें
1. [vercel.com](https://vercel.com) पर लॉगिन करें और **Add New → Project** पर क्लिक करें।
2. अपनी GitHub repo `safalta-paper-maker` को **Import** करें।
3. **Environment Variables** में यह key जोड़ें (AI फीचर्स के लिए, फ्री API key [Google AI Studio](https://aistudio.google.com/apikey) से लें):
   - **Name:** `GEMINI_API_KEY`
   - **Value:** आपकी Gemini API Key
4. **Deploy** पर क्लिक करें — आपकी वेबसाइट लाइव हो जाएगी!
