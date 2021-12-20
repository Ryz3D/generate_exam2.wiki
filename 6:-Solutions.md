# Solutions

As shown [here](/Ryz3D/generate_exam2/wiki/3:-Writing-a-basic-template), you can use the default ``sol`` formatter to show solutions on how to calculate a specific variable. As you might have noticed the program typically outputs two files, which are supposed to be a task file without solutions and also one with solutions. To include this functionality there is a variable called "SHOW_SOL", which you can very neatly combine with jinja if-statements:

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