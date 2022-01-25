# Settings

Settings are overrideable at multiple points:
1. The least important is the environment, it defines a default_settings object
2. The more important one is the main template file, you can add a <settings> tag
3. The most important is the task file, the <settings> tag has the same format

If the environment(s) don't define any default_settings, there are default default settings being used, nothing should break.

If there are multiple environments, the settings are updated from top to bottom. Meaning the bottom <env> tag has priority.

All available settings are listed in the [[ Documentation ]].