# Automated Data Extraction and Invoice Management (Swipe)

This repository contains a full-stack prototype for "Automated Data Extraction and Invoice Management".

Overview
- Backend: Node.js + Express handling file uploads and running an extraction pipeline (Gemini if configured, otherwise PDF text extraction + OCR fallback + Excel parsing).
- Frontend: React + Vite with Redux Toolkit for central state (Invoices, Products, Customers). Upload files, review extracted data, edit missing fields, and keep related entities in sync.

Folders
- `backend/` - Express server and extraction scripts
- `frontend/` - React app (Vite) with Redux
- `assignment_test_cases/` - provided invoices and test PDFs used by the batch runner

Quickstart
1. Backend
	- cd backend
	- npm install
	- npm run dev
	- POST to http://localhost:4000/api/upload with form-data `file` field
	- `npm run process-testcases` will run the batch processor against `assignment_test_cases/*` and write per-file `.extracted.json` outputs and a `process_results.json` summary.

2. Frontend
	- cd frontend
	- npm install
	- npm run dev
	- Open the Vite URL and use the Upload panel to send files to the backend. Missing fields appear in the Missing Fields panel for quick edits.

Environment / Notes
- `GEMINI_API_KEY` (optional) — when present the extractor will attempt to call Gemini (stubbed) for document processing. Without it the extractor falls back to `pdf-parse`, `tesseract.js` for images, and `xlsx` for spreadsheets.
- Scanned PDFs may require converting pages to images before OCR (tools such as Poppler). The extractor currently flags scanned PDFs with `extracted.needs_ocr` and a short message when direct text extraction fails.
- The batch runner skips files ending with `.extracted.json` to avoid recursive processing artifacts.

See `backend/README.md` and `frontend/README.md` for more implementation details and deployment notes.

---

If you want, I can now finish the rebase and push the full project history to the remote (resolve conflicts and complete the push). 
