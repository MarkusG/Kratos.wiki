# Format #

Modules written here will be in the format `NAME Module - prefix`.

Commands written here will be in the format `command | alias | alias <required parameter> [optional parameter]`.

To properly call a command, you must type your bot's prefix, the module's prefix, and the command.

Example: Bot's prefix is !, and you want to permanently ban someone. You would call `!mod pban @BadGuy#1234 being a bad guy`. Alternatively, you could call `!mod permaban @BadGuy#1234 being a bad guy` or any other of the command's aliases.

# Permissions #

Each command has a permission that is required for a user to invoke the command. These parameters take the format of `module.action`. More than one command can share a permission. For information about managing permissions, see the permissions module section.

# Usernote Module - un #

## `add | + <user> <content> ` ##
### Functionality ###
Add a usernote
### Parameters ###
* user - User on which the note will be added
* content - Content of the note

## `get | < <user> ` ##
### Functionality ###
Get all usernotes for a given user
### Parameters ###
* user - User for which to get notes

## `get | < <id> ` ##
### Functionality ###
Get a single usernote by ID
### Parameters ###
* id - Note ID

## `remove | - <id> ` ##
### Functionality ###
Remove a usernote
### Parameters ###
* id - Note ID

## `clear | -- <user> ` ##
### Functionality ###
Clear all usernotes for a given user
### Parameters ###
* user - User on which to clear all notes

# Slowmode Module - sm #

## `enable <interval> ` ##
### Functionality ###
Enable slowmode with a given interval
### Parameters ###
* interval - Number of seconds a user must wait between sending messages

## `disable ` ##
### Functionality ###
Disable slowmode

## `status ` ##
### Functionality ###
Gets current information for slowmode

# Ratelimit Module - rl #

## `enable <limit> ` ##
### Functionality ###
Enables ratelimiting with a given second limit
### Parameters ###
* limit - The maximum amount of time (in seconds) in which a user can send 3 messages

## `disable ` ##
### Functionality ###
Disables ratelimiting

## `setlimit <limit> ` ##
### Functionality ###
Sets the maximum amount of time (in seconds) in which a user can send 3 messages
### Parameters ###
* limit - New limit

## `setmutetime | mutetime <timeInSeconds> ` ##
### Functionality ###
Sets the time to mute for users who get ratelimited
### Parameters ###
* timeInSeconds - Mute time

## `status ` ##
### Functionality ###
Gets current information for ratelimiting

# Permissions Module - perms #

## `addperm | + <role> <permission> ` ##
### Functionality ###
Add a permission to a role.
### Parameters ###
* role - Role to which to add the permission
* permission - Permission to be added

## `removeperm | - <role> <permission> ` ##
### Functionality ###
Removes a permission from a role.
### Parameters ###
* role - Role from which to remove the permission
* permission - Permission to removed

## `list <role> ` ##
### Functionality ###
Lists all permissions held by a role.
### Parameters ###
* role - Role for which to list permissions

## `listall ` ##
### Functionality ###
Lists all existing permissions.

## `saveconfig | save ` ##
### Functionality ###
Saves the current permission configuration

## `reloadconfig | reload ` ##
### Functionality ###
Reloads the permission configuration from config\permissions.json

# Moderation Module - mod #

## `pban | perm | perma | permban | permaban <user> <reason> [pruneDays] ` ##
### Functionality ###
Permanently bans a user from the server.
### Parameters ###
* user - The user to ban
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages  (Optional; default 0)

## `fban | force | forceban <id> [reason] ` ##
### Functionality ###
Bans a user from the server (the user does not have to be in the server)
### Parameters ###
* id - The ID to ban
* reason - Reason for ban (Optional)

## `tban | temp | tempban <user> <time> <reason> [pruneDays] ` ##
### Functionality ###
Temporarily bans a user from the server.
### Parameters ###
* user - The user to ban
* time - The time to ban (hh:mm:ss)
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages (Optional; default 0)

