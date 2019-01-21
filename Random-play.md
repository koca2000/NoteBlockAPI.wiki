Since 1.2.5 random mode can be enabled for `SongPlayer`. When enable at the end of each song `SongPlayer` randomly choose another one from playlist that was not played yet. If `SongPlayer` has `RepeatMode.ALL` after all songs are played it choose from all songs in `Playlist`.

    sp.setRandom(true); // sp is your SongPlayer