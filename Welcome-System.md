# Welcome System
## What Is It?
The welcome system is a way for the bot to 'welcome' a new user to the server. This specific system is setup to welcome new users when they receive a specific role.

## How Do I Set It Up?
The welcome system requires a `welcome message`, `welcome channel` and `newcomer role` to be setup in order to function. Setting these up requires using the following commands: `setWelcomeMessage`, `setWelcomeChannel` and `setNewcommerRole`
```
p!setWelcomeMessage <Message>
```
The message to be sent in the welcome channel when a user is being welcomed.
Can use '<@user>' in place of the member that joined, '<@server>' in place of the server name and '<@count>' to add the number of people in the server with the respective ordinal indicator (st, nd, rd, th).

```
p!setWelcomeChannel <Channel>
```
The channel to send the welcome message into.
Can use the id or \# for it.

```
p!setNewcommerRole <Role>
```
Used to setup the role to indicate a new user joining.
Can use '@roleName' or id.

## How Do I Remove It?
Currently there is no way to remove it however this will be coming as soon as I find a good way to go about it.