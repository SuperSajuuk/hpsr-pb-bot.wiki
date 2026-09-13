This page is for documenting the complex versions of LEGO Games main boards. This is an extension of normal runs, but specifically focused on a sub-set of boards.

# Accessing LEGO boards
To access the logic handling complex LEGO Games boards, you should set the `<game>` argument of /run/ to the value of `lego`. No other values are accepted.

# Command
```
!run lego <game> <board> [flags]
```

# Games
The following LEGO Games "games" are supported. These are provided in the "platform" argument of /run/:

| Game                        | Value  |
|-----------------------------|--------|
| LEGO Harry Potter Years 1-4 | `hp14` |
| LEGO Harry Potter Years 5-7 | `hp57` |

Please refer to the sub-pages (sidebar) for guidance on each individual LEGO game board, including values that need to be part of the [flags] parameter.