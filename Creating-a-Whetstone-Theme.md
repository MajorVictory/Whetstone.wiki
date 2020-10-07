# 🚧 Creating a Whetstone Theme 🚧

## 🌭 Registering
I did what I could to make registering a theme a painless and non-intrusive process so that module authors can add support without breaking their own modules.
To register a theme, you only need to listen for the `WhetstoneReady` hook. You can then use the API Whetstone provides to register your theme via `game.Whetstone.themes.register(<ModuleID>, <ThemeData>)`

Here is the bare minimum needed to register a basic theme with Whetstone.
```js
Hooks.once('WhetstoneReady', () => {
	console.log('Whetstone | Ready');

	game.Whetstone.themes.register('Whetstone', {
		id: 'OceanBlues',
		name: 'OceanBlues',
		title: 'Ocean Blues',
		description: 'An example Style for Whetstone with variable colors',
		version: '1.0.0',
		img: 'modules/Whetstone/images/Whetstone-thumb.png',
		preview: 'modules/Whetstone/images/OceanBlues-preview.png',
		authors: [{ 
			name: 'MajorVictory',
			contact: 'Github',
			url: 'https://github.com/MajorVictory'
		}],
		styles: [],
		substyles: {},
		variables: [],
		presets: {},
		colorTheme: '',
		colorThemes: [],
		dialog: '',
		config: '',
		dependencies: {},
		systems: {},
		compatible: {},
		conflicts: {}
	});

	game.Whetstone.settings.registerMenu('OceanBlues', 'OceanBlues', {
		name: game.i18n.localize('WHETSTONE.Config'),
		label: game.i18n.localize('WHETSTONE.ConfigTitle'),
		hint: game.i18n.localize('WHETSTONE.ConfigHint'),
		icon: 'fas fa-paint-brush',
		restricted: false
	});
});
```


## 🥧 Core Styles: `styles`
Core styles are always loaded first and have no requirements other than having the whole theme be enabled.

This should be a simple array with a list of stylesheets to load:
```js
styles: ['modules/Whetstone/styles/OceanBlues.css'],
```

## 🥞 Substyles: `substyles`
Substyles can be enabled automatically or manually. All substyles can be manually enabled or disabled by the user at any time.

* Automatic substyles rely only on `system` and `version` keys being specified and can still be disabled by the user.
* Manual substyles *must* leave `system` and `version` empty and rely on the user to enable/disable them.

### 🍪 Automatic Substyles
This substyle will only load if the current system is `dnd5e` and its version is `0.96` or above:
```js
substyles: {
	'OceanBlues-Hotbar-dnd5e': {
		name: 'OceanBlues-Hotbar-dnd5e',
		title: 'OCEANBLUES.SubstyleHotbar',
		hint: 'OCEANBLUES.SubstyleHotbarHint',
		active: true,
		system: 'dnd5e',
		version: '0.96',
		styles: [
			'modules/Whetstone/styles/OceanBlues-Hotbar-dnd5e.css'
		]
	}
}
```
If the `version` key is removed, the substyle will load on *any* version of the system.

You *must* at minimum specify the `system` key or the substyle will not load automatically.

### 🥃 Manual Substyles
This substyle is disabled by default and can be turned on by the user. It will never automatically load.
```js
substyles: {
	'OceanBlues-SceneButtonsSmaller': {
		name: 'OceanBlues-SceneButtonsSmaller',
		title: 'OCEANBLUES.SubstyleSceneButtonsSmaller',
		hint: 'OCEANBLUES.SubstyleSceneButtonsSmallerHint',
		active: false,
		styles: [
			'modules/Whetstone/styles/OceanBlues-SceneButtonsSmaller.css'
		]
	}
}
```

