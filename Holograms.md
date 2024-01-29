# Create a hologram

To create a hologram, you first have to adjust it's settings via the `HologramBuilder` and then add it using `HologramUtil#addHologram`:
```java
// Choose the lines
List<String> lines = Arrays.asList(
    "§a§lServer Stats", // you can use color codes
    "§2Online players: %players%" // you can use placeholders, but you have to replace them yourself (see below)
);

// Create the builder
HologramBuilder builder = new HologramBuilder(
    "myhologram", // unique identifier to easily remove the hologram if needed
    lines,
    new Location(Bukkit.getWorld("world"), 0, 70, 0), // location of the top line of the hologram
);

// to dynamically change the content, use content modifiers
// use the general modifier if all player see the same lines
builder.setGeneralModifier(lines -> {
    String players = String.valueOf(Bukkit.getOnlinePlayers().size());
    return lines.stream().map(line -> line.replace("%players%", players)).collect(Collectors.toList());
});
//use the player modifier if the lines differ from player to player
builder.setPlayerModifier((player, lines) -> {
    // Some replacement code
    return lines;
});

// here you can call optional methods of the builder to further adjust the settings for your holograms
// see the javadoc for explanation of the methods

// add the hologram
HologramUtil.addHologram(builder.build());
```

# Remove a hologram

To remove a hologram, all you have to do is call `HologramUtil#removeHologram`:
```java
HologramUtil.removeHologram("myhologram"); // you have to use the earlier defined identifier here
```
The Hologram will automatically be removed for all players.

# Update holograms

You can update a hologram by calling `HologramUtil#updateHologram`. This will call the content modifiers and send the new (individual) lines to the players:
```java
HologramUtil#updateHologram("myhologram"); // you have to use the earlier defined identifier here
```

Alternatively, you can also call `HologramUtil#updateHolograms` which will update all holograms.

# Identifier methods

You can also check if a hologram with a specific identifier exists using `HologramUtil#isHologram` or get a set of all identifiers using `HologramUtil#getHologramIdentifiers()`.