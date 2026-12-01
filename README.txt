MR NexGen — PYQ MASTER (Enhanced)

Features:
- Upload text-based PDF and extract numbered MCQs with A/B/C/D options
- Detect answer markers (Answer: B / Ans. B) and simple numbered answer keys
- Subject/test name
- Timer: no timer, 15, 30, 45, 60 minutes; auto-submit at zero
- Negative marking: 0, -0.25, -0.33, -0.50, -1
- Randomized question order
- Result, percentage, accuracy, correct/wrong/unanswered
- Answer review
- Recent score history saved in browser localStorage
- Practice wrong questions from the latest completed test
- PWA installable shell

How to test:
1. Extract ZIP.
2. Host the files on GitHub Pages (free) or another HTTPS static host.
3. Open the HTTPS URL in Chrome on Android.
4. Upload a text-selectable PDF. PDF.js is loaded from a CDN, so internet is needed to load the PDF library.
5. Verify the extracted questions and answer keys against your source PDF.

Important:
- Scanned image PDFs are not OCR-enabled in this build.
- PDF layouts vary; parser supports common numbered question and A/B/C/D option formats. Check all extracted questions and answers.
- History is stored locally in the same browser/device. Clearing browser site data can erase it.
- This is a web app/PWA. APK packaging requires wrapping the hosted PWA (for example, PWABuilder or Bubblewrap). APK signing/export availability can change; some providers may require setup/account.
- Do not publish private PDFs. Only host the app source files; PDFs are selected and processed in the browser.
