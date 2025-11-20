# What Are Libraries
Libraries are scripts that extend the functionality of the game. They run with the highest priority, executing before any mod scripts are loaded and are almost always loaded. Mods can depend on these libraries to build more complex mods. Some examples:<br>
1. Yakuza 5 Co-op, which depends on the Y5Lib library, which provides a C# API for Yakuza 5.
2. Like A Brawler 8, which depends on the DELib library, which provides a C# API for Like a Dragon 8.
3. Yakuza 3/4 moveset mods, which may depend on OgreCommand library, which unhardcodes Fighter Command data from those games.

# Using Libraries
Your mod can depend on libraries by including the GUID in `mod-meta.yaml`. These libraries will be installed automatically when the mod is installed, without the library being bundled with the mod.
An example of this from the mod meta of the Yakuza 5 Co-op mod:
`Dependencies: 79f1ce9b-e09c-447a-a3e8-a36ce886e1b0`<br><br>
The line above makes it clear that the mod depends on Y5Lib. Dependencies are separated by `;`

# Creating Libraries
While the libraries list available to you when you open the "Libraries" tab in the game is controlled by the Shin Ryu Mod Manager repositories, you can still make your own library (and even contact us in the future so we can add it to the list).
1. Get a GUID for your library
2. Create a folder with it named as the GUID.
3. Create a folder inside that and put your scripts inside.<br>
Example:<br>
`srmm-libs\62d185f2-0d10-42d0-955c-67bf5f757994\DE Library\Init.asi`
