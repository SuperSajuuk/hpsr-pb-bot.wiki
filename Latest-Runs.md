This page documents the requirements around the /run/ endpoint, and its extended functionality.

# Command
Looking up runs can be achieved using the following command structure:
```
!run <game> <platform> <category> [flags]
```

Game is either a supported game that can be looked up on main boards, or a mode switcher for a specific type of run:
- To look up category extension boards, "game" should be set to `ce` or `catext`. For details on how to use the command for Category Extensions, refer to the [Category Extensions](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Category-Extensions) page.
- To look up multirun boards, "game" should be set to one of: `multirun`, `multi`, `mr`. For details on how to use the command for Multi-run boards, refer to the [Multiruns](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Multiruns) page.
- To look up complex LEGO Games boards, "game" should be set to `lego`. For details on how to use the command for complex LEGO Games boards, refer to the [LEGO Games](/SuperSajuuk/hpsr-pb-bot/wiki/LR-LEGO-Complex) page.

For the list of supported games, refer to [Supported Games](/SuperSajuuk/hpsr-pb-bot/wiki/LR-Games).