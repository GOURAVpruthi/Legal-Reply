# Detailed Process: How to Use These Files

This document explains the complete workflow to generate a strong GST notice reply.

## 1) Setup and run

1. Create and activate virtual environment.
2. Install dependencies from `requirements.txt`.
3. Start app with `streamlit run app.py`.

## 2) Understand each input in the UI

### A. Upload GST Notice (mandatory for best output)
- Purpose: Provides factual allegations, invoked sections, tax period, and proposed tax/interest/penalty.

### B. Upload Supporting Workings (PDF/TXT/XLSX/XLS)
- Purpose: Adds factual evidence and reconciliation logic.
- Excel support:
  - Multiple sheets are read.
  - Top rows are used for quick context extraction in the draft.

### C. Sample Reply Format (style reference only)
- Purpose: Use as tone/structure reference.
- Rule:
  - Draft should **not** copy exact text from sample.
  - Draft should create fresh legal content using notice + workings + user points.

### D. Specific case points/opinion (optional)
- Purpose: Add strategic instructions and factual clarifications.

### E. Latest GST law updates/case notes (optional)
- Purpose: Add latest circulars, judgments, notifications, or internal legal notes.
- Example inputs:
  - Recent High Court/Supreme Court ITC interpretation.
  - New CBIC circular reference.
  - Departmental instruction relevant to notice issue.

## 3) Internal workflow (`app.py`)

1. Parses notice/support docs (`read_upload`).
2. Extracts PDF text (`read_pdf`).
3. Extracts Excel content sheet-wise (`read_excel`).
4. Converts sample reply into style cues (`extract_style_guidance`) instead of direct copy.
5. Builds facts, issue-wise rebuttal, law references, and prayer.
6. Appends base legal references + user-provided latest updates.

## 4) Review checklist before filing

- Notice details (number/date/period) match exactly.
- Demand figures and tables are correct.
- Reconciliations are attached and internally consistent.
- Draft does not unintentionally admit liability.
- Legal sections/case references are current and relevant.
- Prayer clause includes hearing request where needed.

## 5) Finalization workflow

1. Generate first draft.
2. Get legal/professional review.
3. Add annexure index and documentary references.
4. Final sign-off by authorized signatory.
5. Submit on portal/department channel within deadline.

## 6) Limitations

- Tool quality depends on clarity of uploaded notice/workings.
- For image-only scans, OCR may be needed externally.
- Always validate latest GST law before submission.
