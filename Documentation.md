# XML Tags

| Name | Base | Task | Subtask |
| ---- | ---- | ---- | ------- |
| env | * | | |
| settings | * | * | |
| variables | * | * | |
| latex | * | * | * |
| latexfile | * | * | * |
| subtask | | * | |
| points | | | * |

# Settings

_Note: Settings are always of type string_

## Set
In environment, settings tag (base or task file) or not at all to use default settings.

## Get
In environment via ``environments._envhelper.settings``

***

| Name | Parsed | Default | Description |
| ---- | ------ | ------- | ----------- |
| precision | Int | 4 | Number of decimal places when using ftos |
| decimal_separator | | . | Decimal separator used by ftos |
| task_join | | \n | String placed after every generated task (at the end too!) |
| subtask_join | | \n | String placed after every subtask (at the end too!) |
| e_max | Int | 2 | Highest exponent without scientific notation |
| e_min | Int | -2 | Lowest exponent without scientific notation |
| short_name_format | | A{} | Is formatted with the task number (starts at 1) and used if no SHORT_NAME is set in task |

# **Base variables**

## Set
In base ``<variables>``

## Get
In template (base, task or subtask) or in environment via ``environments._envhelper.vars``

***

| Name | Type | Description |
| ---- | ---- | ----------- |
| TASK_FILES | String list | List of file paths (relative to base file) to include as tasks |

# Base template

_Note: These values are inherited in tasks and subtasks_

## Get
In template (base, task or subtask)

***

| Name | Description |
| ---- | ----------- |
| TASKS | Generated data of all included tasks |
| POINTSUM_TOTAL | Total sum of points defined in all subtasks |
| POINT_ARRAY* | List of POINTSUM_TASK for every task |
| SHORT_NAME_ARRAY* | List of SHORT_NAME or formatted short_name_format (from settings) for every task |
| SHOW_SOL | True if generating a solution, use with [Jinja "if"](https://jinja.palletsprojects.com/en/3.0.x/templates/#if) |

\* = These values are lists, you will probably want to pass them to a formatter

# Task template

_Note: These values are inherited in subtasks_

## Get
In template (task or subtask)

***

| Name | Description |
| ---- | ----------- |
| SUBTASKS | Generated data of all defined subtasks |
| POINTSUM_TASK | Total sum of points defined in subtasks |
| POINT_ARRAY_TASK* | List of points for every subtask |
| TASK_N | Task number (starts at 1) |

\* = These values are lists, you will most likely want to pass them to a formatter

# Subtask template

## Get
In subtask template

| Name | Description |
| ---- | ----------- |
| POINTS | Points value for this subtask |
| SUBTASK_N | Subtask number (starts at 1) |