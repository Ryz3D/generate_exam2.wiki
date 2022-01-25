# Creating an environment

_Note: This is an advanced tutorial, you should have decent knowledge of Python coding_

If you want to create your own environment, simply create a new .py file in the environments folder and copy the following blank template:

```py
import environments._envhelper
from environments._envhelper import ftos, symbol_to_tex

def gen_env():
    return {
        # settings overrideable by files
        "settings": {
        },

        # functions used in variable definition
        "context": {
        },

        # formatters used in latex
        "formatters": {
        }
    }
```

Here is an example environment with some content:

```py
import environments._envhelper
from environments._envhelper import ftos, symbol_to_tex

def gen_env():
    return {
        # settings overrideable by files
        "settings": {
            "precision": "2",
            "decimal_separator": ".",
            "task_join": "\\n",
            "subtask_join": "\\n",
            "e_max": "10",
            "e_min": "-10",
        },

        # functions used in variable definition
        "context": {
            "log10": lambda f: math.log10(f)
        },

        # formatters used in latex
        "formatters": {
            "test":    lambda: "Teeeeeest",
            "multi":   lambda f: ftos(f * 5),
            "unit":    lambda x, v, f: ftos(f * v.value) + environments._envhelper.settings[x + "_str"],
        }
    }
```

The important method to define is ``gen_env``, which, as the name suggests, generates the environment. This returned environment consists of three pieces:
- ``settings``: Default settings for files using this environment
- ``context``: Functions available when calculating variables
- ``formatters``: Functions available in LaTeX code, typically formats a varible

``settings`` should be self-explanatory, but the other two are the important ones anyway:

## ``context``

The context is available when the script calculates variables defined in any part of the template (main or task). Thus you can write helper functions like ``log10`` if you need them in your calculations. An important use case is randomizing variables, the ``rand`` function from exam.py is handy to have in your environment if you are using variables. Note that instead of writing a ``log10`` helper function, you can indeed define variables like this:

```
<variables>
import math
x = math.log10(5)
</variables>
```

## ``formatters``

Now we get to the most important part. Formatters are available to call from your LaTeX template and they return a string to insert whereever they were called, like this:

```py
"test": lambda: "Teeeeeest"
```

```
<latex>
{{ test() }}
</latex>
```

Which will simply insert the string returned by the ``test`` formatter into the LaTeX code. Constants would usually be defined as variables, but formatters without parameters can still be useful, since you can access all important data from the environment. For example, here's a formatter that outputs just the currently set decimal separator:

```py
"sep": lambda: environments._envhelper.settings["decimal_separator"]
```

## Accessing settings and variables

As you can see above, you need to access the settings through ``environments._envhelper``. You can also use ``environments._envhelper.vars`` to access the currently defined variables. The dict associates the string name of the variable with a Variable object.

## Variable Formatters

The usual structure of a formatter is a Variable Formatter: It takes a variable name as the only parameter and outputs a string representation of the given variable. It may include formulas, conversions, units, etc.

In template files a Variable Formatter is short and easy to use, such as the default ``sol`` formatter from exam.py:

```
${{ sol("L") }}$H
```

![render](https://i.imgur.com/2O7cpwx.png)

If a string is passed as the first parameter, generate_exam tries to find the according variable first. If it is successful, the formatter is called with the name of the variable as the first parameter, the Variable object as the second and any other parameters from LaTeX after that. Thus a Variable Formatter with extra parameters is possible (for example the ``unit`` formatter at the start of this page).

If a variable with the given name could not be found, the script outputs a warning and passes the parameters through to the formatter. This is also the case if the first parameter is not a string, but no warning is shown (for example ``multi`` formatter from the start).

## The Variable object

A Variable object is passed as a parameter to a Variable Formatter or found in the vars dict. It contains only the value of a specific variable, but in two ways:
- value [float] Just the numeric value of this variable
- expression [string] The expression executed, is equal to the definition in the template

## Finally writing a useful formatter

Let's analyze the following example:

```py
"unit": lambda x, v, f: ftos(f * v.value) + environments._envhelper.settings[x + "_str"]
```

```
The circumference of the earth is {{ unit("l", 40075000) }}.
```

This is a Variable Formatter (I typically name the parameters x and v in that case), and the specified variable is supposed to be a factor by which to multiply the float parameter:

```py
ftos(f * v.value)
```

The result also gets converted to a string by the helper function ftos.

Then the formatter also accesses the settings, where we need to specify a string to represent our unit:

```py
 + environments._envhelper.settings[x + "_str"]
```

Thus our final setup looks like this:
```
<settings>
l_str = "m"
</settings>

<variables>
l = 1.0
</variables>

<latex>
The circumference of the earth is {{ unit("l", 40075000) }}.
</latex>
```

![render](https://i.imgur.com/roUQ7zB.png)

And as you might have figured out, we can now linearly scale every length with the "l" variable in order to switch units, then we just put the new unit into the settings and every length we mention is converted into a new unit:

```
l_str = "km"
l = 10 ** -3
```

![render](https://i.imgur.com/YAkrSv9.png)

```
l_str = " cows"
l = 0.40816
```

![render](https://i.imgur.com/0MU0kvJ.png)

I'd like to add though, the possibilities of formatters are endless. You can calculate anything that's possible within Python, even using other dependencies. If you want to output it in a more complex form than plain text, remember that the result is LaTeX, so you can use the entire LaTeX functionality in order to display your data.