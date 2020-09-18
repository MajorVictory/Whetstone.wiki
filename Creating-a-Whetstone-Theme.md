# Creating a Whetstone Theme

## Registering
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


## Core Styles: `styles`
Core styles are always loaded first and have no requirements other than having the whole style be enabled.

This should be a simple array with a list of stylesheets to load:
```js
styles: ['modules/Whetstone/styles/OceanBlues.css'],
```

## Substyles: `substyles`
Substyles can be enabled automatically or manually. All substyles can be manually enabled or disabled by the user at any time.

* Automatic substyles rely only on `system` and `version` keys being specified and can still be disabled by the user.
* Manual substyles *must* leave `system` and `version` empty and rely on the user to enable/disable them.

### Automatic Substyles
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

### Manual Substyles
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

## Variables: `variables`

### Variable type: 'color'

### Variable type: 'shades'

### Presets: `presets`

## Dialog

## Dependency and Compatibility