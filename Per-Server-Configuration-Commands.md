# Misc Commands
>Note: These commands need `Manage_Server` permission to work.

## Commands
|Commands|Usage|
|--------|-----|
|`prefixset`| Kashima will change the prefix according on what you want.|
|`afkset`| Kashima will set whether the AFK Module will be on/off in a server.|
|`invitebuster`| Kashima will set whether the Invite Buster Module will be on/off in a server.|
|`invitebusterlv`| Kashima will set the Level of the Invite Buster Module (Level 1 - 3) _(See note 1)_.|
|`modlogset`| Kashima will set whether to turn the Mod-Log Module on/off in the server.|
|`modlogch`| Kashima will set the mod-log channel depending on what channel you want.|
|`welcomeset`| Kashima will set whether to turn the Welcome Module on/off in a server.|
|`welcomech`| Kashima will set the Welcome Channel depending on what channel you want.|
|`welcomemsg`| Kashima will let you specify what would be the Welcome Message in the server _(See note 2)_.|
|`msglogset`| Kashima will set whether to turn on her Message Logger Module on/off in the server.|
|`msglogch`| Kashima will set the Message Logger Channel depending on what channel you want. _(See note 3)_|
|`musicbind`| Kashima will bind her Music Player on the Channel you Mentioned, so it will be only used there. Reset will remove the Bind. _(See note 4)_|
|`musicset`| Kashima will set the Music Player mode, where in off is free for all Music Player, on will restrict & check the User is he/she has Manage Messages Permssions to use the DJ Functions of the Music or a Role Mention to specify what role you want as the DJ ROLE _(See note 4)_|
|`musicvoteset`| Kashima will set the Music Player's Minimum Votes on Vote Skip & Stop of the Music Player. _(See note 4)_|
|`lewdset`| Kashima will set the Lewd Commands to, on to enable it to any NSFW marked channel, off to disable all the Lewd Commands whether it is a NSFW Channel, or a Channel Mention to lock the Lewd Commands to a certain NSFW Channel. _(See note 4)_|

# Notes:

## Note 1:
```
Invite Buster Levels

Level 1 = Delete the Invite link, with a message mentioning that user not to send Invite Links

Level 2 = Delete the Invite Link then Kick that User.

Level 3 = Delete the Invite Link then Ban that User.
```
> Kick and Bans in Invite Buster supports Mod-Log if Mod-Log is enabled on your server, Kashima will send it there.

>Kashima will Kick / Ban anyone that has Lower Role than her or those who don't have the permission ``Manage Messages``.

## Note 2:
```
Welcome Message Options

{user} will be the mention of the user joined ~

{guild} will be your Discord's Server name ~

{count} will be the new user count after the member has joined ~

{userw/omention} will be the username of the user that joined, but without mention ~
```

### Example
Hi {user} welcome to our Guild, {guild}, This is Kashima, gives you a warm welcome. We now have {count} Members thanks to {userw/omention} !

### Output
Hi ``@Saya`` welcome to our Guild, ``FleetGirls Collection``. This is Kashima, gives you a warm welcome. We now have ``500`` Members thanks to ``Saya#0113`` !

## Note 3:
Kashima automatically ignores bot messages on Message Logging.

## Note 4:
``musicbind <channelmention or reset>`` Mention the channel where you want her to bind the music. Reset will remove the bind.

``musicset <on|off|@RoleMention>`` On will recognize those who have Manage Messages Permission as Admin. Role Mention will set the DJ role to a role. Off is Unrestricted Usage.

``musicvoteset <1 - 10>`` Specifies the Minimum votes for Vote skip and stop commands.

``lewdset <on|off|channelmention>`` Specifies the lewd commands availability. Off will disable it, On will enable it to any NSFW Channel, Channel Mention will bind it on a single channel.