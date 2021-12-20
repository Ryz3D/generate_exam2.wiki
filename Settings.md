# Settings

The settings are overrideable at multiple points:
1. The least important is the environment, it defines a default_settings object
2. The more important one is the main template file, you can add a <settings> tag
3. The most important is the task file, the <settings> tag has the same format

If the environment(s) don't define any default_settings, there are default default settings being used, nothing should break.

If there are multiple environments, the settings are updated from top to bottom. Meaning the bottom <env> tag has priority.

The following settings are available:

- precision (default 4): Sets decimal precision of ftos
- decimal_separator (default "."): Sets decimal separator of ftos
- task_join (default \n): Inserted after every task
- subtask_join (default \n): Inserted after every subtask
- e_max (default 2): The highest exponent after which scientific notation is used
- e_min (default -2): The lowest exponent using normal notation