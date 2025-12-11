# OCR Text Scanner

A GUI-based OCR application that extracts text from images using PyTesseract and Tkinter.

## Features

- Load images from file
- Select regions of interest (ROI) for targeted OCR
- Extract text using Tesseract OCR
- Visual overlay showing detected text regions
- Copy extracted text to clipboard
- Real-time text statistics

## Requirements

- Python 3.7+
- Tesseract OCR installed
- Required packages: `pillow`, `pytesseract`

## Installation

1. Install Tesseract OCR:
   - Windows: Download from https://github.com/UB-Mannheim/tesseract/wiki
   - macOS: `brew install tesseract`
   - Linux: `sudo apt-get install tesseract-ocr`

2. Install Python packages:
   ```bash
   pip install pillow pytesseract
   ```

3. Update Tesseract path in `ocr_scanner.py` (line 11) if needed

## Usage

Run the application:
```bash
python ocr_scanner.py
```

1. Click "Load Image" to select an image file
2. Optionally drag to select a region of interest
3. Click "Run OCR" to extract text
4. View results and copy text as needed

## Built With

- Tkinter (GUI)
- Pillow (Image processing)
- PyTesseract (OCR engine)