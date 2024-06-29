<h1 align=center>Minecraft Server Selection</h1>

_You should know what you need, rather than blindly choosing the Minecraft Server that looks better, because it may bring you more trouble._

There are several scenarios here:
- Small number of players. Vanilla support required => Fabric or Vanilla, maybe Leaf or Leaves
- Small number of players. No Vanilla support required => Paper, Purpur, Pufferfish
- There are many players and they are scattered. No Vanilla support required => Folia
- There are many players and they are scattered. Vanilla support required => Luminol or LevelBukkit (what?)
- There are more players and they are densely packed. No Vanilla support required => ShreddedPaper

These recommendations are based on the assumption that the CPU has high single-core performance. For Folia and its forks, such as Luminol and LevelBukkit, you need to have at least 16 high-performance physical cores to maximize all its performance. When it is lower than 8, you should not use Folia, and you should upgrade your CPU.

ShreddedPaper is suitable for scenes with dense player density, and Folia can't do anything about it. However, ShreddedPaper's tps reduction is global, so you need to decide carefully.

<h2 align=center>Plugin Compatibility</h2>
First of all, Vanilla has nothing. I strongly do not recommend you to use those mods or servers that mix Fabric/Forge and Bukkit, or mods that claim to be able to share the Fabric ecosystem on Forge (or vice versa). They may have serious consequences.

In Bukkit, most plugins are backwards compatible, meaning that you generally don't need to update them, which is good. Unless they use reflection or nms.

Most Bukkit server plugins are compatible with each other, except for:

- Plugins developed based on the Paper API. These are incompatible with Spigot servers.
- A plugin that uses a proprietary API provided by a server.
- Plugins that do not provide compatibility for Folia. Most of them cannot run directly on Folia.
- ShreddedPaper has Folia plugin compatibility, but if a plugin does not support Folia or ShreddedPaper, it is likely to not work properly.

<h2 align=center>Test data</h2>

A test data of ShreddedPaper, the picture comes from [ShreddedPaper Discord server](https://discord.com/channels/937309618743427113/1223294552199401543/1255310717096165508), if you need our test, you can check it in README

![](https://cdn.discordapp.com/attachments/1223294552199401543/1255310716924334152/image.png?ex=66809f35&is=667f4db5&hm=7f6983cf99752f788b5a9cefb42ef779f5fc4442c30e5136f7cf7e3b4452c61f&)
