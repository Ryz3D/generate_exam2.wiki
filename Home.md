## Installation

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

To install it I'd personally recommend getting [MiKTeX](https://miktex.org/download), but most LaTeX installations should work.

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

Solution: ${{ sol("A") }}$m$^2$
```

![render](https://i.imgur.com/cwCCLsd.png)

And you can see, after listing the variables there are no more manual calculations needed. Also you can easily change any values, even programmatically:

```
r = rand(0.1, 1, 0.1) # min: 0.1, max: 1, step: 0.1
```

![render](https://i.imgur.com/aiWbBur.png)

A template is written in .xml so you need to split all of this up into some tags, but it's rather simple:

```
<xml>
<env>
exam
</env>

<variables>
r = rand(0.1, 1, 0.1) # min: 0.1, max: 1, step: 0.1
pi = 3.141592653
A = pi * r ** 2
</variables>

<latex>
\documentclass{article}
\begin{document}

Task: Given a circle of radius {{ geg("r") }}m, calculate the area {{ ges("A") }} in m$^2$.

Solution: ${{ sol("A") }}$m$^2$

\end{document}
</latex>
</xml>
```

And this should be a valid template to pass to the tool.

## Tasks

Typically you would put such tasks in a task file though, for reference have a look at examples/tasks/coil1_en.xml and include them by defining a task variable in the main file (assuming "taskfile.xml" is next to the main file):

```
tasks = ["taskfile"]
```

and you need to provide a place where to put the tasks in the latex code:

```
<latex>
\documentclass{article}
\begin{document}

{{ TASKS }}

\end{document}
</latex>
```

The only difference when copying to a task file is that the environment is only defined in the main file, so you should remove it from your task. Also I recommend to put the LaTeX initialization (\begin and \end) in the main file, so your task can get right to defining text.

## Subtasks

The task files are actually split again, but this time not into another file, but instead into another .xml tag:

```
<latex>
{{ SUBTASKS }}
</latex>

<subtask>
<points>3</points>
<latex>
this will be inserted into SUBTASKS!
</latex>
</subtask>
```

As you can see, there is not much a subtask can do except define a LaTeX template. Most calculations should be done outside of the subtasks, so a task defines all the neccessary variables for its subtasks. Variables that are used in multiple tasks (Often constants like pi) should be defined in the main file.

## Points

One thing the subtasks can do though is define points. These will be accessible through the variable POINTS, like this:

```
<subtask>
<points>3</points>
<latex>
I'm worth {{ POINTS }} points!
</latex>
</subtask>
```

These will be summed up so a task can show its total points:

```
<latex>
We are worth {{ POINTS_TASK }} points!

{{ SUBTASKS }}
</latex>
```

And all tasks are summed up too, for usage in the main file:

```
<latex>
\documentclass{article}
\begin{article}

All of these tasks will sum up to: {{ POINTS_TOTAL }} points...

{{ TASKS }}

\end{article}
</latex>
```

## Solutions

As shown above, you can use the default ``sol`` formatter to show solutions on how to calculate a specific variable. As you might have noticed the program typically outputs two files, which are supposed to be a task file without solutions and also one with solutions. To include this functionality there is a variable called "SHOW_SOL", which you can very neatly combine with jinja if-statements:

```
{% if SHOW_SOL %}

${{ sol("R_m") }}\Omega$

{% endif %}
```

And to leave some space instead of the solution, i.e. for a print version, you can simply use an else statement:

```
{% if SHOW_SOL %}

${{ sol("R_m") }}\Omega$

{% else %}

{{ empty * 1 }}

{% endif %}
```

There are dozens of ways to define your space, but I've decided to simply use a variable in my main file (this is actually used like this in example1_en.xml):

```
empty = "\\vspace{\\baselineskip}"
```

This way you can easily tweak the size, color, content, etc. of all of your blank spaces. A neat trick as seen above is to multiply this string with a number. This simply repeats the string, so you can multiply with three in order to get three blank lines.

## Settings

The settings are overrideable at multiple points:
1. The least important is the environment, it defines a default_settings object
2. The more important one is the main template file, you can add a <settings> tag
3. The most important is the task file, the <settings> tag has the same format

