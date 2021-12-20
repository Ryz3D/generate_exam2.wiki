# Installation

To convert example1.xml you need:
- The scripts (keep this folder structure):
  - ``environments``
    - _envhelper.py
    - exam.py
  - ``examples``
    - ``tasks``
      - coil1_??.xml
    - example1_??.xml
  - generate_exam.py
- Python 3 (to run)
- A LaTeX installation like [MiKTeX](https://miktex.org/download) including pdflatex (optional, to generate .pdf files)

## Launching

The easiest way to launch is from the folder where generate_exam.py is located at (the root folder). As a start, try:

``python generate_exam.py -t example1``

which should leave you with a folder ``aux_files`` and two .tex files in it.

For detailed usage, see

``python generate_exam.py -h``

For generating PDF files, see [here](https://github.com/Ryz3D/generate_exam2/wiki/Extra:-Generating-PDF)