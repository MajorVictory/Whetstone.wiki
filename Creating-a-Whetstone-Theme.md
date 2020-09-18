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
			contact: 'https://github.com/MajorVictory',
			url: 'https://github.com/MajorVictory'
		}],
		styles: [],
		substyles: {},
		variables: [],
		presets: {},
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
* You haves access to two new control types: `'color'` and `'shades'`
* [Optional] Select type entries can use the `presets` key to specify the name of a list of key/value pairs. (defined in the `presets` key below)

### 🍇 Variable type: `'color'`
The simplest type of variable is a CSS color.
```js
variables: [{
	name: '--OceanBlues-bg-color',
	title: 'Background Color',
	hint: 'Used in sheet headers, tinges the background.',
	default: '#3d5a80', type: 'color', presets: 'palette'
}, {
	name: '--OceanBlues-text-light-color',
	title: 'Text Color - Light',
	hint: 'Used for text on dark background.',
	default: '#98c1d9', type: 'color', presets: 'palette'
}]
```
produces:
![](https://raw.githubusercontent.com/wiki/MajorVictory/Whetstone/images/variables-basic-color.png)

### 🍓 Variable type: `'shades'`
This type will produce extra variants of the color selected and will write multiple variables.
```js
variables: [{
	name: '--OceanBlues-bg-color',
	title: 'Background Color',
	hint: 'Used in sheet headers, tinges the background.',
	default: '#3d5a80', type: 'shades', presets: 'palette'
}]
```
Using this control type will write the following variables:
```css
--OceanBlues-bg-color /* the original color selected */
--OceanBlues-bg-color-quarter /* 25% transparent */
--OceanBlues-bg-color-half /* 50% transparent */
--OceanBlues-bg-color-threequarter /* 75% transparent */
--OceanBlues-bg-color-shadow /* set to 25% luminance */
--OceanBlues-bg-color-dark /* set to 25% luminance, 50% transparent */
--OceanBlues-bg-color-light /* set to 100% saturation, 50% luminance */
--OceanBlues-bg-color-darker /* -10% luminance */
--OceanBlues-bg-color-lighter /* +10% luminance */
```

### 🥐 Presets: `presets`
Presets for the `'color'` and `'shades'` can be specified here. 
Presets can only be used on control types use the `'choices'` key.
Each key is the name of the preset and each value should be an object containing key/values pairs of values and names respectively.
```js
presets: {
	palette: {
		'#3d5a80': 'Bdazzled Blue',
		'#98c1d9': 'Pale Cerulean',
		'#102632': 'Charcoal',
		'#72b9d5': 'Dark Sky Blue',
		'#b0c2bd': 'Opal',
		'#e0fbfc': 'Light Cyan',
		'#ee6c4d': 'Burnt Sienna',
		'#293241': 'Gunmetal'
	}
}
```

## 🍗 Dependency and Compatibility
You can use the following keys to indicate to the user what types of systems your theme is designed for.
These *are not* enforced and only show tags in the theme browser dialogue.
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

```js
game.Whetstone.settings.registerMenu('OceanBlues', 'OceanBlues', {
	name: game.i18n.localize('WHETSTONE.Config'),
	label: game.i18n.localize('WHETSTONE.ConfigTitle'),
	hint: game.i18n.localize('WHETSTONE.ConfigHint'),
	icon: 'fas fa-paint-brush',
	restricted: false
});
```

# 🍕 Putting it all Together
Using all the information above, an example theme is provided with Whetstone.
This is how that theme is defined:
```js
Hooks.once('WhetstoneReady', () => {

	game.Whetstone.themes.register('Whetstone', {
		id: 'OceanBlues',
		name: 'OceanBlues',
		title: 'Ocean Blues',
		description: 'An example Style for Whetstone with variable colors',
		version: '1.0.0',
		authors: [
			{ 
				name: 'MajorVictory',
				contact: 'https://github.com/MajorVictory',
				url: 'https://github.com/MajorVictory'
			}
		],
		styles: ['modules/Whetstone/styles/OceanBlues.css'],
		substyles: {
			'OceanBlues-Hotbar-dnd5e': {
				name: 'OceanBlues-Hotbar-dnd5e',
				title: 'OCEANBLUES.SubstyleHotbar',
				hint: 'OCEANBLUES.SubstyleHotbarHint',
				active: true,
				styles: [
					'modules/Whetstone/styles/OceanBlues-Hotbar-dnd5e.css'
				]
			},
            'OceanBlues-Toolbar': {
                name: 'OceanBlues-Toolbar',
                title: 'OCEANBLUES.SubstyleToolbar',
                hint: 'OCEANBLUES.SubstyleToolbarHint',
                active: true,
                styles: [
                    'modules/Whetstone/styles/OceanBlues-Toolbar.css'
                ]
            },
            'OceanBlues-SceneButtons': {
                name: 'OceanBlues-SceneButtons',
                title: 'OCEANBLUES.SubstyleSceneButtons',
                hint: 'OCEANBLUES.SubstyleSceneButtonsHint',
                active: true,
                styles: [
                    'modules/Whetstone/styles/OceanBlues-SceneButtons.css'
                ]
            },
			'OceanBlues-SceneButtonsSmaller': {
				name: 'OceanBlues-SceneButtonsSmaller',
				title: 'OCEANBLUES.SubstyleSceneButtonsSmaller',
				hint: 'OCEANBLUES.SubstyleSceneButtonsSmallerHint',
				active: false,
				styles: [
					'modules/Whetstone/styles/OceanBlues-SceneButtonsSmaller.css'
				]
			}
        },
		variables: [
			{
				name: '--OceanBlues-bg-color',
				title: 'Background Color',
				hint: 'Used in sheet headers, tinges the background.',
				default: '#3d5a80', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-text-light-color',
				title: 'Text Color - Light',
				hint: 'Used for text on dark background.',
				default: '#98c1d9', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-text-dark-color',
				title: 'Text Color - Dark',
				hint: 'Used for text on light backgrounds.',
				default: '#102632', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-text-highlight-color',
				title: 'Text Highlight Color',
				hint: '',
				default: '#72b9d5', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-text-selection-color',
				title: 'Text Selection Color',
				hint: '',
				default: '#b0c2bd', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-fg-color',
				title: 'Foreground Color',
				hint: 'Used for textboxes and input fields',
				default: '#e0fbfc', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-highlight-color',
				title: 'Highlight Color',
				hint: 'Used for highlighter colro when hovering over hyperlinks or interface elements.',
				default: '#ee6c4d', type: 'color', presets: 'palette'
			}, {
				name: '--OceanBlues-border-color',
				title: 'Border Color',
				hint: '',
				default: '#293241', type: 'color', presets: 'palette'
			}
		],
 
		presets: {
			palette: {
				'#3d5a80': 'Bdazzled Blue',
				'#98c1d9': 'Pale Cerulean',
				'#102632': 'Charcoal',
				'#72b9d5': 'Dark Sky Blue',
				'#b0c2bd': 'Opal',
				'#e0fbfc': 'Light Cyan',
				'#ee6c4d': 'Burnt Sienna',
				'#293241': 'Gunmetal'
			}
		},
		dialog: '',
		config: '',
		img: 'modules/Whetstone/images/Whetstone-thumb.png',
		preview: 'modules/Whetstone/images/OceanBlues-preview.png',
		dependencies: {},
		systems: { 'core': '0.6.6' },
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