## `sban | soft | softban <user> <reason> [pruneDays] ` ##
### Functionality ###
Bans a user and immediately unbans them.
### Parameters ###
* user - The user to softban
* reason - Reason for softban
* pruneDays - Number of days for which to prune the user's messages (Optional; default 0)

## `mute <user> <time> <reason> ` ##
### Functionality ###
Mutes a user for a given amount of time.
### Parameters ###
* user - The user to mute
* time - The time to mute (hh:mm:ss)
* reason - Reason for muting

## `clean <num> ` ##
### Functionality ###
Deletes a set number of messages from the channel, as well as the message calling the command.
### Parameters ###
* num - The number of messages to delete. (max 99)

# Miscellaneous Module - misc #

## `choose <args> ` ##
### Functionality ###
Randomly selects from a number of options
### Parameters ###
* args - A list of choices delimited by vertical bars (ex. "choice1 | choice2")

# Log Module - log #

## `modchannel <channel> ` ##
### Functionality ###
Set the channel
### Parameters ###
* channel - Channel to which to set the log

## `serverchannel <channel> ` ##
### Functionality ###
Set the server channel
### Parameters ###
* channel - Channel to which to set the server log

## `serverlogactions ` ##
### Functionality ###
Returns which actions are currently logged in the server channel

## `edits ` ##
### Functionality ###
Toggle logging message edits

## `deletes ` ##
### Functionality ###
Toggle logging message deletes

## `joins ` ##
### Functionality ###
Toggle logging users joining

## `leaves ` ##
### Functionality ###
Toggle logging users leaving

## `namechanges ` ##
### Functionality ###
Toggle logging users changing usernames

## `nickchanges ` ##
### Functionality ###
Toggle logging users changing nicknames

# Core Module - core #

## `help ` ##
### Functionality ###
Displays this help message

## `gendocs ` ##
### Functionality ###
Displays this help message

## `ping ` ##
### Functionality ###
Returns "Pong!"

## `avatar ` ##
### Functionality ###
Sets the bot's avatar.
### Parameters ###
* content - A direct image link to the bot's new avatar.

### Notes ###
TODO put ratelimit here


## `username ` ##
### Functionality ###
Sets the bot's username.
### Parameters ###
* content - The bot's new username

### Notes ###
Can only be used twice per hour.

## `setmuterole | smr <role> ` ##
### Functionality ###
Sets the mute role
### Parameters ###
* role - Self-explanatory

## `addbypassrole | abp <role> ` ##
### Functionality ###
Adds a role for which the bot will ignore active protection
### Parameters ###
* role - The role to add to the ignore list

## `removebypassrole | rbp <role> ` ##
### Functionality ###
Removes a role for which the bot will ignore active protection
### Parameters ###
* role - The role to remove from the ignore list

## `listbypassroles | lbp ` ##
### Functionality ###
Lists all the roles for which the bot will ignore active protection

## `info ` ##
### Functionality ###
Returns general information about the bot

# Blacklist Module - bl #

## `add | + <phrase> ` ##
### Functionality ###
Adds a phrase to the blacklist
### Parameters ###
* phrase - The phrase to be added to the blacklist

## `remove | - <phrase> ` ##
### Functionality ###
Removes a phrase from the blacklist
### Parameters ###
* phrase - The phrase to be removed from the blacklist

## `list | l ` ##
### Functionality ###
Lists all entries in the blacklist

## `enable | e ` ##
### Functionality ###
Enables the blacklist

## `disable | d ` ##
### Functionality ###
Disables the blacklist

## `mutetime | mt <time> ` ##
### Functionality ###
Sets the time to mute user for blacklist violations.
### Parameters ###
* time - hh:mm:ss

## `status ` ##
### Functionality ###
Gets current information for the blacklist

## `saveconfig | sc ` ##
### Functionality ###
Save the current configuration of the blacklist, including the list itself

## `reloadconfig | rc ` ##
### Functionality ###
Reloads the configuration of the blacklist, including the list itself, from config\blacklist.json