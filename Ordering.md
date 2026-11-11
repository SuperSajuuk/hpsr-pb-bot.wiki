This page describes the ordering system used internally for handling different types of games with a consistent user experience.

# Types of Ordering
Currently there are three types of ordering system:
* Category-first (default)
* Platform-first
* Game-first

Which method is used depends on the game: however, users will use the functionality of the endpoints the same way and will not worry about this.

# Category-first
Category first is the default system used by the majority of boards on speedrun.com. This means that the top-level category represents the name of a category, such as Any%, Glitchless, 100% and so on.

All games assume a category-first system, unless the ordering parameter in a game dictionary says otherwise.

# Platform-first
Platform first is a system used on some games where the top-level category are platform names. This usually means the category is defined in a variable, but the differences with category-first are:
- The category argument in all endpoints represents a variable on a board.
- The platform argument in all endpoints represents the top-level category and is assessed from that perspective.
Part of the reason to have the platform argument work in two ways in this configuration is to avoid the pointless situation where the platform argument is repeated twice in an invocation.

# Game-first
Game first is a system used on trilogy game boards: the top level category in this system represent the name of individual games, with actual categories like Any%, 100% etc handled as variables.

This method of ordering supports shortcuts, where abbreviated game names are expanded intelligently into the underlying game board and category.