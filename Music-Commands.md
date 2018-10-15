# Music Commands

Currently only supports YouTube and [LISTEN.moe](https://listen.moe) streams.

|Commands|Usage|
|--------|-----|
|`join`| The starting point of Kashima's Player, makes her join the voice channel where you are in.|

## Music Player
|Commands|Usage|
|--------|-----|
|`play`| Plays a particular YouTube link to your Discord voice channel. Playlists and Search are supported. *See Note 1* & *Note 5*|
|`skip`| Skips the current song and plays the next in queue. *See Note 2* & *Note 4*|
|`stop`| Stops the music and removes all the songs from queue. *See Note 2* & *Note 4*|
|`voteskip`| Lets the users to vote, then skip the Current Song if they are in favor of skipping it.|
|`votestop`| Lets the users to vote, then stop the Music Player if they are in favor of stopping it.|
|`pause`| Pauses the Playback of the Music Player.|
|`resume`| Resumes the Playback of the Music Player.|
|`repeat`| Repeats the Playback of the Now Playing in the Music Player.|
|`unrepeat`| Removes the Repeated Playback of the Now Playing in the Music Player.|
|`bassboost`| Used to boost the Bass of Kashima's Player (Only Works for Music Player for Now).|
|`playing`| Shows more details about the Current Song Playing.|
|`queue`| Shows the queued music and the Now Playing on your server.|
|`shuffle`| Shuffles the queue, except the Now Playing and the song after it. *See Note 3* & *Note 4*|

## LISTEN.moe Radio
|Commands|Usage|
|--------|-----|
|`playmoe`| Lets Kashima stream the Internet Radio, [LISTEN.moe](https://listen.moe).|
|`stopmoe`| Stops the [LISTEN.moe](https://listen.moe) stream, given that you are the one that invoked it. Kashima also auto-leaves if no one is in the voice channel. *See Note 3*|
|`npmoe`| Shows you the Now Playing Song of [LISTEN.moe](https://listen.moe), Depending on the radio you specified in `playmoe`.|

## Notes:
### Note 1
>Youtube Links, Mobile Youtube Links are supported and can be added to Queue.
>For search, just use `play searchterm`.

### Note 2
>Kashima's Music is revamped. You can only skip the songs you added and the Admins with Permission `Manage_Messages` can skip all the songs while the stop is limited to admins only, that also has the Permission `Manage_Messages`.

>Kashima will leave automatically after 60 secs of inactivity in the voice channel.

### Note 3
>The Shuffle Privilege is given to the one that requested the Now Playing Song on the Queue. But admins with permission `Manage_Messages` can shuffle the songs.

### Note 4
>If DJ Role is enabled, Kashima will ignore Note # 2 and Note # 3 even they have `Manage_Messages`. `More info in Per Server Configuration Commands`

### Note 5
>If binded to a channel, Kashima will never use the Music Player Outside of it. `More info in Per Server Configuration Commands`