NoteBlockAPI provides several event you can handle.

## SongEndEvent
Fired when song player goes to end of song.

    @EventHandler
    public void onSongEnd(SongEndEvent e){
        SongPlayer sp = e.getSongPlayer(); //Gives you SongPlayer
        Song s = sp.getSong();             //Gives you player Song
    }