#
### 📻 Noticed board ###
26.3_0.0.71.0 is available for Distant Horizons and regular Fabric version. New Flashback and ReplayMod version!!! Voxy versions will release later. Have fun)

P.S: 1.20.1_0.0.60.0 is available too.

P.P.S: I've got power problems, so the update might take a little longer.

P.P.P.S: Add "-XX:+UseZGC" for 23-25+ Java. ZGC Garbage collector has better performance than G1 from older Java version..
#
- If you use MultiMC based launcher, I recommend install Java 22 by Oracle, Zulu, OpenJDK etc.  or Java 23+ (for example latest 25) by GraalVM and enable in settings "Skip compatibility checks". C2ME support this Java version and your fps may more stable.
- Btw, I run a [Ko-fi](https://ko-fi.com/noxtor7171) page where I sometimes post things like my shader config or beautiful screenshots.
- If you have stutters, freezers even without jumping of frame rate, try: Settings/General/Fullscreen: ON.
#

<details>
<summary>📌About updates</summary>

Every two-four weeks, I'm updating modpack. Why not every week? Cause in this time I can be testing and checking bugs, issues and updating more mods than after one week only. Also, I work on my another modpacks, so I need time for some recreation.

</details>


<details>
<summary>📒About topicality</summary>

If you want to have always fresh fixes, edits of configs, should: 

1) Backup your "config" folder.
   
2) Remove "config" folder in ".minecraft" before update modpack.
   
3) Update modpack in newer version.

If you have problems after remove this folder, just return this folder.

</details>

<details>
<summary>🎱About versions</summary>

I'm marking each version with unique numbers, letters, and tags. Here’s how I'm doing it. For example version 1.21.1_0.0.43.0_fabric_DH:

1.21.1 — Minecraft version 

0.0.43.0 — modpack version (last number is fix, hotfix or version with minor update)

fabric — loader

DH — version with Distant Horizons included.

</details>

<details>
<summary>🚨 Warning</summary>

Always make backup your saves. It's important!!!

</details>

