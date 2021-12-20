# Subtasks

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
