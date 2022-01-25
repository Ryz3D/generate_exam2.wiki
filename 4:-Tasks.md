# Tasks

Typically you would put a task such as the one at the end of the previous page in a task file though, for reference have a look at examples/tasks/coil1_en.xml and include them by defining a TASK_FILES variable in the main file (assuming "taskfile.xml" is next to the main file):

```
TASK_FILES = ["taskfile"]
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

The main difference when copying to a task file is that the environment is only defined in the main file, so you should remove it from your task. Also I recommend to put the LaTeX initialization (\begin and \end) in the main file, so your task can get right to defining text.