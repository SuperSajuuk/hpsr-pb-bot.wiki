This page documents the requirements around the /pb/ endpoint, and its extended functionality.

> [!WARNING]
> Searching a users' Personal Bests can sometimes be a **slow operation**. Unlike looking up a specific run and getting a small response output that is easily processable, the PB endpoint returns ALL personal bests that the user has: you can only include a filter for the game to target, which can reduce the size of the output in some cases. As a result, if a runner is particularly active in the community, their PB list could return thousands of runs, which then have to be filtered client-side, rather than being filtered automatically by the SRDC API.
> 
> If you just want to find a specific run, we recommend using the /run/ endpoint, which has much more specific client-side filtering support available, which ensures that speedrun.com only returns a small number of results connected to the board. The output of /run/ will almost always be the same as /pb/, but comes with the benefit that SRDC handles a large amount of the filtering for the end user, with this web app performing a modest amount of filtering on the returned result set to find the requested run.
>
> For more information on how the /run/ endpoint works, refer to the [Latest Runs](https://github.com/SuperSajuuk/hpsr-pb-bot/wiki/Latest-Runs) wiki page.

# Command
Looking up PBs can be achieved using the following command structure:
```
!pb <game> <platform> <category> [flags]
```

# Game
Game is either a supported game that can be looked up on main boards, or a mode switcher for a specific type of run:
- To look up category extension boards, "game" should be set to `ce` or `catext`. For details on how to use the command for Category Extensions, refer to the [Category Extensions](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Category-Extensions) page.
- To look up multirun boards, "game" should be set to one of: `multirun`, `multi`, `mr`. For details on how to use the command for Multi-run boards, refer to the [Multiruns](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Multiruns) page.
- To look up complex LEGO Games boards, "game" should be set to `lego`. For details on how to use the command for complex LEGO Games boards, refer to the [LEGO Games](/SuperSajuuk/hpsr-pb-bot/wiki/LR-LEGO-Complex) page.

For the list of supported games/values for this parameter, refer to [Supported Games](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Games).

# Platform
These codes are based on a normal run. If you have set the `game` argument to Category Extensions, Multiruns or LEGO Games (Complex), please refer to the appropriate sub-page for relevant values that fit into this parameter.

| Code   | Platform             |
|--------|----------------------|
| `ps1`  | PlayStation 1        |
| `ps2`  | PlayStation 2        |
| `ps3`  | PlayStation 3        |
| `psp`  | PlayStation Portable |
| `gba`  | Game Boy Advance     |
| `gbc`  | Game Boy Colour      |
| `gcn`  | Nintendo GameCube    |
| `xbox` | Microsoft Xbox 360   |
| `pc`   | PC                   |

# Categories 
These codes are based on normal run boards. As before, if you are looking for details relating to Category Extensions, Multiruns or LEGO Games, refer to the appropriate sub-pages.

The primary value is the most likely key that people will use to trigger this category. Aliases are alternative values that are internally mapped to the same category for convenience. If no aliases are available, then the appropriate cell will be `None`.

> [!NOTE]
> This list below only covers standard/generic categories which can be commonly found on speedrun.com. For categories specific to certain game series, refer to the respective game page linked at the bottom of the supported games list.

> [!IMPORTANT]
> Game-specific categories are joined internally to the below generic categories within the program. Therefore, any categories below are always available, alongside those game-specific categories which exist.

| Category          | Primary | Aliases           |
|-------------------|---------|-------------------|
| Any%              | `any`   | `any%`            |
| 100%              | `100`   | `hundo`, `100%`   |
| Glitchless        | `gless` | `glitchless`      |
| No Major Skips    | `nms`   | `nomajorskips`    |
| No Major Glitches | `nmg`   | `nomajorglitches` |

# Flags
> [!NOTE]
> The /pb/ route does **not** support the `--player=` flag: although it can be included, it is not used.

This is an optional argument after `<category>`: it supports any additional values that users may include.

Category extensions, multiruns and complex LEGO Games boards have additional values or requirements, please refer to the relevant subpage for additional arguments that are needed.

For a description on how this works, see the [Flags page](https://github.com/SuperSajuuk/hpsr-pb-bot/wiki/Flags)

# Examples
- `!pb hp1 ps1 100` -> Looks for the PB in HP1 PS1 100% for the channel owner.
- `!pb ce hp 1pc 100gless` -> Looks for the PB in the HP Category Extensions board for HP1 PC 100% Glitchless for the channel owner.
- `!pb multi hp fs any` -> Looks for the PB in the HP Multirun board for Full Series Any% for the channel owner.