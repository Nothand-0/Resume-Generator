# Resume-Generator
# Intelligent Resume Generator (Vanilla JS)

Privacy-first, ATS-friendly resume builder that runs entirely in your browser—**no React**, no backend.

## Features
- Content generation from user inputs
- Industry keyword optimization + JD match (TF-IDF + cosine)
- ATS compatibility checker (heuristics from common ATS guidance)
- Export to **DOCX**, **PDF**, **HTML**
- Three visual templates with customization
- Feedback loop (accepted keywords stored in localStorage)
- Section-by-section preview
- Local storage with **IndexedDB** (resume drafts) and **localStorage** (preferences)

## Getting Started
1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
2. Fill in your details on the left; preview updates on the right.
3. Paste a JD; view match score + overlapping keywords.
4. Fix ATS flags; choose your template.
5. Export to PDF/DOCX/HTML.

### CDN note
The app references `pdfmake` and `docx` from public CDNs. If your environment blocks CDNs, download those files and serve them locally, then update the `<script>` tags in `index.html`.

## Privacy
All data stays local (IndexedDB/localStorage). Clear data via the **Storage** panel.

## Cross-browser
Test on target browsers. For legacy support, prefer text-based PDF exports and standard fonts.

## Folder Structure
```
resume-gen-vanilla/
  index.html
  css/styles.css
  js/
    app.js
    atsChecker.js
    jdMatcher.js
    export.js
    storage.js
    templates.js
  assets/
```

## Known Limitations
- ATS systems vary; checks are heuristic.
- TF-IDF is keyword-centric and may miss semantic matches.

## Future Enhancements
- Optional Web Worker for JD matching
- Embeddings (ONNX Runtime Web) for semantic similarity
- More templates and internationalization

Generated on 2025-11-27 08:16 UTC
*{box-sizing:border-box}
body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Arial,sans-serif;margin:0;color:#1f2937}
.layout{display:grid;grid-template-columns:360px 1fr;height:100vh}
.left{padding:16px;border-right:1px solid #eee;overflow:auto}
.right{padding:24px;overflow:auto}
.block{margin:12px 0}
input,textarea,select{width:100%;padding:8px;margin-top:4px;border:1px solid #d1d5db;border-radius:6px}
.resume h1{margin:0 0 4px 0}
.resume h2{font-size:16px;margin-top:18px;border-bottom:2px solid var(--accent,#2a6f97)}
.info{font-size:12px;color:#6b7280;margin-top:6px}
.exportBar{margin-top:24px;display:flex;gap:8px}
button{padding:8px 12px;border:1px solid #d1d5db;background:#f9fafb;border-radius:6px;cursor:pointer}
button:hover{background:#eef2ff}
.template-classic{--accent:#2a6f97}
.template-modern{--accent:#005b96}
.template-tech{--accent:#374151}

