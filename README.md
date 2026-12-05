# Sono+ remote settings

Sono+ reads `settings.json` from https://paulboyce10.github.io/sonoplus-config/settings.json at launch, and when it comes back to the front (at most every 15 minutes). It keeps the last answer if the file can't be reached.

- `sonosCloud`: `true` uses Sonos's cloud for service pages, search, Recently Played and Your Accounts, with no per-service sign-ins. `false` goes back to Sono+'s own sign-ins (shown again in Settings > Music Services) and its own Recently Played.

To change it, edit `settings.json` on GitHub and commit. Pages publishes it within a minute or two.
