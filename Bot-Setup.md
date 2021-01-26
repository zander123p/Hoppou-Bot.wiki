# Setting up Hoppou Bot in your server

This guide will assume you've already invited Hoppou Bot into your server and will guide you in how to setup the basic permission layout and commands.

## Part 1 - Permissions and Permission Groups
Hoppou Bot uses her own permission system to control her commands meaning that **all Discord related permissions will not work for her**.
To start setting up the permission system, we'll need to make a permission group. To do this simply run the following commands...
```
p!addpermissiongroup [group name] *
```

I'll make a group called admin
```
p!addpermissiongroup admin *
```

Notice that we use a '\*' at the end, this indicates to the bot that we want to give this permission access to **everything**.
Next we'll need some method to add the permission to a user; this can be done with either a role or directly but let's focus on the role for now...
```
p!setpermissionrole [group name] [@role]
```

I'll set my group to the role @admin
```
p!setpermissionrole admin @admin
```

This will ensure that anyone with the role @admin will have our admin permission group.

Now what about giving someone limited access to the bot? For that we'll need to look at the help command.
Using `p!help [command]` will give us information about the command we put in, this includes the permission we need to give someone.
Doing this for each command is great and all but there is a faster way by using wildcards! Remember that '\*' from the beginning? Well we can use it again to help us out!
```
p!addpermissiongroup moderators mod.*
```
Here I create a group with the permission `mod.*` which gives them access to **all moderation commands and events** but not to the rest of the bot.
Next we just set the role for the new group and our mods are complete!

A command to find all permission doesn't exist just yet but will likely be created at some point in the near future.

## Part 2 - Logs
Oke good job making it this far! Next we're moving on to the logs, using the command `p!listlogs` we can see all the available logs that the bot can use. Each log can be assigned to it's own channel or merged with another log's channel. Assigning a log to a channel goes the following way...
```
p!setlog #logs-player-joins 9
```
Notice the 9 at the end, this relates to an id of the log of the same type in this case it relates to the guildMemberAdd or member join event. All ids are found next to their name in the `p!listlogs` command so it should be pretty easy to find them.

## Part 3 - General Commands
You'll find all commands in the bot's own help command but here are some of the main commands...
```
p!addblacklist admin mod.purge
p!removeblacklist admin mod.purge
```
These commands will let you blacklist permissions from a group, mainly used with the wildcard if you don't want to give them a specific permission.
```
p!addpermission admin mod.kick
p!removepermission admin mod.ban
```
These commands are used to and remove permissions from permission groups.
```
p!setmuterole @muted
```
This command is needed to use the mute command.
```
p!listpermissiongroups
```
This command will let you see all the permission groups that are currently added to the server.