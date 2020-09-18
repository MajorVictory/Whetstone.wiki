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


## Core Styles

## Substyles

## Variables

### Variable type: 'color'

### Variable type: 'shades'

### Presets

## Dialog

## Dependency and Compatibility