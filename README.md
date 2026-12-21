# zero-hour

Display a countdown to a date and time with a sprite-based `<countdown-timer>` element.

[![npm](https://img.shields.io/npm/v/zero-hour.svg?colorB=brightgreen)](https://www.npmjs.com/package/zero-hour)
[![NPM Downloads](https://img.shields.io/npm/dm/zero-hour.svg?style=flat)](https://www.npmjs.com/package/zero-hour)

[Demo](https://codepen.io/ux-ui/pen/MYyMpPw)

## Installation

```bash
npm install zero-hour
```

## Quick start

Provide a digit sprite at `/sprites/digits.webp`: ten equal-width frames in one horizontal row, ordered `0` through `9`. Optionally provide a colon image at `/sprites/sep.webp`. The package does not include either image.

Add this markup:

```html
<countdown-timer
  digits-url="/sprites/digits.webp"
  separator-url="/sprites/sep.webp"
  units="m:s"
  autostart="false"
></countdown-timer>
```

In your browser entry point, once the markup is available, set the target to one minute from now and start the timer:

```ts
import { initCountdownTimers } from 'zero-hour';

const timer = document.querySelector('countdown-timer')!;
const target = new Date(Date.now() + 60_000).toISOString();

timer.setAttribute('date', target.slice(0, 10));
timer.setAttribute('time', target.slice(11, 19));
timer.setAttribute('utc', '+00:00');

initCountdownTimers({
  onDone: (element) => {
    element.classList.add('is-done');
    console.log('Countdown finished');
  },
});

timer.start();
```

Importing the package registers the element and provides its Shadow DOM styles. `autostart="false"` keeps the timer stopped while you set the target.

For a fixed deadline, set `date`, `time`, and `utc` in markup and omit `autostart="false"`.

## API

- Importing `zero-hour` registers `<countdown-timer>` as a side effect. This entry point requires browser DOM globals.
- `initCountdownTimers(options?)` finds matching elements, optionally attaches a completion callback, applies styles, and returns the elements.
- `zeroHourCssText` exports the packaged minified CSS text.

### Initialization options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `selector` | `string` | `'countdown-timer'` | Selector used to find elements. |
| `onDone` | `(element: HTMLElement) => void` | `undefined` | Called once per element for each call to the helper. Runs immediately if the timer is already complete. |
| `stylesheet` | `CSSStyleSheet \| string \| null` | `undefined` | Styles to apply inside each timer's shadow root. Omitting the option or passing `null` or an empty string leaves existing styles unchanged. |

TypeScript signature:

```ts
declare function initCountdownTimers(options?: {
  selector?: string;
  onDone?: (element: HTMLElement) => void;
  stylesheet?: CSSStyleSheet | string | null;
}): HTMLElement[];
```

### Attributes

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `digits-url` | `string` | Absent | Required to start the timer and display graphical digits. |
| `separator-url` | `string` | `null` | Separator image URL. Omit it to hide separators. |
| `autostart` | `boolean` | `true` | Starts the timer when the element is connected. An empty attribute enables autostart; use `autostart="false"` to disable it. |
| `date` | `YYYY-MM-DD` | Absent | Target date. Without a date matching this format, the timer displays zero. |
| `time` | `HH:MM[:SS]` | `'00:00:00'` | Target time. |
| `utc` | `string` | `'UTC+0'` | Target UTC offset, such as `UTC+03:00`, `+03:00`, or `UTC-5`. |
| `units` | `string` | `'d:h:m:s'` | Groups to display, chosen from `d`, `h`, `m`, and `s` and separated by `:`. |
| `mode` | `'static' \| 'scroll'` | `'static'` | Use `scroll` for a rolling digit transition. |

The page's `date`, `time`, `utc`, and `units` query parameters can override the matching attributes. The `date`, `time`, and `utc` query values take precedence if they can be parsed; otherwise, the corresponding attributes are used.

The date parser checks the `YYYY-MM-DD` format but does not validate the calendar date. `Date.UTC()` normalizes out-of-range months and days instead of rejecting them. For example, `2026-02-31` becomes March 3, 2026. Years `0000`–`0099` are interpreted as `1900`–`1999`.

### Methods

After importing the package, call these methods on a `<countdown-timer>` element:

- `start()` stops any previous run and starts the countdown. It does nothing without `digits-url`.
- `stop()` clears the scheduled tick.
- `reset()` clears the completion flag and restarts when `autostart` is enabled; otherwise it updates the static display.
- `isRunning()` returns whether the timer has an active start time and a scheduled tick.
- `isDone()` returns whether the target moment has passed. It returns `false` without a digit URL or a date matching the required format.
- `adoptStylesheet(sheet)` applies a `CSSStyleSheet` to the shadow root when adopted stylesheets are supported. Otherwise, it falls back to the default styles.
- `adoptStyles(styles)` accepts CSS text, a `CSSStyleSheet`, `null`, or `undefined`. Pass `null` or `undefined` to select the default styles. See Styling for the CSS text fallback and its limitation.

### Events

| Event | When | Payload (`event.detail`) |
| --- | --- | --- |
| `done` | Once when the displayed countdown reaches zero; it can fire again after `reset()`. | `null` |

Listen on the timer itself; `done` does not bubble. The `onDone` callback runs only once per element for each initialization call, even if a reset triggers another event.

## Styling

Each timer installs the bundled styles inside its shadow root. CSS text uses a constructable stylesheet when possible. The `<style>` fallback can update an existing attached style element, but if a new fallback element is created after rendering, it is not attached to the shadow root. The same limitation applies when restoring the default styles.

To apply a replacement stylesheet to existing timers:

```ts
import { initCountdownTimers, zeroHourCssText } from 'zero-hour';

initCountdownTimers({ stylesheet: zeroHourCssText });
```

You can also supply CSS text from your build pipeline. For example, in a Vite project with a stylesheet at `./assets/scss/components/zero-hour.scss`:

```ts
import { initCountdownTimers } from 'zero-hour';
import zeroHourCss from './assets/scss/components/zero-hour.scss?raw';

initCountdownTimers({ stylesheet: zeroHourCss });
```

For tools that need a separate stylesheet, the package also provides a CSS file:

```ts
import 'zero-hour/zero-hour.css';
```

Importing this file into the document does not replace styles inside a timer's shadow root.

## Display limits

- Ticks are scheduled on second boundaries.
- Days use two digits and are capped at `99`.
- `units` selects which groups to display. Hiding the day group does not add whole days to the hour count.
- Digit sprites must have ten horizontal frames ordered `0`–`9`; the frame index is the digit value.
- Separators are hidden when `separator-url` is absent.

## License

[MIT](./LICENSE)
