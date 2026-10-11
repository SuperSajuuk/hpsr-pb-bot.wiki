Below is the game-specific details for the Harry Potter Multiruns "game":

# Top Board
The following Multirun top boards are supported. These are provided in the "category" argument of /run/.

| Top Board          | Primary     | Aliases                                                                                       |
|--------------------|-------------|-----------------------------------------------------------------------------------------------|
| PC Trifecta        | `pctri`     | `pctrifecta`                                                                                  |
| 7PC Duofecta       | `7pcduo`    | `7pcduofecta`                                                                                 |
| PS1 Duofecta       | `ps1duo`    | `ps1duofecta`                                                                                 |
| PC Octofecta       | `pcocto`    | `pcoctofecta`                                                                                 |
| 6th Gen Trifecta   | `6thgentri` | `6thgentrifecta`, `gcntri`, `gcntrifecta`, `xboxtri`, `xboxtrifecta`, `ps2tri`, `ps2trifecta` |
| GBC Duofecta       | `gbcduo`    | `gbcduofecta`                                                                                 |
| GBA Pentafecta     | `gbapenta`  | `gbapentafecta`                                                                               |
| Handheld Octofecta | `hhocto`    | `hhoctofecta`, `handheldocto`, `handheldoctofecta`                                            |
| Full Series        | `fs`        | `fullseries`                                                                                  |

# Categories
The following categories are supported. These are the sub-categories under each top board (eg Any%).

The value used for a category -- whether it is the primary value, or an alias -- must be part of the [flags] argument. See the examples for more information.

| Category         | Primary | Aliases                         |
|------------------|---------|---------------------------------|
| Any%             | `any`   | `any%`                          |
| 100%             | `100`   | `hundo`, `100%`                 |
| All Wizard Cards | `awc`   | `wizardcards`, `allwizardcards` |
| No Major Skips   | `nms`   | `nomajorskips`                  |

# Example
`!run multi hp fs any --player=nixxo` -> Looks for the most recent run in the HP Multiruns board for Full Series Any% for player "nixxo".