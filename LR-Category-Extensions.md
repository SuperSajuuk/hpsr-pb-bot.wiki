Category extensions are a form of sub-game on speedrun.com which contains additional categories for runs that don't currently have the requirements to be a main game category.

# Accessing CE boards
To access the CE boards, you should set the "game" argument of /run/ to an appropriate category extension mode. These are currently defined as: `ce` or `catext`.

# Games
The following Category Extension "games" are supported. These are provided in the "platform" argument of /run/:

| Game                                  | Value    |
|---------------------------------------|----------|
| Harry Potter Category Extensions      | `hp`     |
| LEGO Harry Potter Category Extensions | `legohp` |
| Ratchet & Clank Category Extensions   | `rac`    |

# Top Board
The following Category Extension top boards are supported. These are provided in the "category" argument of /run/.

NB: Multiruns top-board should NOT be confused with the Multiruns mode.

| Top Board   | Primary  | Aliases                            |
|-------------|----------|------------------------------------|
| 1PC         | `1pc`    | `hp1pc`                            |
| 2PC         | `2pc`    | `hp2pc`                            |
| 3PC         | `3pc`    | `hp3pc`                            |
| 4PC         | `4pc`    | `hp4pc`                            |
| 5PC         | `5pc`    | `hp5pc`                            |
| 6PC         | `6pc`    | `hp6pc`                            |
| Single Year | `sy`     | `singleyear`                       |
| Insane%     | `insane` | `ins`                              |
| Multiruns   | `mr`     | `hpmr`, `multiruns`, `hpmultiruns` |
| 1PS1        | `1ps1`   | `hp1ps1`                           |
| 2PS1        | `2ps1`   | `hp2ps1`                           |
| 4PSP        | `4psp`   | `hp4psp`                           |
| 5PSP        | `5psp`   | `hp5psp`                           |
| DVD Games   | `dvd`    | `dvdgames`, `hpdvdgames`           |

# Categories
The following categories are supported. These are the sub-categories under each top board (eg 100% Glitchless). These are passed in the [flags] argument and captured appropriately.

Many of these categories have aliases: for those categories with no aliases, the appropriate cell will be blank.

