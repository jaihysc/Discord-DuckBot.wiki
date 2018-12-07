## `[crossGuild]` - Requires permission `Whitelist`

CrossGuild commands require explicit permission from the owner of the bot, only the owner can whitelist users to use crossGuild commands. See owner management commands [here](Insertlinkhere)

To use crossGuild commands, append the prefix `crossGuild` followed by the command, commands applicable for crossGuild are listed below.

Example: `.d crossGuild ban 123212321 3322233322`

***

## Commands

### CrossGuild moderation

**Change user nickname:** `changeNick {ulong guildID} {ulong sendTargetUserID} {[Remainder]string nickname}`

**Ban user:** `ban {ulong guildID} {ulong targetUserID}`

**Unban user:** `unban {ulong guildID} {ulong targetUserID}`

**Kick user:** `kick {ulong guildID} {ulong targetUserID}`
 

### CrossGuild text

**Send message to specified channel:** `sendMessage {ulong sendTargetGuild} {ulong sendTargetChannelID} 
{[Remainder]string message}`

**DM message to user:** `dmMessage {ulong guildID} {ulong sendTargetUserID} {[Remainder]string message}`

**Delete a message:** `deleteMessageSingle {ulong guildID} {ulong deleteTargetChannelID} {ulong deleteTargetMessageID}`


### CrossGuild Roles

**Print all roles of guild:** `printRoles {ulong guildID}`

**Give role using role name:** `giveRoleNamed {ulong guildID} {ulong userID} {[Remainder]string roleName}`

**Give role using role ID:** `giveRole {ulong guildID} {ulong userID} {ulong roleID}`

**Remove role using role name:** `removeRoleNamed {ulong guildID} {ulong userID} {[Remainder]string roleName}`

**Remove role using role ID:** `removeRole {ulong guildID} {ulong userID} {ulong roleID}`

