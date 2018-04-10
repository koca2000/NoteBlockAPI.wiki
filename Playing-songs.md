## SongPlayer types
There are 3 types of SongPlayer:
* [RadioSongPlayer](#radiosongplayer)
* PositionSongPlayer
* NoteBlockSongPlayer

### RadioSongPlayer
Play song for all added players no matter where they are.

    Song song; // Preloaded song
    // Create RadioSongPlayer.
    RadioSongPlayer rsp = new RadioSongPlayer(song);
    // Add player to SongPlayer so he will hear the song.
    rsp.addPlayer(Player);
    // Start RadioSongPlayer playback
    rsp.setPlaying(true);