# file-organizer
# File Organizer

Sorts text and PDF files into folders by their content, using an LLM.

## Features
- Classifies files as Invoices, Resumes, Meetings or Others
- Reads .txt and text-based .pdf files
- Preview mode before moving anything
- Does not overwrite files with the same name
- Undo using a move log

## Tech
Python, Google Colab AI, pypdf

## How to run
1. Open `file_organizer.ipynb` in Google Colab
2. Run the cells in order
3. Add your sample files to the `downloads` folder
4. Run `organize()` to preview
5. Run `organize(dry_run=False)` to move files
6. Run `undo()` to reverse the moves

## Limitations
- Scanned PDFs are not supported
- The LLM can misclassify files, so check the preview
- File text is sent to an AI model, so use sample data only
- Does not rename files yet
