# Format #

Modules written here will be in the format `NAME Module - prefix`.

Commands written here will be in the format `command | alias | alias <required parameter> [optional parameter]`.

To properly call a command, you must type your bot's prefix, the module's prefix, and the command.

Example: Bot's prefix is !, and you want to permanently ban someone. You would call `!mod pban @BadGuy#1234 being a bad guy`. Alternatively, you could call `!mod permaban @BadGuy#1234 being a bad guy` or any other of the command's aliases.

# Permissions #

Each command has a permission that is required for a user to invoke the command. These parameters take the format of `module.action`. More than one command can share a permission. For information about managing permissions, see the permissions module section.

# Blacklist Module #

## `bl add | bl + <phrase> ` ##
### Functionality ###
Adds a phrase to the blacklist
### Parameters ###
* phrase - The phrase to be added to the blacklist

### Permission ###
`blacklist.manage`

## `bl remove | bl - <phrase> ` ##
### Functionality ###
Removes a phrase from the blacklist
### Parameters ###
* phrase - The phrase to be removed from the blacklist

### Permission ###
`blacklist.manage`

## `bl list | bl l ` ##
### Functionality ###
Lists all entries in the blacklist
### Permission ###
`blacklist.view`

## `bl enable | bl e ` ##
### Functionality ###
Enables the blacklist
### Permission ###
`blacklist.manage`

## `bl disable | bl d ` ##
### Functionality ###
Disables the blacklist
### Permission ###
`blacklist.manage`

## `bl mutetime | bl mt <time> ` ##
### Functionality ###
Sets the time to mute user for blacklist violations.
### Parameters ###
* time - hh:mm:ss

### Permission ###
`blacklist.manage`

## `bl status ` ##
### Functionality ###
Gets current information for the blacklist
### Permission ###
`blacklist.view`

## `bl saveconfig | bl sc ` ##
### Functionality ###
Save the current configuration of the blacklist, including the list itself
### Permission ###
`blacklist.admin`

## `bl reloadconfig | bl rc ` ##
### Functionality ###
Reloads the configuration of the blacklist, including the list itself, from config\blacklist.json
### Permission ###
`blacklist.admin`

# Core Module #

## `core help ` ##
### Functionality ###
Displays this help page

## `core gendocs ` ##
### Functionality ###
Generates these docs
### Permission ###
`core.gendocs`

## `core ping ` ##
### Functionality ###
Returns "Pong!" and the bot's latency to Discord

## `core setmuterole | core smr <role> ` ##
### Functionality ###
Sets the mute role
### Parameters ###
* role - Self-explanatory

### Permission ###
`core.manage`

## `core addbypassrole | core abp <role> ` ##
### Functionality ###
Adds a role for which the bot will ignore active protection
### Parameters ###
* role - The role to add to the ignore list

### Permission ###
`core.manage`

## `core removebypassrole | core rbp <role> ` ##
### Functionality ###
Removes a role for which the bot will ignore active protection
### Parameters ###
* role - The role to remove from the ignore list

### Permission ###
`core.manage`

## `core listbypassroles | core lbp ` ##
### Functionality ###
Lists all the roles for which the bot will ignore active protection
### Permission ###
`core.view`

## `core avatar <content> ` ##
### Functionality ###
Sets the bot's avatar
### Parameters ###
* content - A direct image link to the bot's new avatar

### Permission ###
`core.modifyuser`

## `core username <content> ` ##
### Functionality ###
Sets the bot's username
### Parameters ###
* content - The bot's new username

### Permission ###
`core.modifyuser`

## `core info ` ##
### Functionality ###
Returns general information about the bot

# Log Module #

## `log modchannel <channel> ` ##
### Functionality ###
Set the mod log channel
### Parameters ###
* channel - Channel to which to set the mod log

### Permission ###
`log.manage`

## `log serverchannel <channel> ` ##
### Functionality ###
Set the server log channel
### Parameters ###
* channel - Channel to which to set the server log

### Permission ###
`log.manage`

## `log serverlogactions ` ##
### Functionality ###
Returns which actions are currently logged in the server log channel
### Permission ###
`log.view`

## `log edits ` ##
### Functionality ###
Toggle logging message edits
### Permission ###
`log.manage`

## `log deletes ` ##
### Functionality ###
Toggle logging message deletes
### Permission ###
`log.manage`

## `log joins ` ##
### Functionality ###
Toggle logging users joining
### Permission ###
`log.manage`

## `log leaves ` ##
### Functionality ###
Toggle logging users leaving
### Permission ###
`log.manage`

## `log namechanges ` ##
### Functionality ###
Toggle logging users changing usernames
### Permission ###
`log.manage`

## `log nickchanges ` ##
### Functionality ###
Toggle logging users changing nicknames
### Permission ###
`log.manage`

# Miscellaneous Module #

## `misc choose <args> ` ##
### Functionality ###
Randomly selects from a number of options
### Parameters ###
* args - A list of choices delimited by vertical bars (ex. "choice1 | choice2")


# Moderation Module #

## `mod pban | mod perm | mod perma | mod permban | mod permaban <user> <reason> [pruneDays] ` ##
### Functionality ###
Permanently bans a user from the server.
### Parameters ###
* user - The user to ban
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.ban`

## `mod fban | mod force | mod forceban <id> [reason] ` ##
### Functionality ###
Bans a user from the server (the user does not have to be in the server)
### Parameters ###
* id - The ID to ban
* reason - Reason for ban (Optional)

### Permission ###
`mod.ban`

## `mod tban | mod temp | mod tempban <user> <time> <reason> [pruneDays] ` ##
### Functionality ###
Temporarily bans a user from the server.
### Parameters ###
* user - The user to ban
* time - The time to ban (hh:mm:ss)
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.ban`

