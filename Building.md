In order to use BDv2 yourself, you will for the time being have to build it yourself locally.
In order to do so, you have to:
1. Download the the repo (or fork it it you're planning on contributing)
2. Run `npm install` in the root of the repo
3. Edit your `discord_desktop_core/index.js` (`%APPDATA%/Roaming\discord\0.0.300\modules\discord_desktop_core/index.js` on windows) to contain the following
```js
const { BetterDiscord } = require('[PathToBdFork]/core/dist/main.js');
const _betterDiscord = new BetterDiscord();
module.exports = require('./core.asar');
```

* To build both the core and the client, run `npm run build` in the root of the repo or run `/scripts/build.bat`.
* To watch the client, run `npm run watch_client` in the root of the repo or run `/scripts/watch_client.bat`.
* To watch the core, run `npm run watch_core` in the root of the repo or run `/scripts/watch_core.bat`.

Core rebuild requires full Discord reload.

Client rebuild reloads with `Ctrl + r`.