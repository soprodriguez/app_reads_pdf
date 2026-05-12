# PDF Reader (Text-to-Speech) - Python

## Description

This project is a Python application that reads a PDF file aloud using text-to-speech. It extracts text from the PDF and converts it into spoken audio, allowing users to listen to the content instead of reading it.

The program processes multiple pages and reads them sequentially, starting from a specified page.

## Features

* Convert PDF text into speech
* Read multiple pages automatically
* Hands-free listening experience
* Simple and lightweight script
* Adjustable starting page

## Technologies Used

* **Python**
* **pyttsx3** (for offline text-to-speech)
* **PyPDF2** (for reading and extracting PDF text)

## Requirements

* Python installed on your system
* pyttsx3
* PyPDF2

## Installation

Install the required libraries using pip:

```id="pdfread1"
pip install pyttsx3 PyPDF2
```

## How to Run the Program

1. Save the code in a Python file (e.g., `pdf_reader.py`).
2. Place your PDF file (e.g., `mislead.pdf`) in the same directory.
3. Open your terminal or IDE.
4. Run the program:

   ```
   python pdf_reader.py
   ```
5. The program will start reading the PDF aloud.

## Example Usage

* Input:

  * PDF file: `mislead.pdf`

* Output:

  * The program reads the text from the PDF starting from page 3 and continues through the rest of the document.

## Notes

* The program uses offline text-to-speech (no internet required).
* You can change the starting page by modifying the loop range.
* Some PDFs may have limited text extraction depending on formatting.
* This project is useful for accessibility and hands-free reading.

## Future Improvements

* Add GUI interface
* Allow user to select PDF file
* Add playback controls (pause, stop, speed adjustment)
* Save audio as an MP3 file