| Category                 | Primary      | Aliases                                                                                                                            |
|--------------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------|
| 100% Glitchless          | `100gless`   | `hundogless`, `100glitchless`, `hundoglitchless`                                                                                   |
| AWC Glitchless           | `awcgless`   | `awcglitchless`, `allwizardcardsgless`, `allwizardcardsglitchless`                                                                 |
| Boostless                | `boostless`  |                                                                                                                                    |
| Cutscene%                | `cs`         | `cutscene`, `cutscene%`                                                                                                            |
| Chungus%                 | `chungus`    | `chungus%`                                                                                                                         |
| Harry Potter Wizard Card | `hpwc`       | `hpwizardcard`, `harrypotterwc`, `harrypotterwizardcard`                                                                           |
| High Jump                | `hj`         | `highjump`                                                                                                                         |
| Jumpless                 | `jl`         | `jumpless`                                                                                                                         |
| Lowcast                  | `lc`         | `lowcast`                                                                                                                          |
| NG+                      | `ng`         | `ngplus`, `newgameplus`                                                                                                            |
| No Major Glitches        | `nmg`        | `nomajorglitches`                                                                                                                  |
| All Vanishing Cards - 1P | `avc1p`      | `allvanishingcards1p`, `avc1player`, `allvanishingcards1player`                                                                    |
| All Vanishing Cards - 2P | `avc2p`      | `allvanishingcards2p`, `avc2player`, `allvanishingcards2player`, `avc2players`, `allvanishingcards2players`                        |
| All Vanishing Cards - 3P | `avc3p`      | `allvanishingcards3p`, `avc3player`, `allvanishingcards3player`, `avc3players`, `allvanishingcards3players`                        |
| All Minigames            | `amg`        | `allmg`, `allminigames`                                                                                                            |
| All Portraits            | `ap`         | `allp`, `allportraits`                                                                                                             |
| All Requirements         | `allreq`     | `allreqs`, `allrequirements`                                                                                                       |
| All Shields              | `allshields` |                                                                                                                                    |
| All Symbols              | `as`         | `allsymbols`                                                                                                                       |
| Chess%                   | `chess`      |                                                                                                                                    |
| Potions Rush             | `pr`         | `potions`, `potionsrush`                                                                                                           |
| All Wizard Cards         | `awc`        | `allwizardcards`                                                                                                                   |
| Superspeed               | `ss`         | `superspeed`                                                                                                                       |
| PC Glitchless Duofecta   | `glessduo`   | `glessduofecta`, `glitchlessduo`, `glitchlessduofecta`, `pcglessduo`, `pcglessduofecta`, `pcglitchlessduo`, `pcglitchlessduofecta` |
| RPG Trifecta             | `rpgtri`     | `rpgtrifecta`                                                                                                                      |
| HP1 PC                   | `1pc`        | `hp1pc`                                                                                                                            |
| HP2 PC                   | `2pc`        | `hp2pc`                                                                                                                            |
| HP3 PC                   | `3pc`        | `hp3pc`                                                                                                                            |
| HP4 PC                   | `4pc`        | `hp4pc`                                                                                                                            |
| HP5 PC                   | `5pc`        | `hp5pc`                                                                                                                            |
| HP6 PC                   | `6pc`        | `hp6pc`                                                                                                                            |
| HP7.1 PC                 | `71pc`       | `hp71pc`                                                                                                                           |
| HP7.2 PC                 | `72pc`       | `hp72pc`                                                                                                                           |
| HP1 PS1                  | `1ps1`       | `hp1ps1`                                                                                                                           |
| HP2 PS1                  | `2ps1`       | `hp2ps1`                                                                                                                           |
| HP2 6th Gen              | `hp2gcn`     | `hp26thgen`, `hp2xbox`                                                                                                             |
| HP3 6th Gen              | `hp3gcn`     | `hp36thgen`, `hp3xbox`, `hp3ps2`                                                                                                   |
| HP1 GBA                  | `1gba`       | `hp1gba`                                                                                                                           |
| HP2 GBA                  | `2gba`       | `hp2gba`                                                                                                                           |
| HP3 GBA                  | `3gba`       | `hp3gba`                                                                                                                           |
| QWC GBA                  | `qwcgba`     | `quidditchworldcupgba`                                                                                                             |
| HP6 DS                   | `6ds`        | `hp6ds`                                                                                                                            |
| HP7.1 DS                 | `71ds`       | `hp71ds`                                                                                                                           |
| HP7.2 DS                 | `72ds`       | `hp72ds`                                                                                                                           |
| HP1 Any%                 | `1any`       | `hp1any`                                                                                                                           |
| HP2 Any%                 | `2any`       | `hp2any`                                                                                                                           |
| HP3 Any%                 | `3any`       | `hp3any`                                                                                                                           |
| HP4 Any%                 | `4any`       | `hp4any`                                                                                                                           |
| HP5 Any%                 | `5any`       | `hp5any`                                                                                                                           |
| HP6 Any%                 | `6any`       | `hp6any`                                                                                                                           |
| HP7.1 Any%               | `71any`      | `hp71any`                                                                                                                          |
| HP7.2 Any%               | `72any`      | `hp72any`                                                                                                                          |
| HP1 100%                 | `1100`       | `hp1100`, `hp1hundo`, `1hundo`                                                                                                     |
| HP2 100%                 | `2100`       | `hp2100`, `hp2hundo`, `2hundo`                                                                                                     |
| HP3 100%                 | `3100`       | `hp3100`, `hp3hundo`, `3hundo`                                                                                                     |
| HP4 100%                 | `4100`       | `hp4100`, `hp4hundo`, `4hundo`                                                                                                     |
| HP5 100%                 | `5100`       | `hp5100`, `hp5hundo`, `5hundo`                                                                                                     |
| HP6 100%                 | `6100`       | `hp6100`, `hp6hundo`, `6hundo`                                                                                                     |
| HP7.1 100%               | `71100`      | `hp71100`, `hp71hundo`, `71hundo`                                                                                                  |
| HP7.2 100%               | `72100`      | `hp72100`, `hp72hundo`, `72hundo`                                                                                                  |
| Hogwarts Challenge       | `hc`         | `hogwartschallenge`                                                                                                                |
| Wizarding World          | `ww`         | `wizardingworld`                                                                                                                   |