# Set the tablist

To set the tablist, you have to set a tablist provider. That provider will be called every time the tablist needs to be updated (e.g. when a player joins):
```java
TablistUtil#setTablistProvider(players -> {
    List<String> ranks = /* your ranks */;
    List<TablistGroup> groups = new ArrayList<>();

    for (String rank : ranks) {
        ChatColor color = /* get rank color */;
        String prefix = /* get rank prefix */;
        String suffix = /* get rank suffix */;
        TeamOptions options = new TeamOptionsBuilder()
            // please note that in older versions this has no effect on the player name,
            // you have to change the color via the final color of the prefix
            .setColor(color) 
            .setPrefix(prefix)
            .setSuffix(suffix)
            .build();

        List<Player> players = /* get players that have this rank */;
        
        groups.add(new TablistGroup(
            rank, // the identifier of the tablist group, used to minimize the amount of packets that need to be sent
            options,
            players.stream().map(Player::getName).collect(Collectors.toList()), // Minecraft only uses player names for the tablist
            false // whether or not you want the players to be ordered alphabetically (false) or manually via the order in the list (true)
        );
    }
    
    return groups;
});
```

# Remove the tablist

To remove the tablist, all you have to do is call `TablistUtil#removeTablistProvider`.
The tablist customizations will automatically be removed for all players.

# Update the tablist

To manually update the tablist, all you have to do is `TablistUtil#updateTablist`.