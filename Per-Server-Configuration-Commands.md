Misc Commands

>Note: These commands need `Manage_Server` permission to work.

## Commands
|Commands|Usage|
|--------|-----|
|`prefixset`| Kashima will change the prefix according on what you want.|
|`afkset`| Kashima will set whether the AFK Module will be on/off in a server.|
|`invitebusterset`| Turns off or Modify the level of the Invite Buster. |
|`privatelogset`| Sends kick or ban related logs on the specified channel. |
|`publiclogset`| Allows you to turn off or configure the channel for Mod-Logs. |
|`welcomeset`| Allows you to turn off or configure the channel for Welcome Messages. A channel mention for Channel based welcome, or the keyword 'direct' if you want Direct Message based welcome. |
|`welcomemsg`| Kashima will let you specify what would be the Welcome Message in the server . Either a String or Embed_(See note 2)_. |
|`msglogset`| Allows you to turn off or configure the channel for Message Logs. |
|`memberlogset`| Sends member related logs (New Member, Member Left, Nickname Change and Role add / remove) to the specified channel. |
|`misclogset`| Sends user related logs (Username Change, Discrim Change and Profile Picture Change) to the specified channel. |
|`starboard`| Sets the settings for your Starboard setup. _(See note 5)_ |
|`suggest`| Not yet available. Please do not use this command. |
|`musicbind`| Kashima will bind her Music Player on a Channel. _(See note 4)_|
|`musicdj`| Kashima will set the Music Player mode on your Server, More info on Notes. _(See note 4)_|
|`musicvoteset`| Kashima will set the Music Player's Minimum Votes on your Server. _(See note 4)_|
|`lewdset`| Kashima will set the Lewd Commands Settings on your server, More info on Notes. _(See note 4)_|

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

{@user} will be the mention of the user joined ~

{guild} will be your Discord's Server name ~

{count} will be the new user count after the member has joined ~

{user} will be the username of the user that joined, but without mention ~
```

### Example
Hi {@user} welcome to our Guild, {guild}, This is Kashima, gives you a warm welcome. We now have {count} Members thanks to {user} !

### Output
Hi ``@Saya`` welcome to our Guild, ``FleetGirls Collection``. This is Kashima, gives you a warm welcome. We now have ``500`` Members thanks to ``Saya#0113`` !

> Important: 
>
> With the newest update, you need to specify whether you want the welcome message as a simple text message or an embed. Either `string` or `embed` must be put before the welcome message, or else it simply won't work.

##### Some real life examples:

* **Embed:** 

  ![embed](https://raw.githubusercontent.com/Deivu/Kashima/master/res/embed.png)

* **String:**

  ![string](https://raw.githubusercontent.com/Deivu/Kashima/master/res/string.png)

## Note 3:

Kashima automatically ignores bot messages on Message Logging.

## Note 4:
``musicbind <channelmention or reset>`` Mention the channel where you want her to bind the music. Reset will remove the bind.

``musicset <on|off|@RoleMention>`` On will recognize those who have Manage Messages Permission as Admin. Role Mention will set the DJ role to a role. Off is Unrestricted Usage.

``musicvoteset <1 - 10>`` Specifies the Minimum votes for Vote skip and stop commands.

``lewdset <on|off|channelmention>`` Specifies the lewd commands availability. Off will disable it, On will enable it to any NSFW Channel, Channel Mention will bind it on a single channel.

`starboard <set [Channel name / mention]> | <starcount [Number]>` Specifies the channel for starboard and the star count needed for a message to be sent there.

> Example: `starboard set #starboard` will change the starboard channel to `#starboard`, and `starboard starcount 5` will make sure that a message will be sent to starboard only if the message gained 5 stars. 