# Music Commands

Supports Youtube, Soundcloud + Multiple Radio Stations.

## Music Player
|Commands|Usage|
|--------|-----|
|`play`| Plays a particular YouTube or Soundcloud link right in your Voice Channel. Search term is currently limited to Youtube only for now. *See Note 1* & *Note 4*|
|`skip`| Skips the current song and plays the next in queue. *See Note 1* & *Note 3*|
|`voteskip`| Lets the users to vote, then skip the Current Song if they are in favor of skipping it. *See Note 4*|
|`votestop`| Lets the users to vote, then stop the Music Player if they are in favor of stopping it. *See Note 4*|
|`pause`| Pauses the Playback of the Music Player. When music is paused, it will resume the music. *See Note 4* |
|`repeat`| Changes the repeat mode of the current playback. The arguments is as follows, 'one' will repeat the Now Playing song, 'all' will loop the whole queue and 'off' disables it. *See Note 4* |
|`queue`| Shows the queued songs in your server. *See Note 4* |
|`shuffle`| Shuffles the queue, except the Now Playing and the song after it. *See Note 3* & *See Note 4*|

## Internet Radio
|Commands|Usage|
|--------|-----|
|`radio`| Play's a specific internet radio station right in your Voice Channel. *See Note 4*|

## Internet Radio and Music Player Commands
|Commands|Usage|
|--------|-----|
|`volume`| Changes the volume of your playback. *See Note 4* |
|`stop`| Stops the music and removes all the songs from queue. *See Note 1* & *Note 3*|
|`eq`| Using this command without arguments will show your current EQ settings. '-m <band> <gain in percent>' will change the specifc band value. '-reset' will reset the eq to default. '-set' will apply the changes from -m. *See Note 4* & *See Note 5*|
|`playing`| Shows the Now Playing song of the queue. If used while playing a radio, shows the current track of the radio. *See Note 4*|

## Notes:

### Note 1
>Kashima's Music is revamped. You can only skip the songs you added and the Admins with Permission `Manage_Messages` can skip all the songs while the stop is limited to admins only, that also has the Permission `Manage_Messages`.

>Kashima will leave automatically after 60 secs of inactivity in the voice channel.

### Note 2
>The Shuffle Privilege is given to the one that requested the Now Playing Song on the Queue. But admins with permission `Manage_Messages` can shuffle the songs.

### Note 3
>If DJ Role is enabled, Kashima will ignore Note # 2 and Note # 3 even they have `Manage_Messages`. `More info in Per Server Configuration Commands`

### Note 4
>If binded to a channel, Kashima will never use the Music Player Outside of it. `More info in Per Server Configuration Commands`

### Note 5 
> About Bands, Band 0 is the lowest frequency, and increases up to the highest frequency which is 14. **Band 4** is the best for bass, **Band 7** is for vocals, **Band 8** is for echo/vocals, **Band 9** is for 1/2 part of vocals, **Band 10** is for 3/4 part of Vocals and **Band 13** is good for treble boost. Feel free to experiment with this.