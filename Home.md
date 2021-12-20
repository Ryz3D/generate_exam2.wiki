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

## PDF generation

If you have pdflatex installed (which is highly recommended), you're able to automatically convert the .tex code into .pdf files.

To check if it's installed successfully execute this in your terminal:

``pdflatex --version``

To install it I'd personally recommend [MiKTeX](https://miktex.org/download), but most LaTeX installations should work.

## The Scripts

The main script generate_exam.py is a tool for creating a Python interface in LaTeX, so in almost all cases you should be able to work with this given interface instead of modifying the main script. The interface is structured like this:

![structure](https://i.imgur.com/QC3xAPt.png)

The exam.py and article.py files are called **environments**. They provide the Python or "coding" side of the interface. Typically you just create (or choose) an environment that fits the document you're writing. The .xml files on the first level are **templates**, these are the files you will be editing the most aswell as the ones on the second level: **task** files.

## Writing a template

If we use the environment exam.py we can use functions that help us include mathematical values into our document. For example we can define some simple variables (which is independent of the environment, variables are always possible):

```
r = 0.2
A = pi * r ** 2
```

And then insert them into our LaTeX code like this:

```
A circle of the radius {{ r }}m has an area of {{ geg("A") }}m$^2$.
```

You can either simply insert them (which becomes more useful than you might think) or use so called "formatters", in this case ``geg`` (short for the german "gegeben" -> given). This specific formatter is set up to insert the variable more scientifically, in this format: $A=0.1257$ which looks like when rendered:

![latex preview](https://i.imgur.com/8UoUSTd.png)

The unit is not managed though, it needs to be added manually, as I did in the sample code above.

It gets interesting when we use some more complex formatters like ``sol``:

```
Task: Given a circle of radius {{ geg("r") }}m, calculate the area {{ ges("A") }} in m$^2$.

Solution: {{ sol("A") }}m$^2$
```

![render](https://i.imgur.com/cwCCLsd.png)

And you can see, after listing the variables there are no more manual calculations needed. Also you can easily change any values, even programmatically:

```
r = rand(0.1, 1, 0.1) # min: 0.1, max: 1, step: 0.1
```

![render](https://i.imgur.com/aiWbBur.png)