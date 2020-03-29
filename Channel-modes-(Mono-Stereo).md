Since 1.5.0 you can choose a `ChannelMode` for `RadioSongPlayer`.

There are 3 possible types that implements `ChannelMode`:
* `MonoMode` - play song in center of player's head
* `MonoStereoMode` - play same `Note` twice with specified panning (`distance` property)
* `StereoMode` - play `Note` with panning specified in NBS file scaled by `maxDistance` property