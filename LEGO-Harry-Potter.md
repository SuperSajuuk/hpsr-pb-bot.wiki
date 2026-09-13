Below is the game-specific details for LEGO Harry Potter:

# Top Board
The following LEGO Harry Potter top boards are supported. These are provided in the "category" argument of /run/.

| Top Board       | Primary     | Aliases                                     |
|-----------------|-------------|---------------------------------------------|
| Any%            | `any`       |                                             |
| No Levels Early | `nle`       | `noearly`, `noearlylevels`, `nolevelsearly` |
| Free Play       | `freeplay`  | `fp`                                        |
| Replay Story    | `replay`    | `rs`, `replaystory`                         |
| All Crests      | `allcrests` | `ac`                                        |
| 100%            | `100`       | `hundo`                                     |

# Categories
Unlike standard boards, LEGO Harry Potter uses variables as part of its filtering logic for the top boards. The below values need to be provided to find runs: these values are passed within the [flags] argument and parsed out to the relevant variable.

LEGO Harry Potter Years 1-4 does not use the Restricted/Unrestricted variable, whereas Years 5-7 does. Therefore, the restricted/unrestricted variable should NOT be provided if the game is set to `hp14`.

| Variable     | Primary        | Aliases  |
|--------------|----------------|----------|
| Solo         | `solo`         |          |
| Co-Op        | `coop`         | `co-op`  |
| N0CUT5       | `nocut5`       | `n0cut5` |
| Standard     | `standard`     |          |
| Restricted   | `restricted`   |          |
| Unrestricted | `unrestricted` |          |

# Examples
- `!run lego hp14 any solo nocut5 --player=nixxo` -> Looks for the most recent run in the LEGO Harry Potter board for Any% with variables Solo and N0CUT5 for player "nixxo".
- `!run lego hp57 any solo standard restricted --player=nixxo` -> Looks for the most recent run in the LEGO Harry Potter board for Any% with variables Solo, N0CUT5 and Restricted for player "nixxo".