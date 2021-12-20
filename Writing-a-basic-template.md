# Writing a template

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
