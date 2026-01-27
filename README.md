# KADsampleproject
OCR-based extraction and API for structured data from valuation reports.


✨ Features

✅ OCR extraction from scanned PDFs and images
✅ Image preprocessing for high accuracy
✅ Structured field mapping (JSON schema)
✅ Data validation using schemas
✅ MongoDB storage
✅ REST API for accessing extracted data


🏗️ Project Architecture
PDF / Image
    ↓
Image Preprocessing (OpenCV)
    ↓
OCR Engine (Tesseract / EasyOCR)
    ↓
Text Parsing & Field Mapping
    ↓
Schema Validation (Pydantic)
    ↓
MongoDB Storage
    ↓
REST API (FastAPI)
