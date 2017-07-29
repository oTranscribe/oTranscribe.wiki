## Adding new settings

The panel is written with [Preact](https://preactjs.com), which is a lightweight version of [React](https://facebook.github.io/react/) with [a few differences](https://github.com/developit/preact/wiki/Differences-to-React). The files are therefore written in [JSX](https://facebook.github.io/react/docs/introducing-jsx.html).

1. Add a new top-level property to [`src/js/app/settings/defaults.json`](https://github.com/oTranscribe/oTranscribe/tree/master/src/js/app/settings/defaults.json)
    - These are the default values for your setting.
2. Add a new component in [`src/js/app/settings/`](https://github.com/oTranscribe/oTranscribe/tree/master/src/js/app/settings).
    - Look at [`KeyboardShortcuts.jsx`](https://github.com/oTranscribe/oTranscribe/tree/master/src/js/app/settings/KeyboardShortcuts.jsx) for an example.
    - The component should ideally be a be [stateless functional component](https://hackernoon.com/react-stateless-functional-components-nine-wins-you-might-have-overlooked-997b0d933dbc) (i.e. a `function`, not a `class`.
3. Add your new component to the `render` method of the `Settings` component.
4. If these new settings require an immediate change to oTranscribe, add a function to the `refreshApp` object and then call it within the `componentDidUpdate` method of `Settings`.

## Reading stored settings

To get current settings elsewhere in oTranscribe, you can import and call this function:

```js
import { getSettings } from './settings/settings.jsx';
const currentSettings = getSettings();
```