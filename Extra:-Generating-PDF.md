# Generating PDF

If you have pdflatex installed (which is highly recommended), you're able to automatically convert the .tex code into .pdf files using the flag ``-p``.

To check if it's installed successfully execute this in your terminal:

``pdflatex --version``

To install it I'd personally recommend getting [MiKTeX](https://miktex.org/download), but most LaTeX installations should work.

If you are not using the lastpage package, you can probably use ``-p1`` to skip the second conversion. The pdf file is generated twice because the lastpage package has a tendency to put "??" for the page number after the first conversion. It should be fine though if it's generated twice using ``-p``.