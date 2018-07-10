At this moment there is no way to make `SongPlayer` looping using one line. The only possible way is to handle SongEndEvent and set actual time to 0.

    @EventHandler
    public void onSongEnd(SongEndEvent e){
        SongPlayer sp = e.getSongPlayer();
        sp.setTick(-1);
        sp.setPlaying(true);
    }

### Warning
Do not use autodestroy if you want to use loop!