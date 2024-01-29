# Set the sidebar

To the sidebar, you first have to adjust it's settings via the `SidebarBuilder` and then add it using `SidebarUtil#setSidebar`:
```java
// Choose the lines
List<String> lines = Arrays.asList(
    "§eYour balance:", // you can use color codes
    "§7⇒ §6%balance%" // you can use placeholders, but you have to replace them yourself (see below)
);

// Create the builder
SidebarBuilder builder = new SidebarBuilder(
    "§dexample.com"
    lines
);

// to dynamically change the content, use content modifiers
// use the general modifier if all player see the same lines
builder.setGeneralModifier(lines -> {
    // some replacement code
    return lines;
});
//use the player modifier if the lines differ from player to player
builder.setPlayerModifier((player, lines) -> {
    String balance = String.valueOf(/*get the players' money*/);
    return lines.stream().map(line -> line.replace("%balance%", balance)).collect(Collectors.toList());
});

// here you can call optional methods of the builder to further adjust the settings for your sidebar
// see the javadoc for explanation of the methods

// add the sidebar
SidebarUtil.setSidebar(builder.build());
```

# Remove the sidebar

To remove the sidebar, all you have to do is call `SidebarUtil#removeSidebar`.
The sidebar will automatically be removed for all players.

# Update the sidebar

You can update the sidebar by calling `SidebarUtil#updateSidebar`.
This will call the content modifiers and send the new (individual) lines to the players. 