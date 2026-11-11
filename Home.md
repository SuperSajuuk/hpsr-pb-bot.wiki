This wiki intends to document the usage instructions and other information around using the bot when deployed to a production environment.

Use the sub-pages to navigate per-game specific requirements and other relevant information.

- [Individual Levels](/SuperSajuuk/hpsr-pb-bot/wiki/Individual-Levels)
- [Latest Runs](/SuperSajuuk/hpsr-pb-bot/wiki/Latest-Runs)
- [Personal Bests](/SuperSajuuk/hpsr-pb-bot/wiki/Personal-Bests)
  - Initial page created: this partially supports the new "split" format for main-board runs only (where game and platform are independent entities). For Category Extensions and Multiruns, the `<game>` argument must be the Slug URL and `<platform>` must be a compound of a [supported game](https://github.com/SuperSajuuk/hpsr-pb-bot/wiki/LR-Games) and the platform to look up. Invalid data will return an error. At some point, PB will fully convert to the same syntax requirements as /run/: if you're having issues with /pb/ syntax, try using the /run/ endpoint instead.
- [Flags](/SuperSajuuk/hpsr-pb-bot/wiki/Flags)
  - Describes the flags system for random arguments and defined keywords.
- [Shortcuts](/SuperSajuuk/hpsr-pb-bot/wiki/Shortcuts)
  - Describes the shortcuts system which allows for short-form commands to be dynamically expanded into a longer form command invocation for convenience.
- [Ordering](/SuperSajuuk/hpsr-pb-bot/wiki/Ordering)
  - Describes the ordering system used internally to simplify route invocations.