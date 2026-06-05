# Detection of Adversarial Attacks on Data

Lightweight research toolkit to detect adversarial and prompt-injection-style attacks embedded in PDFs and images. Provides a FastAPI backend with multi-modal scanners (text/ocr + image spectral analysis) and a Vite/React frontend for visualization.

**Highlights**
- PDF RVE (Rendered vs Extracted) analysis to find machine-readable but visually-hidden text.
- Spectral DCT-based image scanner that flags high-frequency artifacts often introduced by adversarial/steganographic methods.
- PSNR / L-infinity comparison utilities for stealth/perturbation measurement.
- Optional LLM guardrail integration (Groq) to classify suspicious hidden text.

**Quick Links**
- API entry: [main.py](main.py)
- PDF RVE scanner: [rve_detector.py](rve_detector.py)
- Spectral image scanner: [spectral_scanner.py](spectral_scanner.py)
- Image comparison metrics: [art_metrics.py](art_metrics.py)
- Semantic/LLM guardrail: [semantic_analyzer.py](semantic_analyzer.py)
- Example poison generators (research/demo only): [poison_image.py](poison_image.py), [poison_pdf.py](poison_pdf.py)
- Frontend: [frontend/package.json](frontend/package.json)

Requirements
- Python 3.8+ (3.10+ recommended)
- Node.js 18+ / npm or yarn for the frontend
- System packages (external):
  - Tesseract OCR (for `pytesseract`) — install the OS package/binary and set `TESSERACT_CMD_PATH` if non-standard.
  - Poppler (for `pdf2image`) — needed to render PDFs on some systems. On Windows, set `POPPLER_PATH` to the Poppler bin folder.

Python dependencies (install with pip)

```bash
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate     # Windows PowerShell

pip install -r requirements.txt  # if you maintain a requirements file
# Or install the core packages directly:
pip install fastapi uvicorn python-multipart python-dotenv PyMuPDF groq pytesseract pdf2image Pillow numpy scipy opencv-python-headless stegano
```

NOTE: Some packages (PyMuPDF, OpenCV) may have platform-specific wheels. Prefer `opencv-python-headless` on servers.

Environment variables
- `GROQ_API_KEY` — (optional) API key used by `semantic_analyzer.py` to call the Groq LLM guardrail. If not set, semantic checks will default to a conservative (safe) outcome.
- `TESSERACT_CMD_PATH` or `TESSERACT_PATH` — optional path to the Tesseract binary when it is not on PATH.
- `POPPLER_PATH` — optional path to Poppler utilities for `pdf2image` on Windows.

Running the backend (development)

```bash
# from repository root
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

API: Endpoints
- POST `/scan` — multipart form with `file` field. Accepts `pdf`, `png`, `jpg`, `jpeg`.
  - PDFs are analyzed via the RVE pipeline: machine text extraction + OCR rendering + embedded image scanning.
  - Images are analyzed via spectral density checks.
  - Response: JSON with `status`, `file_type`, and `scan_results` (see [main.py](main.py) for payload shape).
- POST `/compare` — multipart form with `original` and `poisoned` files. Accepts `pdf`, `png`, `jpg`, `jpeg`.
  - If a PDF is provided it is converted (first page) to PNG for metric calculations.
  - Returns `comparison_results` with `original_analysis`, `poisoned_analysis`, and `stealth_metrics` (PSNR/MSE/L-inf).

Frontend

```bash
cd frontend
npm install
npm run dev
```

- The frontend is a Vite + React + TypeScript app. It expects the backend to be reachable (CORS is allowed by default in `main.py` during development).

Files and purpose
- `main.py` — FastAPI app and HTTP API surface.
- `rve_detector.py` — PDF analysis: text extraction, OCR rendering, hidden-text detection, embedded-image scanning.
- `spectral_scanner.py` — DCT-based spectral analysis for images.
- `art_metrics.py` — PSNR / L-infinity / MSE calculations for comparing images.
- `semantic_analyzer.py` — LLM-based guardrail that calls Groq. This module performs lazy initialization and will not crash the API if the key is missing; it returns a conservative verdict instead.
- `poison_image.py`, `poison_pdf.py` — demonstration scripts that create adversarial/hidden content. These are research examples; avoid running them on public systems or with sensitive payloads.

Security & Ethics
- This repository contains dual-use research code. The detection tools are intended for defensive research and evaluation only. Do not use the included poisoning scripts to attack third-party systems or people.
- Never commit secrets. Do not add API keys or credentials into the repository. Use `.env` for local development and ensure it is in `.gitignore`.

Troubleshooting
- If OCR fails on Windows, verify `TESSERACT_CMD_PATH` points to a working `tesseract.exe`.
- If `pdf2image` cannot render PDFs, install Poppler and set `POPPLER_PATH` to the Poppler `bin` folder.
- If OpenCV cannot be installed, try `pip install opencv-python-headless`.