__Usernote Module__

* un add | + \<user\> \<content\> - Add a usernote  
 * user - User on which the note will be added  
 * content - Content of the note  

* un get | \< \<user\> - Get all usernotes for a given user  
 * user - User for which to get notes  

* un get | \< \<id\> - Get a single usernote by ID  
 * id - Note ID  

* un remove | - \<id\> - Remove a usernote  
 * id - Note ID  

* un clear | -- \<user\> - Clear all usernotes for a given user  
 * user - User on which to clear all notes  

__Slowmode Module__

* sm enable \<interval\> - Enable slowmode with a given interval  
 * interval - Number of seconds a user must wait between sending messages  

* sm disable - Disable slowmode  

* sm status - Gets current information for slowmode  

__Ratelimit Module__

* rl enable \<limit\> - Enables ratelimiting with a given second limit  
 * limit - The maximum amount of time in which a user can send 3 messages  

* rl disable - Disables ratelimiting  

* rl setlimit \<limit\> - Sets the maximum amount of time in which a user can send 3 messages  
 * limit - New limit  

* rl setmutetime | rl mutetime \<timeInSeconds\> - Sets the time to mute for users who get ratelimited  
 * timeInSeconds - Mute time  

* rl status - Gets current information for ratelimiting  

__Permissions Module__

* perms addperm | + \<role\> \<permission\> - Add a permission to a role.  
 * role - Role to which to add the permission  
 * permission - Permission to be added  

* perms removeperm | - \<role\> \<permission\> - Removes a permission from a role.  
 * role - Role from which to remove the permission  
 * permission - Permission to removed  

* perms list \<role\> - Lists all permissions held by a role.  
 * role - Role for which to list permissions (can be given via role mention (@RoleName) or ID)  

* perms listall - Lists all existing permissions.  

* perms saveconfig | save - Saves the current permission configuration  

* perms reloadconfig | reload - Reloads the permission configuration from config\permissions.json  

__Moderation Module__

* mod pban | mod perm | mod perma | mod permban | mod permaban \<user\> \<reason\> [pruneDays] - Permanently bans a user from the server.  
 * user - The user to ban  
 * reason - Reason for ban  
 * pruneDays - Number of days for which to prune the user's messages (Optional, default 0)

* mod fban | mod force | mod forceban \<id\> [reason] - Bans a user from the server (the user does not have to be in the server)  
 * id - The ID to ban  
 * reason - Reason for ban (Optional)  

* mod tban | mod temp | mod tempban \<user\> \<time\> \<reason\> [pruneDays] - Temporarily bans a user from the server.  
 * user - The user to ban  
 * time - The time to ban (hh:mm:ss)  
 * reason - Reason for ban  
 * pruneDays - Number of days for which to prune the user's messages (Optional, default 0)  

* mod sban | mod soft | mod softban \<user\> \<reason\> [pruneDays] - Bans a user and immediately unbans them.  
 * user - The user to softban  
 * reason - Reason for softban  
 * pruneDays - Number of days for which to prune the user's messages (Optional; default 0)  

* mod mute \<user\> \<time\> \<reason\> - Mutes a user for a given amount of time.  
 * user - The user to mute  
 * time - The time to mute (hh:mm:ss)  
 * reason - Reason for muting  

* mod clean \<num\> - Deletes a set number of messages from the channel, as well as the message calling the command.  
 * num - The number of messages to delete. (max 99)  

__Miscellaneous Module__

* misc choose \<args\> - Randomly selects from a number of options  
 * args - A list of choices delimited by vertical bars (ex. "choice1 | choice2")  

__Log Module__

* log modchannel \<channel\> - Set the mod log channel  
 * channel - Channel to which to set the mod log  

* log serverchannel \<channel\> - Set the server log channel  
 * channel - Channel to which to set the server log  

* log serverlogactions - Returns which actions are currently logged in the server log channel  

* log edits - Toggle logging message edits  

* log deletes - Toggle logging message deletes  

* log joins - Toggle logging users joining  

* log leaves - Toggle logging users leaving  

* log namechanges - Toggle logging users changing usernames  

* log nickchanges - Toggle logging users changing nicknames  

__Core Module__

* core help - Returns a link to this page  

* core ping - Returns "Pong!" as well as the bot's latency to Discord  

* core setmuterole | core smr \<role\> - Sets the mute role  
 * role - Self-explanatory  

* core addbypassrole | core abp \<role\> - Adds a role for which the bot will ignore active protection  
 * role - The role to add to the ignore list  

* core removebypassrole | core rbp \<role\> - Removes a role for which the bot will ignore active protection  
 * role - The role to remove from the ignore list  

* core listbypassroles | core lbp - Lists all the roles for which the bot will ignore active protection  

* core info - Returns general information about the bot  

__Blacklist Module__

* bl add | bl + \<phrase\> - Adds a phrase to the blacklist  
 * phrase - The phrase to be added to the blacklist  

* bl remove | bl - \<phrase\> - Removes a phrase from the blacklist  
 * phrase - The phrase to be removed from the blacklist  

* bl list | bl l - Lists all entries in the blacklist  

* bl enable | bl e - Enables the blacklist  

* bl disable | bl d - Disables the blacklist  

* bl mutetime | bl mt \<time\> - Sets the time to mute for for blacklist violations.  
 * time -  Time for which to mute users who violate the blacklist

* bl status - Gets current information for the blacklist  

* bl saveconfig | bl sc - Save the current configuration of the blacklist, including the list itself  

* bl reloadconfig | bl rc - Reloads the configuration of the blacklist, including the list itself, from config\blacklist.json  