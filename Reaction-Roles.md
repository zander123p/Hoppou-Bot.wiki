# Reaction Roles

## What Are They?
Reaction roles are a simple method for letting your server members add and remove roles from themselves without needing an administrator or someone with power to give them such role.

## How Do I Set Them Up?
Setting up reaction roles are fairly simple; the main commands are `addReactionRole` and `removeReactionRole`, please note that `removeReactionRole` will clear **all** reaction roles on a message.
The method for setting up a reaction role goes the following way
```
p!addReactionRole <Message ID> <Role ID> <Emoji>
```
We can get the message id via right-clicking a message in [developer mode](https://discordia.me/en/developer-mode), next we need to ping the role (@role) and finally we add an emoji at the end.
All together it should look something like this
```
p!addReactionRole 812328696878596166 @Nekos 😆
```

## Removing A Reaction Role
Removing a reaction role is as simple as using the `removeReactionRole` command; an additional reminder that this will wipe **all** reaction roles from a message
```
p!removeReactionRole <Message ID>
```