## `[elevated]` - Requires local permission `Administrator`

Elevated commands at the moment require the channel permission `Administrator` for all commands.

To use elevated commands, append the prefix `elevated` followed by the command, commands applicable for elevated are listed below.

Example: `.d elevated clean 10`

***

## Commands

### CrossGuild moderation

**Delete Messages:** `clean [amount] [Optional: @targetUser]`
 

### Elevated roles `Prefix: role`

**Add role to custom guild roles:** `add [@roleMention] [roleName]`

Roles added this way can be added / removed by all users using the non-elevated form of this command.

roleName | Custom name of the role, will show up in `.d role list`

***

**Remove role from custom guild roles:** `add [@roleMention] [roleName]`