#
Balanced modpack with optimization and support to all shaders and resource packs for Optifine.
Modpack based on [Vanilla Extension](https://modrinth.com/modpack/vanilla-extension), but without resource packs and some features, more universal. But if you want to use only optimization, that can use [Optimized Maxima](https://modrinth.com/modpack/optimized-maxima).

I work on it:

 # **📈Performance** #

I tried to pay special attention to performance, so I chose all the mods that seemed to me the best for this. In the future, I want to improve it even more. I am trying to remove mods that are not being used.
<details>
<summary>This list includes mods:</summary>

- [Sodium](https://modrinth.com/mod/sodium) ([by jellysquid3](https://modrinth.com/user/jellysquid3) and [IMS](https://modrinth.com/user/IMS))  - a modern rendering engine for Minecraft which greatly improves performance,
- [More Culling](https://modrinth.com/mod/moreculling) ([by FX](https://modrinth.com/user/FX)) - a mod that changes how multiple types of culling are handled in order to improve performance.
-  [C2ME](https://modrinth.com/mod/c2me-fabric) ([by ishland](https://modrinth.com/user/ishland) and [duplexsystem](https://modrinth.com/user/duplexsystem)) -  a Fabric mod designed to improve the chunk performance of Minecraft.
- [Sodium Extra](https://modrinth.com/mod/sodium-extra) ([by FlashyReese](https://modrinth.com/user/FlashyReese)) - features that shouldn't be in Sodium.
- [More Culling Extra](https://modrinth.com/mod/morecullingextra) ([by FX](https://modrinth.com/user/FX)) - a MoreCulling extension mod with smaller changes I don't want to put into MoreCulling. MoreCulling API example mod.
- [Lithium](https://modrinth.com/mod/lithium) ([by jellysquid3](https://modrinth.com/user/jellysquid3) and [2No2Name](https://modrinth.com/user/2No2Name)) - no-compromises game logic/server optimization mod.
- [ModernFix](https://modrinth.com/mod/modernfix) ([by embeddedt](https://modrinth.com/user/embeddedt)) - all-in-one mod that improves performance, reduces memory usage, and fixes many bugs. Compatible with all your favorite performance mods!
- [Exordium](https://modrinth.com/mod/exordium) ([by tr7zw](https://modrinth.com/user/tr7zw)) - render the GUI and screens at a lower framerate to speed up what's really important: the worldrendering.
- [Thread Tweak](https://modrinth.com/mod/threadtweak) ([by getchoo](https://modrinth.com/user/getchoo) and [devin](https://modrinth.com/user/devin)) - improve and tweak Minecraft thread scheduling. Fork of Smooth Boot for ≥1.20
- [BadOptimizations](https://modrinth.com/mod/badoptimizations) ([by thosea](https://modrinth.com/user/thosea)) - optimization mod that focuses on things other than rendering.
- [Bedrodium](https://modrinth.com/mod/bedrodium) ([by kirillirik](https://modrinth.com/user/kirillirik) and [VidTu](https://modrinth.com/user/VidTu)) - little optimization bedrock layer.
- [Clumps](https://modrinth.com/mod/clumps) ([by jaredlll08](https://modrinth.com/user/jaredlll08)) - clumps XP orbs together to reduce lag.
- [Dynamic FPS](https://modrinth.com/mod/dynamic-fps) ([by juliand665](https://modrinth.com/user/juliand665) and [LostLuma](https://modrinth.com/user/LostLuma)) - improve performance when Minecraft is in the background.
- [Enhanced Block Entities](https://modrinth.com/mod/ebe)
 ([by FoundationGames](https://modrinth.com/user/FoundationGames)) - reduce FPS lag with block entities, as well as customize them with resource packs.
- [Entity Culling](https://modrinth.com/mod/entityculling) 
 ([by tr7zw](https://modrinth.com/user/tr7zw)) - using async path-tracing to hide Block-/Entities that are not visible.
- [FastQuit](https://modrinth.com/mod/fastquit) 
 ([by KingContaria](https://modrinth.com/user/KingContaria)) - lets you return to the Title Screen early while your world is still saving in the background!
- [Faster Random](https://modrinth.com/mod/faster-random) ([by AnOpenSauceDev](https://modrinth.com/user/AnOpenSauceDev)
 and [Steveplays](https://modrinth.com/user/Steveplays)) - speeds up Minecraft's RNG system by 100X.
- [FerriteCore](https://modrinth.com/mod/ferrite-core) ([by malte0811](https://modrinth.com/user/malte0811)) - memory usage optimizations.
- [Get It Together, Drops!](https://modrinth.com/mod/get-it-together-drops) ([by bl4ckscor3](https://modrinth.com/user/bl4ckscor3)) - adds tags and configuration options for defining how dropped items should combine.
- [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast)
 ([by RaphiMC](https://modrinth.com/user/RaphiMC)) - speed up immediate mode rendering in Minecraft.
- [Krypton](https://modrinth.com/mod/krypton)
 ([by astei](https://modrinth.com/user/astei)) - a mod to optimize the Minecraft networking stack.
- [Ksyxis](https://modrinth.com/mod/ksyxis)
 ([by VidTu](https://modrinth.com/user/VidTu)) - speed up the loading of your world.
- [Memory Leak Fix](https://modrinth.com/mod/memoryleakfix) 
 ([by FX](https://modrinth.com/user/FX) and [KingContaria](https://modrinth.com/user/KingContaria)) - a mod that fixes random memory leaks for both the client and server.
- [Noisium](https://modrinth.com/mod/noisium) ([by Steveplays](https://modrinth.com/user/Steveplays)) - optimises worldgen performance for a better gameplay experience.
- [Raknetify](https://modrinth.com/plugin/raknetify) ([by ishland](https://modrinth.com/user/ishland)) - a Fabric mod / BungeeCord plugin that uses RakNet to improve multiplayer experience significantly under unreliable and rate-limited connections.
- [Remove Reloading Screen](https://modrinth.com/mod/rrls) ([by dima_dencep](https://modrinth.com/user/dima_dencep)) - makes resource packs load in the background, allowing you to do other things while waiting!
- [ServerCore](https://modrinth.com/mod/servercore) ([by Wesley1808](https://modrinth.com/user/Wesley1808)) - a mod that aims to optimize the minecraft server.
- [Staaaaaaaaaaaack (Stxck) ](https://modrinth.com/mod/staaaaaaaaaaaack) ([by frankV](https://modrinth.com/user/frankV)) - a mod made to merge dropped items beyond the vanilla stack limit while considering mod compatibility.
- [Too Many Players](https://modrinth.com/mod/tmp) ([by Feytox](https://modrinth.com/user/Feytox) and [DearFox](https://modrinth.com/user/DearFox)) - allows you to increase FPS with a large crowd of players.
- [Video Tape](https://modrinth.com/mod/videotape) ([by Anthus](https://modrinth.com/user/Anthus)) - fixes GPU-related memory leaks.
- [kennytvs-epic-force-close-loading-screen-mod-for-fabric](https://modrinth.com/mod/forcecloseworldloadingscreen) ([by kennytv](https://modrinth.com/user/kennytv)) - instantly closes the loading terrain screen on world changing and drastically reduces the resource pack loading screen duration.
- [lazy-language-loader](https://modrinth.com/mod/lazy-language-loader) 
([by chachy](https://modrinth.com/user/chachy)) - improves loading times when changing your language by only reloading the language instead of all the game resources!
- [FastAnim](https://modrinth.com/mod/fastanim) ([by Lunade_](https://modrinth.com/user/Lunade_)) - speeds up entity animation calculations!
  
</details>
 
  # **⚙️Bugfix** #

What about bugs? In most cases, they only bothered me, so I added mods to the modpack that fix most of them.
<details>
<summary>Bugs fixed in vanilla using:</summary>

- [Debugify](https://modrinth.com/mod/debugify) ([by isxander](https://modrinth.com/user/isxander)) - fixes Minecraft bugs found on the bug tracker.
- [VanillaIcecreamFix](https://modrinth.com/mod/vanillaicecreamfix) ([by repletsin5](https://modrinth.com/user/repletsin5)) - an updated version of Runemoro's VanillaFix and also ported to the latest version.
- [Model Gap Fix](https://modrinth.com/mod/modelfix) ([by MehVahdJukaar](https://modrinth.com/user/MehVahdJukaar)) - fixes gaps in Block Models and Item Models.
- [Server Pinger Fixer](https://modrinth.com/mod/serverpingerfixer) ([by JustAlittleWolf](https://modrinth.com/user/JustAlittleWolf)) - improves pinging speed of the multiplayer server list.

</details>

# **🪸Some useful features** #

<details>
<summary>Spoiler</summary>

- [Controlify](https://modrinth.com/mod/controlify) - adds controller support to Minecraft!

</details>

# **🎨Optifine Features** #

Many resource packs use optifine functions for variable mobs, items and blocks - these are all in my modpack. Also support for shaders, high resolution screenshots, animated textures, dynamic light, zoom and much more.

<details>
<summary>All list for it:</summary>

- [Animatica](https://modrinth.com/mod/animatica) - a mod implementing the OptiFine/MCPatcher animated texture format.
- [CIT Resewn](https://modrinth.com/mod/cit-resewn) - re-implements MCPatcher's CIT (custom item textures from optifine resource packs).
- [Capes](https://modrinth.com/mod/capes) - lets you use capes from OptiFine, LabyMod and other cape mods.
- [Continuity](https://modrinth.com/mod/continuity) - a Fabric mod that allows for efficient connected textures.
- [FabricSkyboxes](https://modrinth.com/mod/fabricskyboxes) - allows resource packs to define custom skyboxes.
- [Fabrishot](https://modrinth.com/mod/fabrishot) - take insanely large screenshots because why not.
- [Iris Shaders](https://modrinth.com/mod/iris) - a modern shaders mod for Minecraft intended to be compatible with existing OptiFine shader packs.
- [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) - a dynamic lights mod for Fabric.
- [RyoamicLights](https://modrinth.com/mod/ryoamiclights) - LambDynamicLights unofficial architectury port. A dynamic lights mod for Minecraft.
- [OptiGUI](https://modrinth.com/mod/optigui) - custom inventory GUIs on Fabric&Quilt with OptiFine resource pack support&many more features.
- [Zoomify](https://modrinth.com/mod/zoomify) - a zoom mod with infinite customizability.
- [[EMF]Entity Model Features](https://modrinth.com/mod/entity-model-features) - EMF is an, OptiFine format, Custom Entity Model replacement mod available for Fabric and Forge.
- [[ETF]Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures) - emissive, Random & Custom texture support for entities in resourcepacks just like Optifine but for Fabric.

</details>

Also, I won't support 1.20.2, 1.20.4, 1.20.6, 1.21, 1.21.1, 1.21.3, 1.21.4, 1.21.5, 1.21.6, 1.21.7, 1.21.8, 1.21.9 and 1.21.11. Because they have some problems with Quilt, Forge and NeoForge and devs less update mods for them. 1.20.6 has some problems with performance. Please, use 1.20.1 or 1.21.11+. Furthermore, It's hard for me to update so many versions (understand me).
