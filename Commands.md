# Format #

Modules written here will be in the format `NAME Module - prefix`.

Commands written here will be in the format `command | alias | alias <required parameter> [optional parameter]`.

To properly call a command, you must type your bot's prefix, the module's prefix, and the command.

Example: Bot's prefix is !, and you want to permanently ban someone. You would call `!mod pban @BadGuy#1234 being a bad guy`. Alternatively, you could call `!mod permaban @BadGuy#1234 being a bad guy` or any other of the command's aliases.

# Permissions #

Each command has a permission that is required for a user to invoke the command. These parameters take the format of `module.action`. More than one command can share a permission. For information about managing permissions, see the permissions module section.

# Blacklist Module - bl #

## ` add | + <pattern> [channel] ` ##
### Functionality ###
Adds a pattern to a blacklist
### Parameters ###
* pattern - The pattern to be added to the blacklist (in quotes)
* channel - Channel (leave blank to add to global blacklist) (Optional)

### Permission ###
`blacklist.manage`

## ` remove | - <pattern> [channel] ` ##
### Functionality ###
Removes a pattern from a blacklist
### Parameters ###
* pattern - The pattern to be removed from the blacklist (in quotes)
* channel - Channel (leave blank to remove from global blacklist (Optional)

### Permission ###
`blacklist.manage`

## ` list | l [channel] ` ##
### Functionality ###
Lists all entries in a blacklist
### Parameters ###
* channel - Channel (leave blank to view global blacklist) (Optional)

### Permission ###
`blacklist.view`

## ` listall | la ` ##
### Functionality ###
Lists all entries in all blacklists
### Permission ###
`blacklist.view`

## ` toggle | t [channel] ` ##
### Functionality ###
Enables/disables a blacklist
### Parameters ###
* channel - Channel (leave blank to toggle global blacklist) (Optional)

### Permission ###
`blacklist.manage`

## ` mutetime | mt <time> [channel] ` ##
### Functionality ###
Sets the time to mute user for blacklist violations.
### Parameters ###
* time - hh:mm:ss
* channel - Channel (leave blank to set time for global blacklist) (Optional)

### Permission ###
`blacklist.manage`

## ` status ` ##
### Functionality ###
Gets current information for all blacklists
### Permission ###
`blacklist.view`

## ` saveconfig | sc ` ##
### Functionality ###
Save the current configuration of the blacklist, including the list itself
### Permission ###
`blacklist.admin`

## ` reloadconfig | rc ` ##
### Functionality ###
Reloads the configuration of the blacklist, including the list itself, from config\blacklist.json
### Permission ###
`blacklist.admin`

# Core Module -  #

## ` gendocs ` ##
### Functionality ###
Generates these docs
### Permission ###
`core.gendocs`

## ` setmuterole | smr <role> ` ##
### Functionality ###
Sets the mute role
### Parameters ###
* role - Self-explanatory

### Permission ###
`core.manage`

## ` addbypassrole | abp <role> ` ##
### Functionality ###
Adds a role for which the bot will ignore active protection
### Parameters ###
* role - The role to add to the ignore list

### Permission ###
`core.manage`

## ` removebypassrole | rbp <role> ` ##
### Functionality ###
Removes a role for which the bot will ignore active protection
### Parameters ###
* role - The role to remove from the ignore list

### Permission ###
`core.manage`

## ` listbypassroles | lbp ` ##
### Functionality ###
Lists all the roles for which the bot will ignore active protection
### Permission ###
`core.view`

## ` avatar <content> ` ##
### Functionality ###
Sets the bot's avatar
### Parameters ###
* content - A direct image link to the bot's new avatar

### Permission ###
`core.modifyuser`

## ` username <content> ` ##
### Functionality ###
Sets the bot's username
### Parameters ###
* content - The bot's new username

### Permission ###
`core.modifyuser`

## ` prefix <prefix> ` ##
### Functionality ###
Changes the bot's command prefix
### Parameters ###
* prefix - New prefix

### Permission ###
`core.prefix`

## ` shutdown ` ##
### Functionality ###
Disconnects and shuts down the bot
### Permission ###
`core.shutdown`

## ` help ` ##
### Functionality ###
Displays this help page
### Permission ###
`core.help`

# Info Module - info #

## ` user <user> ` ##
### Functionality ###
Get information about a user
### Parameters ###
* user - User for which to get information

### Permission ###
`info.user`

## ` records <type> <user> ` ##
### Functionality ###
Get records for a user
### Parameters ###
* type - The type of records to get (mutes, temps, permas)
* user - Target user

### Permission ###
`info.records`

## ` records <type> <key> ` ##
### Functionality ###
Get info for a specific record
### Parameters ###
* type - Record type (mutes. temps, perms)
* key - Record key

### Permission ###
`info.records`

## ` server ` ##
### Functionality ###
Get information for the current server
### Permission ###
`info.server`

## ` logaliases ` ##
### Functionality ###
Toggle logging of user alias changes (nicknames/usernames)
### Permission ###
`info.manage`

## ` ping ` ##
### Functionality ###
Returns "Pong!" and the bot's latency to Discord
### Permission ###
`info.ping`

## ` bot ` ##
### Functionality ###
Returns general information about the bot
### Permission ###
`info.bot`

## ` roles ` ##
### Functionality ###
Get role information for all roles on the server
### Permission ###
`info.roles`

# Log Module - log #

## ` modchannel <channel> ` ##
### Functionality ###
Set the mod log channel
### Parameters ###
* channel - Channel to which to set the mod log

### Permission ###
`log.manage`

## ` serverchannel <channel> ` ##
### Functionality ###
Set the server log channel
### Parameters ###
* channel - Channel to which to set the server log

### Permission ###
`log.manage`

## ` serverlogactions ` ##
### Functionality ###
Returns which actions are currently logged in the server log channel
### Permission ###
`log.view`

## ` edits ` ##
### Functionality ###
Toggle logging message edits
### Permission ###
`log.manage`

## ` deletes ` ##
### Functionality ###
Toggle logging message deletes
### Permission ###
`log.manage`

## ` joins ` ##
### Functionality ###
Toggle logging users joining
### Permission ###
`log.manage`

## ` leaves ` ##
### Functionality ###
Toggle logging users leaving
### Permission ###
`log.manage`

## ` namechanges ` ##
### Functionality ###
Toggle logging users changing usernames
### Permission ###
`log.manage`

## ` nickchanges ` ##
### Functionality ###
Toggle logging users changing nicknames
### Permission ###
`log.manage`

## ` roleupdates ` ##
### Functionality ###
Toggle logging role updates of users
### Permission ###
`log.manage`

## ` bans ` ##
### Functionality ###
Toggle logging of bans
### Permission ###
`log.manage`

# Miscellaneous Module -  #

## ` choose <args> ` ##
### Functionality ###
Randomly selects from a number of options
### Parameters ###
* args - A list of choices delimited by vertical bars (ex. "choice1 | choice2")

### Permission ###
`misc.choose`

## ` welcome [message] ` ##
### Functionality ###
Configure automatic welcome messages
### Parameters ###
* message - Welcome message (leave blank to disable) (Optional)

### Permission ###
`misc.welcome`

# Moderation Module -  #

## ` pban | perm | perma | permban | permaban <user> <reason> [pruneDays] ` ##
### Functionality ###
Permanently bans a user from the server.
### Parameters ###
* user - The user to ban
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.ban`

## ` fban | force | forceban <id> [reason] ` ##
### Functionality ###
Bans a user from the server when the user is not present in the server.
### Parameters ###
* id - The ID to ban
* reason - Reason for ban (Optional)

### Permission ###
`mod.ban`

## ` fban | force | forceban <id> <time> [reason] ` ##
### Functionality ###
Temporarily bans a user from the server when the user is not present in the server.
### Parameters ###
* id - The ID to ban
* time - Time of ban
* reason - Reason for ban (Optional)

### Permission ###
`mod.ban`

## ` tban | temp | tempban <user> <time> <reason> [pruneDays] ` ##
### Functionality ###
Temporarily bans a user from the server.
### Parameters ###
* user - The user to ban
* time - The time to ban (hh:mm:ss)
* reason - Reason for ban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.ban`

## ` sban | soft | softban <user> <reason> [pruneDays] ` ##
### Functionality ###
Bans a user and immediately unbans them.
### Parameters ###
* user - The user to softban
* reason - Reason for softban
* pruneDays - Number of days for which to prune the user's messages (Optional)

### Permission ###
`mod.softban`

## ` mute <user> <time> <reason> ` ##
### Functionality ###
Mutes a user for a given amount of time.
### Parameters ###
* user - The user to mute
* time - The time to mute (hh:mm:ss)
* reason - Reason for muting

### Permission ###
`mod.mute`

## ` unmute <user> ` ##
### Functionality ###
Unmutes a user
### Parameters ###
* user - The user to unmute

### Permission ###
`mod.mute`

## ` clean <amount> ` ##
### Functionality ###
Deletes a set number of messages from the channel, as well as the message calling the command.
### Parameters ###
* amount - The number of messages to delete

### Permission ###
`mod.clean`

## ` config <setting> [value] ` ##
### Functionality ###
Configure moderation-related features.
### Parameters ###
* setting - The setting you want to edit
* value - The new value for the setting (Optional)

### Permission ###
`mod.config`

# Permissions Module - perms #

## ` add | + <role> <permission> ` ##
### Functionality ###
Add a permission to a role.
### Parameters ###
* role - Role to which to add the permission
* permission - Permission to be added

### Permission ###
`permissions.manage`

## ` remove | - <role> <permission> ` ##
### Functionality ###
Removes a permission from a role.
### Parameters ###
* role - Role from which to remove the permission
* permission - Permission to removed

### Permission ###
`permissions.manage`

## ` list <role> ` ##
### Functionality ###
Lists all permissions held by a role.
### Parameters ###
* role - Role for which to list permissions

### Permission ###
`permissions.view`

## ` listall ` ##
### Functionality ###
Lists all existing permissions.
### Permission ###
`permissions.view`

## ` saveconfig | save ` ##
### Functionality ###
Saves the current permission configuration
### Permission ###
`permissions.manage`

## ` reloadconfig | reload ` ##
### Functionality ###
Reloads the permission configuration from config\permissions.json
### Permission ###
`permissions.manage`

# Ratelimit Module - rl #

## ` enable <limit> ` ##
### Functionality ###
Enables ratelimiting with a given second limit
### Parameters ###
* limit - The maximum amount of time (in seconds) in which a user can send 3 messages

### Permission ###
`ratelimit.manage`

## ` disable ` ##
### Functionality ###
Disables ratelimiting
### Permission ###
`ratelimit.manage`

## ` setlimit <limit> ` ##
### Functionality ###
Sets the maximum amount of time (in seconds) in which a user can send 3 messages
### Parameters ###
* limit - New limit

### Permission ###
`ratelimit.manage`

## ` setmutetime | mutetime <time> ` ##
### Functionality ###
Sets the time to mute for users who get ratelimited
### Parameters ###
* time - Mute time

### Permission ###
`ratelimit.manage`

## ` ignore <channel> ` ##
### Functionality ###
Toggle ignoring a channel for ratelimiting.
### Parameters ###
* channel - Channel for which to toggle ignoring

### Permission ###
`ratelimit.manage`

## ` status ` ##
### Functionality ###
Gets current information for ratelimiting
### Permission ###
`ratelimit.view`

# Slowmode Module - sm #

## ` enable <channel> <intervalInSeconds> ` ##
### Functionality ###
Enables slowmode for the given channel with the given interval
### Parameters ###
* channel - Channel for which to enable slowmode
* intervalInSeconds - Number of seconds between users being able to send messages

### Permission ###
`slowmode.manage`

## ` disable <channel> ` ##
### Functionality ###
Disables slowmode for the given channel
### Parameters ###
* channel - Channel for which to disable slowmode

### Permission ###
`slowmode.manage`

## ` mutetime <time> ` ##
### Functionality ###
Sets the mute time for slowmode violations
### Parameters ###
* time - New time to mute users for slowmode violations

### Permission ###
`slowmode.manage`

## ` status ` ##
### Functionality ###
Gets current information about the current slowmode settings
### Permission ###
`slowmode.view`

# Tag Module - tag #

## ` tag [tag] ` ##
### Functionality ###
Returns the value associated with the given tag. When not given an argument, returns all tag names.
### Parameters ###
* tag - The tag's value (Optional)

### Permission ###
`tag.view`

## ` add | + <key> <value> ` ##
### Functionality ###
Adds a tag.
### Parameters ###
* key - The tag's key
* value - The tag's value

### Permission ###
`tag.manage`

## ` remove | - <key> ` ##
### Functionality ###
Removes a tag.
### Parameters ###
* key - The tag to remove

### Permission ###
`tag.manage`

## ` info | ? <key> ` ##
### Functionality ###
Get metadata for a tag.
### Parameters ###
* key - The tag for which to get metadata

### Permission ###
`tag.info`

# Usernote Module - un #

## ` add | + <user> <content> ` ##
### Functionality ###
Add a usernote
### Parameters ###
* user - User on which the note will be added
* content - Content of the note

### Permission ###
`usernotes.add`

## ` get | < <user> ` ##
### Functionality ###
Get all usernotes for a given user
### Parameters ###
* user - User for which to get notes

### Permission ###
`usernotes.view`

## ` get | < <id> ` ##
### Functionality ###
Get a single usernote by ID
### Parameters ###
* id - Note ID

### Permission ###
`usernotes.view`

## ` remove | - <id> ` ##
### Functionality ###
Remove a usernote
### Parameters ###
* id - Note ID

### Permission ###
`usernotes.remove`

## ` clear | -- <user> ` ##
### Functionality ###
Clear all usernotes for a given user
### Parameters ###
* user - User on which to clear all notes

### Permission ###
`usernotes.remove`

