# Privacy rules

The rule: **the browser makes no network request the user did not cause.**

## What that means

- No telemetry, crash upload, account or analytics code.
- Google services are removed or disabled: Safe Browsing, component updater, field trials, spell-check downloads, search suggestions, network prediction, translate, sign-in, sync and metrics.
- Safe Browsing is replaced by phishing and malware blocklists stored on the machine.
- The search engine is chosen at first run. No suggestions are fetched while typing; the command bar suggests only from local history, bookmarks and open tabs.
- Notes, Easels, Boosts and Spaces are stored in local files. Sharing is by exporting a file.

## The exceptions, stated plainly

- **Update check.** The browser checks one project-controlled domain for a signed update and for filter-list updates. That domain, and GitHub behind it, see the IP address of a browser that checks. The check can be turned off.
- **Extensions.** Installing from the Chrome Web Store is a request the user makes. Automatic extension update checks would contact Google in the background, so they are off by default, with a manual check button and an opt-in setting.

## How it is checked

The phone-home test is a release gate on every target:

1. Fresh install, no extensions.
2. Start the browser and wait 10 minutes with no page open.
3. Open and close settings.
4. A packet capture must show zero outbound requests other than the update check.

The test script will live in the repository so anyone can repeat it. See [issue 3](https://github.com/EltyCodeSpace/BrowserLT/issues/3).
