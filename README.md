# GST Notice Reply Draft Assistant

A Streamlit-based drafting assistant to help prepare **structured GST notice replies** for department submission.

It supports:
- Uploading a GST notice (PDF/TXT)
- Uploading supporting working papers (PDF/TXT/XLSX/XLS)
- Providing a sample reply only as language/style reference (no exact copy)
- Adding optional taxpayer-specific legal/factual points
- Adding latest GST law/circular/case notes manually
- Generating a polished draft reply that can be downloaded

---

## Project files and what each file does

- `app.py`  
  Main Streamlit application (UI + parsing + draft generation logic).
- `gst_knowledge.py`  
  Baseline GST legal reference snippets + support for user-provided latest updates.
- `requirements.txt`  
  Python package dependencies (`streamlit`, `PyPDF2`, `pandas`, `openpyxl`, `xlrd`).
- `PROCESS.md`  
  Detailed end-to-end operational process (inputs, review, and finalization).

---

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

---

## Important note on “AI brain” behavior

- The app uses your sample reply only for **style guidance** (tone/format), not direct copy-paste.
- The app builds a fresh draft from notice facts + supporting workings + your specific points.
- You can paste latest GST law updates in the dedicated input to push current legal references into the draft.

---

## Legal disclaimer

This tool is a drafting assistant and **not legal advice**.  
Always get final vetting from a qualified GST practitioner/advocate before filing.
