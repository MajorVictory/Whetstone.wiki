# 🚲 How Things Work 🚲

## ⚽️ Specificity
Whetstone themes work because of CSS's specificity rules. Your theme files are loaded last in order to allow simpler overrides of existing styles and less need for using `!important` for every value.

Whetstone does this by manually removing and re-adding style declarations for every registered theme.
The following order is used for all stylesheets:
1. Styles listed in `module.json` in the `styles` entry in the order they are defined.
2. Styles listed in the `styles` entry when registering in the order they are defined.
3. Applicable styles listed in the `substyles` entry when registering in the order they are defined.

## 🏐 CSS Variables
Whetstone relies on css variables to allow configuration at run-time. You can optionally register these variables with Whetstone to allow users to change their values.

For best compatibility, you should define the default values for your CSS variables in the `:root` selector. Whetstone writes custom values to the `body` tag. If you want to use a specific `#moduleid` selector, you will need to then create a stylesheet that can override it.

CSS variables should follow the naming convention of `--<moduleid>-<variablename>` to help prevent conflicts of styles between modules.

## 🎱 Substyles
Whetstone allows for adding or removing of module or system-specific styles via substyles. Each substyle can be associated with a system and version or can be enabled/disabled manually by the user.

### 🥎 System-specific Substyles
These will only load if the user enables them *and* the current system and/or version match. You can do this by specifying `system` and `version` in the substyle's entry. If `version` is specified, the system's version must match or exceed the one listed.

### 🏓 Non-specific Substyles 
These must be enabled or disabled by the user and do not have any requirements. You *must* leave `system` and `version` blank for this type of substyle. These can be used for optional style changes like bigger fonts, smaller buttons, a different mapping of colors, or even support for specific modules.