## 🥦 Variables: `variables`
You can specify CSS variables that can be configured by the user. The options here reflect the options you can use in the default [ClientSettings](https://foundryvtt.com/api/ClientSettings.html) api provided by Foundry with a few key differences.

* The `name` key *must* match exactly the name of the CSS variable to be overwritten.
* [Optional] Use the `title` key to provide a UI display name.
* You haves access to three new control types: `'color'`, `'shades'`, and `'imaage'`
* [Optional] Select type entries can use the `presets` key to specify the name of a list of key/value pairs. (defined in the `presets` key below)

### 🍇 Variable type: `'color'`
The simplest type of variable is a CSS color.
```js
variables: [{
	name: '--OceanBlues-text-selection-color',
	title: 'OCEANBLUES.OceanBlues-text-selection-color', // localization entry
	hint: 'OCEANBLUES.OceanBlues-text-selection-colorHint', // localization entry
	default: '#9eb4d3ff', type: 'color', presets: 'oceanblues'
}, {
	name: '--OceanBlues-border-color',
	title: 'OCEANBLUES.OceanBlues-border-color',
	hint: 'OCEANBLUES.OceanBlues-border-colorHint',
	default: '#293241ff', type: 'color', presets: 'oceanblues'
}]
```
produces:
![](https://raw.githubusercontent.com/wiki/MajorVictory/Whetstone/images/variables-basic-color.png)

### 🍓 Variable type: `'shades'`
This type will produce extra variants of the color selected and will write multiple variables.
```js
variables: [{
	name: '--OceanBlues-bg-color',
	title: 'OCEANBLUES.OceanBlues-bg-color', // localization entry
	hint: 'OCEANBLUES.OceanBlues-bg-colorHint', // localization entry
	default: '#3e5c86e6', type: 'shades', presets: 'oceanblues'
}]
```
Using this control type will write the following variables:
```css
--OceanBlues-bg-color /* the original color selected */
--OceanBlues-bg-color-contrast /* either black or white, should be a contrasting color */
--OceanBlues-bg-color-half /* 50% transparent */
--OceanBlues-bg-color-full /* no transparency - added in v1.1.2 */
--OceanBlues-bg-color-darker /* -10% luminance */
--OceanBlues-bg-color-lighter /* +10% luminance */
```

The following shades types were removed after V1.1.0
```css
--OceanBlues-bg-color-quarter /* 25% transparent */
--OceanBlues-bg-color-threequarter /* 75% transparent */
--OceanBlues-bg-color-shadow /* set to 25% luminance */
--OceanBlues-bg-color-dark /* set to 25% luminance, 50% transparent */
--OceanBlues-bg-color-light /* set to 100% saturation, 50% luminance */
```

### 🍒 Variable type: `'image'`
This control type allows the user to select an image with the built-in filepicker

```js
variables: [{
	name: '--OceanBlues-bg-image-window',
	title: 'OCEANBLUES.OceanBlues-bg-image-window',
	hint: 'OCEANBLUES.OceanBlues-bg-image-windowHint',
	default: 'ui/denim075.png',
	type: 'image'
}]
```

**NOTE:** Currently it is not advisable to use an image url in a variable as is causes a network request for the image *every time* the element using it is redrawn. This means that things like dialogs and sheets with a background image set via a css var will request the image again for every single time the window is drawn in a new position causing visual flickering and possible hundreds of network requests.

Version 1.1.2 of the OceanBlues theme shows an alternate method to write css to the document when needed but this will be streamlined in further releases.

### 🥐 Presets: `presets`
Presets for the `'color'` and `'shades'` variable types can be specified here. 
Presets can only be used on control types that use the `'choices'` key.
Each key is the name of the preset and each value should be an object containing key/values pairs of values and names respectively.
```js
presets: {
	oceanblues: {
		'#3e5c86e6': 'East Bay',
		'#c6dceaff': 'Periwinkle Gray',
		'#8dbbdcff': 'Morning Glory',
		'#72b9d5ff': 'Downy',
		'#9eb4d3ff': 'Rock Blue',
		'#0c5f76ff': 'Atoll',
		'#ee6c4dff': 'Burnt Sienna',
		'#293241ff': 'Ebony Clay'
	}
}
```

### 🍖 Color Themes: `colorTheme` and `colorThemes`
Color themes are preset values for an entire theme. You can specify values for any theme registered CSS variables, whether in your own style or in other styles (see note).

![](https://raw.githubusercontent.com/wiki/MajorVictory/Whetstone/images/import-export.png)

`colorTheme` specifies the id of the default color theme for this style.

`colorThemes` is an array of objects containing an `id`, `name`, `presets` (optional), and `values` keys. The `values` key should be an object containing key:value pairs of variable names and values.

**NOTE**: You can specify variables that do not exist in the current theme, but only those present will be assigned. This allows an exported color theme to have values for more than one theme.
```js
colorTheme: 'oceanblues',
colorThemes: [{
	id: 'oceanblues',
	name: 'OCEANBLUES.ColorThemeDefault',
	presets: 'oceanblues',
	values: {
		'--OceanBlues-bg-color': '#3e5c86e6',
		'--OceanBlues-bg-window-blendmode': 'luminosity',
		'--OceanBlues-bg-sheet-blendmode': 'color-burn',
		'--OceanBlues-text-light-color': '#c6dceaff',
		'--OceanBlues-text-dark-color': '#8dbbdcff',
		'--OceanBlues-text-highlight-color': '#72b9d5ff',
		'--OceanBlues-text-selection-color': '#9eb4d3ff',
		'--OceanBlues-fg-color': '#0c5f76ff',
		'--OceanBlues-highlight-color': '#ee6c4dff',
		'--OceanBlues-border-color': '#293241ff'
	}
}]
```

### 🍒 Variable Template: `'template'`
The template entry can be used to format the value of the variable just before it is written to the page.

```js
variables: [{
	name: '--OceanBlues-border-style',
	title: 'OCEANBLUES.OceanBlues-border-style',
	hint: 'OCEANBLUES.OceanBlues-border-styleHint',
	default: 'solid',
	type: String,
	template: (settingData, variableName, newValue) => {
		return `2px ${newValue} var(--OceanBlues-border-color)`;
	}
}]
```

## 🍗 Dependency and Compatibility
You can use the following keys to indicate to the user what types of systems your theme is designed for.
**NOTE**: These *are not* enforced and only show tags in the theme browser dialogue.
* `'systems'`
* `'dependencies'`
* `'compatible'`
* `'conflicts'`

Each key is an object with key/value pairs of name and version respectively
```js
systems: {
    'core': '0.6.6',
    'dnd5e': '0.96',
    'worldbuilding': '0.36',
    'pf2e': '1.10.10.1973'
},
dependencies: {
    'RetroUI-Core': ''
},
compatible: {
    'alt5e': '1.3.4',
    'tidy5e-sheet': '0.2.21',
    'furnace':'',
    'dice-calculator': ''
},
conflicts: {
    'darksheet': '',
    'dnd-ui': ''
}
```


## 🎂 Dialog
The last step is to tell Whetstone that you want to use the default config dialogue.

This is similar to the [ClientSettings -> registerMenu](https://foundryvtt.com/api/ClientSettings.html#registerMenu) method except that you register under `game.Whetstone.settings.registerMenu`

Normally you must specify the `type` key and provide your own `FormApplication` extended class, but with Whetstone a default configuration dialog is provided that mirrors the capabilites of Foundry's module configuration dialog. Variables, Settings, and Substyles your theme registers can be configured from the provided dialog automatically. To use the Whetstone default config dialog simply omit the `type` tag or set it to an empty value (`''`).

```js
game.Whetstone.settings.registerMenu('OceanBlues', 'OceanBlues', {
	name: game.i18n.localize('WHETSTONE.Config'),
	label: game.i18n.localize('WHETSTONE.ConfigTitle'),
	hint: game.i18n.localize('WHETSTONE.ConfigHint'),
	icon: 'fas fa-paint-brush',
	restricted: false
});
```

![](https://raw.githubusercontent.com/wiki/MajorVictory/Whetstone/images/config-dialog.png)


# 🍕 Putting it all Together
Using all the information above, an example theme called 'OceanBlues' is provided with Whetstone. This theme isn't perfect but is designed to showcase some features of Whetstone out of the box.

This is how that theme is defined:
```js
Hooks.once('WhetstoneReady', () => {

	// register example theme: OceanBlues
	game.Whetstone.themes.register('Whetstone', {
		id: 'OceanBlues',
		name: 'OceanBlues',
		title: 'Ocean Blues',
		description: 'An example Style for Whetstone with variable colors',
		version: '1.1.0',
		authors: [{
			name: 'MajorVictory',
			contact: 'Github',
			url: 'https://github.com/MajorVictory'
		}],
		styles: ['modules/Whetstone/styles/OceanBlues.css'],
		substyles: {
			'OceanBlues-Hotbar': {
				name: 'OceanBlues-Hotbar',
				title: 'OCEANBLUES.SubstyleHotbar',
				hint: 'OCEANBLUES.SubstyleHotbarHint',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-Hotbar.css']
			},
			'OceanBlues-Toolbar': {
				name: 'OceanBlues-Toolbar',
				title: 'OCEANBLUES.SubstyleToolbar',
				hint: 'OCEANBLUES.SubstyleToolbarHint',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-Toolbar.css']
			},
			'OceanBlues-SceneButtons': {
				name: 'OceanBlues-SceneButtons',
				title: 'OCEANBLUES.SubstyleSceneButtons',
				hint: 'OCEANBLUES.SubstyleSceneButtonsHint',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-SceneButtons.css']
			},
			'OceanBlues-Chat': {
				name: 'OceanBlues-Chat',
				title: 'OCEANBLUES.SubstyleChat',
				hint: 'OCEANBLUES.SubstyleChatHint',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-Chat.css']
			},
			'OceanBlues-CompactSidebar': {
				name: 'OceanBlues-CompactSidebar',
				title: 'OCEANBLUES.SubstyleCompactSidebar',
				hint: 'OCEANBLUES.SubstyleCompactSidebarHint',
				active: false,
				styles: ['modules/Whetstone/styles/OceanBlues-CompactSidebar.css']
			},
			'OceanBlues-SceneButtonsSmaller': {
				name: 'OceanBlues-SceneButtonsSmaller',
				title: 'OCEANBLUES.SubstyleSceneButtonsSmaller',
				hint: 'OCEANBLUES.SubstyleSceneButtonsSmallerHint',
				active: false,
				styles: ['modules/Whetstone/styles/OceanBlues-SceneButtonsSmaller.css']
			},
			'OceanBlues-PF2e-CRBStyle': {
				name: 'OceanBlues-PF2e-CRBStyle',
				title: 'OCEANBLUES.SubstylePF2eCRBStyle',
				hint: 'OCEANBLUES.SubstylePF2eCRBStyleHint',
				system: 'pf2e',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-PF2e-CRBStyle.css']
			},
			'OceanBlues-PF2e-SheetColors': {
				name: 'OceanBlues-PF2e-SheetColors',
				title: 'OCEANBLUES.SubstylePF2eSheetColors',
				hint: 'OCEANBLUES.SubstylePF2eSheetColorsHint',
				system: 'pf2e',
				active: true,
				styles: ['modules/Whetstone/styles/OceanBlues-PF2e-SheetColors.css']
			}
		},
		variables: [
			{
				name: '--OceanBlues-bg-color',
				title: 'OCEANBLUES.OceanBlues-bg-color',
				hint: 'OCEANBLUES.OceanBlues-bg-colorHint',
				default: '#3e5c86e6',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-bg-window-blendmode',
				title: 'OCEANBLUES.OceanBlues-bg-window-blendmode',
				hint: 'OCEANBLUES.OceanBlues-bg-window-blendmodeHint',
				default: 'luminosity',
				type: String,
				presets: 'blendmodes'
			},
			{
				name: '--OceanBlues-bg-sheet-blendmode',
				title: 'OCEANBLUES.OceanBlues-bg-sheet-blendmode',
				hint: 'OCEANBLUES.OceanBlues-bg-sheet-blendmodeHint',
				default: 'color-burn',
				type: String,
				presets: 'blendmodes'
			},
			{
				name: '--OceanBlues-text-light-color',
				title: 'OCEANBLUES.OceanBlues-text-light-color',
				hint: 'OCEANBLUES.OceanBlues-text-light-colorHint',
				default: '#c6dceaff',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-text-dark-color',
				title: 'OCEANBLUES.OceanBlues-text-dark-color',
				hint: 'OCEANBLUES.OceanBlues-text-dark-colorHint',
				default: '#8dbbdcff',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-text-highlight-color',
				title: 'OCEANBLUES.OceanBlues-text-highlight-color',
				hint: 'OCEANBLUES.OceanBlues-text-highlight-colorHint',
				default: '#72b9d5ff',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-text-selection-color',
				title: 'OCEANBLUES.OceanBlues-text-selection-color',
				hint: 'OCEANBLUES.OceanBlues-text-selection-colorHint',
				default: '#9eb4d3ff',
				type: 'color',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-fg-color',
				title: 'OCEANBLUES.OceanBlues-fg-color',
				hint: 'OCEANBLUES.OceanBlues-fg-colorHint',
				default: '#0c5f76ff',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-highlight-color',
				title: 'OCEANBLUES.OceanBlues-highlight-color',
				hint: 'OCEANBLUES.OceanBlues-highlight-colorHint',
				default: '#ee6c4dff',
				type: 'shades',
				presets: 'oceanblues'
			},
			{
				name: '--OceanBlues-border-color',
				title: 'OCEANBLUES.OceanBlues-border-color',
				hint: 'OCEANBLUES.OceanBlues-border-colorHint',
				default: '#293241ff',
				type: 'color',
				presets: 'oceanblues'
			}
		],

		presets: {
			oceanblues: {
				'#3e5c86e6': 'East Bay',
				'#c6dceaff': 'Periwinkle Gray',
				'#8dbbdcff': 'Morning Glory',
				'#72b9d5ff': 'Downy',
				'#9eb4d3ff': 'Rock Blue',
				'#0c5f76ff': 'Atoll',
				'#ee6c4dff': 'Burnt Sienna',
				'#293241ff': 'Ebony Clay'
			},
			earthygreen: {
				'#55744bd2': 'Dingley',
				'#ecf0bdff': 'Mint Julep',
				'#d5bb99ff': 'Cameo',
				'#9ed286ff': 'Feijoa',
				'#a26f35ff': 'Copper',
				'#2f271aff': 'Zeus',
				'#6b501dff': 'West Coast',
				'#512800ff': 'Indian Tan'
			},
			hackerspace: {
				'#032202ff': 'English Holly',
				'#1caa29ff': 'Forest Green',
				'#00b700ff': 'Green',
				'#2dff2dff': 'Harlequin',
				'#1d2bcfff': 'Persian Blue',
				'#0f3d01ff': 'Deep Fir',
				'#008020ff': 'Fun Green',
				'#62ff62ff': 'Electric Green'
			},
			lavender_fields: {
				'#412e5280': 'Martinique',
				'#f5e0e6ff': 'Vanilla Ice',
				'#60006aff': 'Ripe Plum',
				'#fbc4dbff': 'Cupid',
				'#fef2ffff': 'White Pointer',
				'#b39dd0ff': 'East Side',
				'#8338d6ff': 'Purple Heart',
				'#4d114dff': 'Loulou'
			},
			blendmodes: {
				'normal': 'Normal',
				'multiply': 'Multiply',
				'screen': 'Screen',
				'overlay': 'Overlay',
				'darken': 'Darken',
				'lighten': 'Lighten',
				'color-dodge': 'Color Dodge',
				'color-burn': 'Color Burn',
				'hard-light': 'Hard Light',
				'soft-light': 'Soft Light',
				'difference': 'Difference',
				'exclusion': 'Exclusion',
				'hue': 'Hue',
				'saturation': 'Saturation',
				'color': 'Color',
				'luminosity': 'Luminosity',
				'initial': 'Initial',
				'inherit': 'Inherit',
				'unset': 'Unset'
			}
		},
		colorTheme: 'oceanblues',
		colorThemes: [
			{
				id: 'oceanblues',
				name: 'OCEANBLUES.ColorThemeDefault',
				presets: 'oceanblues',
				values: {
					'--OceanBlues-bg-color': '#3e5c86e6',
					'--OceanBlues-bg-window-blendmode': 'luminosity',
					'--OceanBlues-bg-sheet-blendmode': 'color-burn',
					'--OceanBlues-text-light-color': '#c6dceaff',
					'--OceanBlues-text-dark-color': '#8dbbdcff',
					'--OceanBlues-text-highlight-color': '#72b9d5ff',
					'--OceanBlues-text-selection-color': '#9eb4d3ff',
					'--OceanBlues-fg-color': '#0c5f76ff',
					'--OceanBlues-highlight-color': '#ee6c4dff',
					'--OceanBlues-border-color': '#293241ff'
				}
			},
			{
				id: 'earthygreen',
				name: 'OCEANBLUES.ColorThemeGreen',
				presets: 'earthygreen',
				values: {
					'--OceanBlues-bg-color': '#55744bd2',
					'--OceanBlues-bg-window-blendmode': 'luminosity',
					'--OceanBlues-bg-sheet-blendmode': 'color-burn',
					'--OceanBlues-text-light-color': '#ecf0bdff',
					'--OceanBlues-text-dark-color': '#d5bb99ff',
					'--OceanBlues-text-highlight-color': '#9ed286ff',
					'--OceanBlues-text-selection-color': '#a26f35ff',
					'--OceanBlues-fg-color': '#2f271aff',
					'--OceanBlues-highlight-color': '#6b501dff',
					'--OceanBlues-border-color': '#512800ff'
				}
			},
			{
				id: 'hackerspace',
				name: 'OCEANBLUES.ColorThemeHacker',
				presets: 'hackerspace',
				values: {
					'--OceanBlues-bg-color': '#032202ff',
					'--OceanBlues-bg-window-blendmode': 'darken',
					'--OceanBlues-bg-sheet-blendmode': 'multiply',
					'--OceanBlues-text-light-color': '#1caa29ff',
					'--OceanBlues-text-dark-color': '#00b700ff',
					'--OceanBlues-text-highlight-color': '#2dff2dff',
					'--OceanBlues-text-selection-color': '#1d2bcfff',
					'--OceanBlues-fg-color': '#0f3d01ff',
					'--OceanBlues-highlight-color': '#008020ff',
					'--OceanBlues-border-color': '#62ff62ff'
				}
			},
			{
				id: 'lavender_fields',
				name: 'OCEANBLUES.ColorThemePurple',
				presets: 'lavender_fields',
				values: {
					'--OceanBlues-bg-color': '#412e5280',
					'--OceanBlues-bg-window-blendmode': 'luminosity',
					'--OceanBlues-bg-sheet-blendmode': 'color-burn',
					'--OceanBlues-text-light-color': '#f5e0e6ff',
					'--OceanBlues-text-dark-color': '#60006aff',
					'--OceanBlues-text-highlight-color': '#fbc4dbff',
					'--OceanBlues-text-selection-color': '#fef2ffff',
					'--OceanBlues-fg-color': '#b39dd0ff',
					'--OceanBlues-highlight-color': '#8338d6ff',
					'--OceanBlues-border-color': '#4d114dff'
				}
			}
		],
		dialog: '',
		config: '',
		img: 'modules/Whetstone/images/Whetstone-thumb.png',
		preview: 'modules/Whetstone/images/OceanBlues-preview.jpg',
		dependencies: {},
		systems: {core: '0.6.6'},
		compatible: {},
		conflicts: {}
	});

	// Register that this theme has a menu.
	// 'type' is left intentionally empty since
	// WhetstoneThemeConfigDialog will be provided by Whetstone core
	game.Whetstone.settings.registerMenu('OceanBlues', 'OceanBlues', {
		name: game.i18n.localize('WHETSTONE.Config'),
		label: game.i18n.localize('WHETSTONE.ConfigTitle'),
		hint: game.i18n.localize('WHETSTONE.ConfigHint'),
		icon: 'fas fa-paint-brush',
		restricted: false
	});
});
```