## `mod sban | mod soft | mod softban <user> <reason> [pruneDays] ` ##
### Functionality ###
Bans a user and immediately unbans them.
### Parameters ###
* user - The user to softban
* reason - Reason for softban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.softban`

## `mod mute <user> <time> <reason> ` ##
### Functionality ###
Mutes a user for a given amount of time.
### Parameters ###
* user - The user to mute
* time - The time to mute (hh:mm:ss)
* reason - Reason for muting

### Permission ###
`mod.mute`

## `mod clean <num> ` ##
### Functionality ###
Deletes a set number of messages from the channel, as well as the message calling the command.
### Parameters ###
* num - The number of messages to delete. (max 99)

### Permission ###
`mod.clean`

# Permissions Module #

## `perms addperm | perms + <role> <permission> ` ##
### Functionality ###
Add a permission to a role.
### Parameters ###
* role - Role to which to add the permission
* permission - Permission to be added

### Permission ###
`permissions.manage`

## `perms removeperm | perms - <role> <permission> ` ##
### Functionality ###
Removes a permission from a role.
### Parameters ###
* role - Role from which to remove the permission
* permission - Permission to removed

### Permission ###
`permissions.manage`

## `perms list <role> ` ##
### Functionality ###
Lists all permissions held by a role.
### Parameters ###
* role - Role for which to list permissions

### Permission ###
`permissions.view`

## `perms listall ` ##
### Functionality ###
Lists all existing permissions.
### Permission ###
`permissions.view`

## `perms saveconfig | perms save ` ##
### Functionality ###
Saves the current permission configuration
### Permission ###
`permissions.manage`

## `perms reloadconfig | perms reload ` ##
### Functionality ###
Reloads the permission configuration from config\permissions.json
### Permission ###
`permissions.manage`

# Ratelimit Module #

## `rl enable <limit> ` ##
### Functionality ###
Enables ratelimiting with a given second limit
### Parameters ###
* limit - The maximum amount of time (in seconds) in which a user can send 3 messages

### Permission ###
`ratelimit.manage`

## `rl disable ` ##
### Functionality ###
Disables ratelimiting
### Permission ###
`ratelimit.manage`

## `rl setlimit <limit> ` ##
### Functionality ###
Sets the maximum amount of time (in seconds) in which a user can send 3 messages
### Parameters ###
* limit - New limit

### Permission ###
`ratelimit.manage`

## `rl setmutetime | rl mutetime <timeInSeconds> ` ##
### Functionality ###
Sets the time to mute for users who get ratelimited
### Parameters ###
* timeInSeconds - Mute time

### Permission ###
`ratelimit.manage`

## `rl ignore <channel> ` ##
### Functionality ###
Toggle ignoring a channel for ratelimiting.
### Parameters ###
* channel - Channel for which to toggle ignoring

### Permission ###
`ratelimit.manage`

## `rl status ` ##
### Functionality ###
Gets current information for ratelimiting
### Permission ###
`ratelimit.view`

# Slowmode Module #

## `sm enable <interval> ` ##
### Functionality ###
Enable slowmode with a given interval
### Parameters ###
* interval - Number of seconds a user must wait between sending messages

### Permission ###
`slowmode.manage`

## `sm disable ` ##
### Functionality ###
Disable slowmode
### Permission ###
`slowmode.manage`

## `sm status ` ##
### Functionality ###
Gets current information for slowmode
### Permission ###
`slowmode.view`

# Tag Module #

## `tag [tag] ` ##
### Functionality ###
Returns the value associated with the given tag. When not given an argument, returns all tag names.
### Parameters ###
* tag - The tag's value (Optional)

### Permission ###
`tag.view`

## `tag add | tag + <key> <value> ` ##
### Functionality ###
Adds a tag.
### Parameters ###
* key - The tag's key
* value - The tag's value

### Permission ###
`tag.manage`

## `tag remove | tag - <key> ` ##
### Functionality ###
Removes a tag.
### Parameters ###
* key - The tag to remove

### Permission ###
`tag.manage`

## `tag info | tag ? <key> ` ##
### Functionality ###
Get metadata for a tag.
### Parameters ###
* key - The tag for which to get metadata

### Permission ###
`tag.view`

# Usernote Module #

## `un add | un + <user> <content> ` ##
### Functionality ###
Add a usernote
### Parameters ###
* user - User on which the note will be added
* content - Content of the note

### Permission ###
`usernotes.add`

## `un get | un < <user> ` ##
### Functionality ###
Get all usernotes for a given user
### Parameters ###
* user - User for which to get notes

### Permission ###
`usernotes.view`

## `un get | un < <id> ` ##
### Functionality ###
Get a single usernote by ID
### Parameters ###
* id - Note ID

### Permission ###
`usernotes.view`

## `un remove | un - <id> ` ##
### Functionality ###
Remove a usernote
### Parameters ###
* id - Note ID

### Permission ###
`usernotes.remove`

## `un clear | un -- <user> ` ##
### Functionality ###
Clear all usernotes for a given user
### Parameters ###
* user - User on which to clear all notes

### Permission ###
`usernotes.remove`

