<h1 align=center>Minecraft Server Selection</h1>

_You should know what you need, rather than blindly choosing the Minecraft Server that looks better, because it may bring you more trouble._

There are several scenarios here:
- Small number of players. Vanilla support required => Fabric or Vanilla, maybe Leaf or Leaves
- Small number of players. No Vanilla support required => Paper, Purpur, Pufferfish/Pufferfish+
- There are many players and they are scattered. No Vanilla support required => Folia
- There are many players and they are scattered. Vanilla support required => Luminol or LevelBukkit (what?)
- There are more players and they are densely packed. No Vanilla support required => ShreddedPaper

These recommendations are based on the assumption that the CPU has high single-core performance. For Folia and its forks, such as Luminol and LevelBukkit, you need to have at least 16 high-performance physical cores to maximize all its performance. When it is lower than 8, you should not use Folia, and you should upgrade your CPU.

ShreddedPaper is suitable for scenes with dense player density, and Folia can't do anything about it. However, ShreddedPaper's tps reduction is global, so you need to decide carefully.

<h2 align=center>About CPU</h2>
You should not run any Minecraft server on hardware with weak single-core performance, although you may be using Folia or ShreddedPaper, as this will cause persistent tick lag. Even ShreddedPaper cannot guarantee to maintain a nice TPS under such a CPU.

If the number of players is small (< 30), you can use an Intel Core processor. If the number of players exceeds this, it is recommended to use an AMD high-frequency CPU with more than 6 physical cores (6-core CPU is not recommended). This is assuming that you are using a multi-threaded server such as Folia and ShreddedPaper. If you are not using such a server, you can directly pursue a higher single-core frequency, because other Minecraft servers basically cannot make good use of 4 or more physical cores.

Recommended CPU hardware specifications:
- 4.0Ghz (No performance-intensive content? You can lower the frequency appropriately, but don't go below 3.4Ghz)
- 6 Core+ (Not using a multithreaded server like Folia or ShreddedPaper? Then you can reduce the number of CPU cores appropriately)
- Supports SIMD (Avx instruction set is only available on Vine, LevelBukkit, Pufferfish and some other servers, so this is optional)

<h2 align=center>About the choice of operating system</h2>
<b>Warning: You should not blindly pursue an operating system you are not familiar with without knowing it completely, as it may cause you a lot of trouble, and you must always be prepared to search for answers in search engines and communities.</b>

<h2 align=center>My server started lagging!!!</h2>
First, you need to understand that there are many factors that can cause server lag in Minecraft, such as a low-performance CPU, redstone devices, some bugs, or a very old loop that Mojang has not modified for many years.

When these problems occur, you should start troubleshooting them one by one, such as using Spark or other tools, instead of blindly shouting in issues or communities, "My server suddenly slows down, help!"

<h2 align=center>Plugin Compatibility</h2>
First of all, Vanilla has nothing. I strongly do not recommend you to use those mods or servers that mix Fabric/Forge and Bukkit, or mods that claim to be able to share the Fabric ecosystem on Forge (or vice versa). They may have serious consequences.

In Bukkit, most plugins are backwards compatible, meaning that you generally don't need to update them, which is good. Unless they use reflection or nms.

Most Bukkit server plugins are compatible with each other, except for:

- Plugins developed based on the Paper API. These are incompatible with Spigot servers.
- A plugin that uses a proprietary API provided by a serve.
- Plugins that do not provide compatibility for Folia. Most of them cannot run directly on Folia.
- ShreddedPaper has Folia plugin compatibility, but if a plugin does not support Folia or ShreddedPaper, it is likely to not work properly.
