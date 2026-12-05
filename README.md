# Sono+ remote settings 2

Sono+ reads `settings.json` from https://paulboyce10.github.io/sonoplus-config/settings.json at launch, and when it comes back to the front (at most every 15 minutes). It keeps the last answer if the file can't be reached.

- `sonosCloud`: `true` uses Sonos's cloud for service pages, search, Recently Played and Your Accounts, with no per-service sign-ins. `false` goes back to Sono+'s own sign-ins (shown again in Settings > Music Services) and its own Recently Played.

- `message`: shown once on each phone as an alert when Sono+ opens (not a push notification).
  - `show`: `true` to show it, `false` to withdraw it.
  - `id`: give each new message a new id. A phone that has seen an id won't show it again.
  - `title`, `body`: the text.
  - `link`: a web address for a button. Leave it empty for no button. `linkTitle` names the button ("Read More" if empty).
  - `minVersion`, `maxVersion`: only versions of Sono+ in this range, such as "2.4" or "2.4.1". Leave them empty for every version.

To change it, edit `settings.json` on GitHub and commit. Pages publishes it within a minute or two.

## The More Info page

`info.md` is the page at https://paulboyce10.github.io/sonoplus-config/info, for a message's link button. Edit it on GitHub in Markdown (instructions are in a comment at the top of the file) and commit; it updates within a minute or two. Point a message at it by setting `"link": "https://paulboyce10.github.io/sonoplus-config/info"`.
