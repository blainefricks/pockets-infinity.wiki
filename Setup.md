## What You'll Need
- [Bungie Platform Developer API-Key](https://www.bungie.net/en/User/API)
- [Chrome Desktop Web Browser](https://www.google.com/intl/en/chrome/browser/desktop/index.html)

## Getting Started
[Download a .zip](https://github.com/blainefricks/pockets-infinity/zipball/master) or clone the repo: `git clone https://github.com/blainefricks/pockets-infinity`.

Install dependencies: `bower install` or see the [Wiki](https://github.com/blainefricks/pockets-infinity/wiki/dependencies) for a list of dependencies.

Save your [API-Key](https://www.bungie.net/en/User/API) in the `app/scripts/apiKey.js` file:
```javascript
var apiKey = 'ENTER_YOUR_API_KEY_HERE';
```

Enable [Chrome Extensions Developer Mode](https://developer.chrome.com/extensions/faq#faq-dev-01) and point it to the `app/` folder.

Once you have installed the Chrome Extension, press the Pockets Infinity icon or options page to launch. Press `Ctr + Shift + J` on Windows or `Cmd + Opt + J` on Mac to view the Console and see your Destiny data that Pockets Infinity fetches.