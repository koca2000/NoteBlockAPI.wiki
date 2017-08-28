# How to use
## Install as dependency
Add this to your maven pom:

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependency>
        <groupId>com.github.koca2000</groupId>
        <artifactId>NoteBlockAPI</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>

Now add this line to your plugin.yml: `depend: [NoteBlockAPI]`

If is NoteBlockAPI only optional dependency use: `softdepend: [NoteBlockAPI]` and check if is present in onEnable function:

    boolean NoteBlockAPI = true;
    if (!Bukkit.getPluginManager().isPluginEnabled("NoteBlockAPI")){
        getLogger().severe("*** NoteBlockAPI is not installed or not enabled. ***");
        NoteBlockAPI = false;
        return;
    }
