# Arisen Gameplay Guide

![](https://raw.githubusercontent.com/aljoxo/Arisen/main/Media/Arisen_Banner_with_Logo.png)

> *You thought to reject me, and yet here you are. Your journey towards enlightenment has finally led you here, to my realm, as I knew it would.*

## Initial Setup

Before reading this guide, please follow the [readme](https://github.com/aljoxo/Arisen/blob/main/README.md) as it will answer the vast majority of technical questions related to getting the list setup and running. It also has information regarding customizing certain aspects of the list via the MCM menus. Note that this list is meant to be played in 3rd Person.

### Skryim Unbound Reborn
> *So you are the one the tides of fate carried here to stop this trangression.*

Press `Enter` to start character generation and to get the popup box if you want to "Swap Gear" or choose to "Stay Here" after creating your character. On top of the chest to your left there will be a free Vanity Mirror, it is suggested that you pick it up before leaving if you wish to customize your character at any point during your playthrough (if you miss it here, then it can be crafted at a tanning rack later).

## Gameplay - Combat
> *One of you must fall. Let it be your opponent.*

### The Foundations

 - [ADXP | MCO](https://www.skyrim-guild.com/distars-mods/adxp-mco) is the core framework mod in the list. ADXP takes the modern approach to Skyrim's Combat, introducing movement lock and adding attack commitment. [SCAR](https://www.nexusmods.com/skyrimspecialedition/mods/72014) is utilized to allow NPCs to properly utilize combos within MCO's framework. To view what animations are used within the list, check out the Animation Documentation [here](https://github.com/aljoxo/Arisen/blob/main/Documentation/Animation%20Documentation.md).  
 - [True Directional Movement](https://www.nexusmods.com/skyrimspecialedition/mods/51614) massively overhauls the 3rd person experience, allowing the player to move and attack in any direction, includes a custom target lock feature, and many other miscellaneous improvements. [SmoothCam](https://www.nexusmods.com/skyrimspecialedition/mods/41252) provides a highly configurable third-person camera framework to further improve and modernize 3rd person gameplay.  
 - [DMCO](https://www.skyrim-guild.com/distar/mods/dmco) is the Dodge mod of choice. Using custom animations and sounds. The keybind is configurable via the Dodge Framework MCM menu, and by default is set to `Left Alt`.  
 - [Precision](https://www.nexusmods.com/skyrimspecialedition/mods/72347) and [Precision Creatures](https://www.nexusmods.com/skyrimspecialedition/mods/74887) are used to solve the age long problem of hit cones in skyrim, making it so that collision is based on the mesh of the actors rather than the controller's colliders. Leading to a more consistent gameplay feel.  
 - [One Click Power Attack](https://www.nexusmods.com/skyrimspecialedition/mods/60878) separates the Light and Heavy (or Power) attack binds, allowing you to more easily chain combos. The keybind for Power attacks is configurable via the `OneClickPowerAttack.ini` file, and by default is set to `V`.  
 - [Dual Wield Block](https://www.nexusmods.com/skyrimspecialedition/mods/58548) allows you to block as a spellsword. The keybind is configurable via the MCM menu, and by default is set to `B`.  

### New Mechanics

You will quickly notice that Arisen is not the Skyrim that you once knew, and in conjunction with the frameworks above, many mods are used to improve upon the Combat experience.
 - [Valhalla Combat](https://www.nexusmods.com/skyrimspecialedition/mods/64741) is the main combat mod of the list and is responsible for features like timed blocking, projectile parrying, the stamina management system, and much more. Many of these features can be tweaked via the MCM menu.
     - **Key mechanics to note**:  
         - **Exhaustion** is a new system in Valhalla, when your stamina reaches 0 you will enter a phase of exhaustion in which melee attacks deal 50% less damage until Stamina is fully regenerated. Successful light attacks regenertate stamina, light attacks that fail to hit an actor will instead **drain** stamina.  
         - Blocking now costs Stamina, once an actor's Stamina is depleted, blocking will cost Health.  
         - Blocking Projectiles (Spells & Arrows) costs Magicka, once an actor's Magicka is depleted, blocking projectiles will cost Health.  
         - **Timed Blocks** can be achieved by pressing the block button within 0.3 seconds of being hit, timed blocks consume half as much stamina as normal blocks.  
         - **Perfect Timed Blocks** can be achieved by pressing the block button within 0.15 seconds of being hit, perfect timed blocks will fully refill your stamina bar and stagger the attacker.  
         - **Tackle** can be performed by pressing the block button during a Power Attack animation, tackle will grant 0.2 seconds of invulnerability after activated.  
 - [Elden Parry](https://www.nexusmods.com/skyrimspecialedition/mods/70240) allows you to parry attacks by pre-emptively bashing an enemy before they hit you. Light bashes will also no longer deal any damage or stagger your opponents, but they do cost stamina.
 - [POISE](https://www.nexusmods.com/skyrimspecialedition/mods/72653) and [Poisebreaker](https://www.nexusmods.com/skyrimspecialedition/mods/74032) combine to cover the core of the stagger and knockback system within the list. 
 - [Block Enchantments](https://www.nexusmods.com/skyrimspecialedition/mods/60833) and [Paulicus Poison Block](https://www.nexusmods.com/skyrimspecialedition/mods/51046) will improve the blocking experience by allowing the player (and NPCs) to block previously unblockable effects.
 - [Action Based Projectiles](https://www.nexusmods.com/skyrimspecialedition/mods/54611) and my personal tweaks will make spells and arrows feel more balanced and dodgeable. Allowing for more interesting gameplay.
 - [Archery Gameplay Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/24296) and [Bow Charge Plus](https://www.nexusmods.com/skyrimspecialedition/mods/59124) seek to provide some new gameplay benefits for Archery and Marksmanship focused gameplay. You can learn more about these mods on their mod pages.
 - [Conduit](https://www.nexusmods.com/skyrimspecialedition/mods/58023) allows you to temporarily infuse your weapon, granting a clean interaction between spell and blade.
 - [Thu'um](https://www.nexusmods.com/skyrimspecialedition/mods/50559) implements attack commitment and unique animations for shouts.
 - [ZUPA](https://www.nexusmods.com/skyrimspecialedition/mods/45182) and [Smart Optimal Salves](https://www.nexusmods.com/skyrimspecialedition/mods/42402) improve potion gameplay by adding animations for drinking potions (for both player and npc) and providing an easy keybind, changeable via MCM. (Default: `F`)

### AI and Enemies

Enemies have been drastically improved in Arisen to try and create a more engaging gameplay experience.
 - [Know Your Enemy](https://www.nexusmods.com/skyrimspecialedition/mods/13807) adds a trait based system to edit the resistances and weaknesses of creatures and armors, incentiving the player to seek out creative ways of dealing with certain enemies. I would suggest reading the mod page to learn more.
 - A tweaked version of [Arena](https://www.nexusmods.com/skyrimspecialedition/mods/33487) reworks the encounter zones across Skyrim to be more consistent dependent on the types of enemies you expect to face.
 - [Ultimate Combat](https://www.nexusmods.com/skyrimspecialedition/mods/17196) and [Ultimate Dragons](https://www.nexusmods.com/skyrimspecialedition/mods/26374) makes fighting creatures, such as Draugr, Falmer, Centurions, and Dragons (duh) more engaging by augmenting their movesets.
 - [Modern Combat AI](https://www.nexusmods.com/skyrimspecialedition/mods/74716) makes enemies more aggressive and more reckless in groups, so be cautious when trying to fight off the hordes.
 - [Dragon War](https://www.nexusmods.com/skyrimspecialedition/mods/51310) is the Dragon Overhaul of choice. 
 - [Populated Dungeons](https://www.nexusmods.com/skyrimspecialedition/mods/2820) and [Populated Forts](https://www.nexusmods.com/skyrimspecialedition/mods/1514) seek to make the world more lived in, increasing enemy density in a fair, and not excessive, way.
 - [Real Bosses](https://www.nexusmods.com/skyrimspecialedition/mods/18183) overhauls the boss fights for specific named enemies, making fights more memorable.
 - [Haugbui](https://www.nexusmods.com/skyrimspecialedition/mods/26188), [Draugr Upgrades and Improvements](https://www.nexusmods.com/skyrimspecialedition/mods/21775), and [Cannibal Draugr on Solsetheim](https://www.nexusmods.com/skyrimspecialedition/mods/21238) spice up the encounters with Skyrim's most infamous enemy type.
 - [Skyrim Immersive Creatures](https://www.nexusmods.com/skyrimspecialedition/mods/12680), [opusGlass's](https://www.nexusmods.com/skyrimspecialedition/users/6123863?tab=user+files) Bloodmoon Creature Restoration Project, and select creatures from [4thUnknown](https://www.nexusmods.com/skyrimspecialedition/users/49002333?tab=user+files) seek to increase the variety of enemies within the world, while staying lore friendly.
 - Distar's [Creatures](https://www.skyrim-guild.com/distar/mods/creatures) improve the animations of bears and sabrecats, giving them telegraphed attacks.
 - [Heritage 2](https://www.nexusmods.com/skyrimspecialedition/mods/55989) adds some much needed diversity and unique enemy types, making Bandits, Warlocks, and Vampires more unique and challenging opponents.
 - [NPCs Use Potions](https://www.nexusmods.com/skyrimspecialedition/mods/67489) does exactly what it says, letting enemies use Poisons and Potions in combat.

## Gameplay - Overhauls
> *Knowledge for knowledge. That is my price.*

### Perks, Leveling, and Progression

Arisen seeks to provide the player with lightweight systems from which to build their character off of, while this can be argued to detract from some of the RPG elements, it helps maintain the approach to balance that the list has.
 - [Adamant](https://www.nexusmods.com/skyrimspecialedition/mods/30191) and the [Hand to Hand](https://www.nexusmods.com/skyrimspecialedition/mods/59790) addon for the perk trees. Perks have been tweaked by me to ensure they meld better with the rest of the gameplay in the list.
 - [Experience](https://www.nexusmods.com/skyrimspecialedition/mods/17751) and [Static Skill Leveling](https://www.nexusmods.com/skyrimspecialedition/mods/30410) change the way you level up and progress within the list. Experience seeks to Skyrim reflect a more traditional RPG by granting the player experience from slaying foes, completing quests, and exploring. Static Skill Leveling removes the usage based progression for skills and instead provides you a fixed amount of skill points every level to improve with.
     - The configuration of Static Skill Level grants the player 10 skill points every level. The player starts with a skill cap of 60, increasing by 2 per level, meaning that by level 20 you should be have received 190 skill points and be able to reach level 100 in a skill.
 - [Aetherius](https://www.nexusmods.com/skyrimspecialedition/mods/26686) is the race mod of choice for the list.
 - [Mundus](https://www.nexusmods.com/skyrimspecialedition/mods/33411) is the standing stone overhaul of choice for the list.
 - [Scion](https://www.nexusmods.com/skyrimspecialedition/mods/41639) and [Manbeast](https://www.nexusmods.com/skyrimspecialedition/mods/44746) provide a minimalistic overhaul for Vampires and Werewolves.
 - [Forceful Tongue](https://www.nexusmods.com/skyrimspecialedition/mods/36276), [Sil Gahrot](https://www.nexusmods.com/skyrimspecialedition/mods/52007), and [True Teacher Durnehviir](https://www.nexusmods.com/skyrimspecialedition/mods/44969) improve the progression and learning of Shouts.
 - [Honed Metal](https://www.nexusmods.com/skyrimspecialedition/mods/61015) provides the player a new gold sink and a way to improve their gear without over investing into crafting trees.
 - [Ish's Respec Mod](https://www.nexusmods.com/skyrimspecialedition/mods/1960) adds a potion to the game that allows you to respec your perk points. You can find them at Elgrim's Elixirs in Riften. 

### Magic, Artifacts, and the Arcane

Continuing with a lightweight and balanced approach, these are some more mods you can expect to find within the list.
 - [Mysticism](https://www.nexusmods.com/skyrimspecialedition/mods/27839) provides a complete overhaul of Skyrim's magic system, balancing existing spells and adding some new types.
 - [Apocalypse](https://www.nexusmods.com/skyrimspecialedition/mods/1090) is a classic, adding a ton of new spells to the game to provide some new tools for mages.
 - [Thaumaturgy](https://www.nexusmods.com/skyrimspecialedition/mods/57138) and [Apothecary](https://www.nexusmods.com/skyrimspecialedition/mods/52130) overhaul the Enchanting and Alchemy systems in a balanced way.
 - [Oblivion](https://www.nexusmods.com/skyrimspecialedition/mods/69513) improves upon Skyrim's Atronach Forge, expanding its functionality by adding many new recipes and exclusive spells.
 - [Arachnomancy](https://www.nexusmods.com/skyrimspecialedition/mods/67272) overhauls the spider scrolls crafting system added in the Dragonborn DLC.
 - [Reliquary of Myth](https://www.nexusmods.com/skyrimspecialedition/mods/31612) and select [Zim's Immersive Artifacts](https://www.nexusmods.com/skyrimspecialedition/mods/9138) are used to overhaul the artifacts.
 - [Wintersun](https://www.nexusmods.com/skyrimspecialedition/mods/22506) is the religion mod of choice for the list, granting the player new paths and powers.

### Survival (Optional)

For those who seek to make their gameplay a little more intense and/or immersive, Arisen includes an optional Survival Addition.
- [SunHelm](https://www.nexusmods.com/skyrimspecialedition/mods/39414) was opted for over the Creation Club Survival Mode, due to being a relatively lightweight mod with a solid survival framework.
     - **Key mechanics to note**:  
         - Configurable via MCM.  
         - You **must** sleep to level up if you activate SunHelm.  
- [Harsher SunHelm Cold](https://www.nexusmods.com/skyrimspecialedition/mods/63548) makes the cold regions of Skyrim a bit more reflective of their true nature. By making the cold mechanics of SunHelm more dangerous, it is advised that you plan accordingly.
- [SunHelm Auto Eat and Drink](https://www.nexusmods.com/skyrimspecialedition/mods/66772) is there for individuals who like playing Survival Mode for the realism and gameplay it creates, but don't enjoy the tedium of having to remember to eat and drink.

## Gameplay - Content
> *I have been watching you, mortal. Most impressive.*

### Vanilla Quest Improvements and Expansions

Arisen includes a significant amount of tweaks and improvements to the vanilla guilds and quests, here are some notable ones.
 - [Enhanced Skyrim Factions - Companions](https://www.nexusmods.com/skyrim/mods/22650) provides a better progression curve to the Companions questline and makes it so that you must actually be a warrior to progress through the entire questline.
 - [Thieves' Night on the Town](https://www.nexusmods.com/skyrimspecialedition/mods/42069) overhauls the radiant quests for the Thieves Guild.
 - [College of Winterhold - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/66666), [Improved College Entry - Questline Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/22184), and [Finding Velehk Sain](https://www.nexusmods.com/skyrimspecialedition/mods/19815) expand upon the content within the College of Winterhold.
 - [Paarthurnax - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/51711) a fully voiced expansion to the Paarthurnax Quest, allowing you to spare the best character in the game.
 - [The Only Cure - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/57683) and [House of Horrors - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/57285) provide some alternate routes for 2 of the Daedric Quests.
 - [Nilheim - Misc Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/53792) and [Caught Red Handed - Quest Expansion](https://www.nexusmods.com/skyrimspecialedition/mods/65708) expand upon some vanilla quests.
 - [Penitus Oculatus](https://www.nexusmods.com/skyrimspecialedition/mods/21061) allows you to join the Penitus Oculatus after destroying the Dark Brotherhood, providing an alternative way to reap the rewards.


### New Quests and Content

Arisen's "ideal" content progression is outlined in the ReadMe [here](https://github.com/aljoxo/Arisen/blob/main/README.md#faq), however it includes much more than what is discussed there.
 - [Legacy of the Dragonborn](https://www.nexusmods.com/skyrimspecialedition/mods/11802), I don't think anything needs to be said about this mod, while some may argue that it makes the game too focused on the Museum and hoarding items, I believe this to be specific to the player. This list does not include Curator's Companion which should lessen the feel that the entire game revolves around collecting for the Museum.
 - The Vicn Trilogy including [VIGILANT](https://www.nexusmods.com/skyrimspecialedition/mods/11849), [GLENMORIL](https://www.nexusmods.com/skyrimspecialedition/mods/32998), and [UNSLAAD](https://www.nexusmods.com/skyrimspecialedition/mods/11789) comprise the core of the "added content."
 - [Identity Crisis](https://www.nexusmods.com/skyrimspecialedition/mods/39634) investigate the madness afflicting the Northern Asylum of Julianos, and encounter the Madgod himself.
 - [Waking Nightmare](https://www.nexusmods.com/skyrimspecialedition/mods/34329) a journey into Quagmire, allowing the player to earn the favor of Vaermina.
 - [The Tale of Tsatampra Xiros](https://www.nexusmods.com/skyrimspecialedition/mods/36707) a questline that allows you to further explore the realm and earn the favor of Hermaeus Mora.
 - [Carved Brink](https://www.nexusmods.com/skyrimspecialedition/mods/24351) explore Peryite's realm - The Pits, and an unbeforeseen realm of Oblivion - Faceted Stones.
 - [The Gray Cowl of Nocturnal](https://www.nexusmods.com/skyrimspecialedition/mods/4509) a classic, but somewhat dated mod. Will probably be removed in a future update.
 - [Moon and Star](https://www.nexusmods.com/skyrimspecialedition/mods/4301) a short questline revolving around a powerful criminal from Morrowind who has been spotted in Skyrim.
 - [Nordic Lore Integration - The Stone of Snow-Throat](https://www.nexusmods.com/skyrimspecialedition/mods/21250) explore the caverns beneath the Throat of the World and discover the a place of Nordic legend.
 - [Missives](https://www.nexusmods.com/skyrimspecialedition/mods/17576) and [Headhunter](https://www.nexusmods.com/skyrimspecialedition/mods/51847) overhauls the bounty system and adds onto the radiant questing system.
 - [Cheesemod](https://www.nexusmods.com/skyrimspecialedition/mods/36506), because who doesn't love some fine cheese?
 - [Fists of Fury](https://www.nexusmods.com/skyrimspecialedition/mods/73835), inspired by the Witcher 3, offers some new brawl-related quests in Skyrim.

### Followers and NPCs

What good is a world without NPCs? Here are the added followers and other NPC related mods included in the list.
 - [Serana Dialogue Add-On](https://www.nexusmods.com/skyrimspecialedition/mods/32161) and [Queen of the Damned - Dealier Serana](https://www.nexusmods.com/skyrimspecialedition/mods/16815) to make Serana a more *appealing* ~~waifu~~ follower.
 - [Improved Follower Dialogue - Lydia](https://www.nexusmods.com/skyrimspecialedition/mods/38473) a complete revamp of Lydia, offering new lines, new quests, and more for one of Skyrim's most famous supporting characters.
 - [Teldryn Serious](https://www.nexusmods.com/skyrimspecialedition/mods/5541) is a lore-friendly, fully voiced quest about Teldryn Sero's past.
 - [Kaidan 2](https://www.nexusmods.com/skyrimspecialedition/mods/19075) is a staple follower who swears a lot. He can be found under captivity of the Thalmor.
 - [Song of the Green (Auri Follower)](https://www.nexusmods.com/skyrimspecialedition/mods/11278) another ~~waifu~~ good follower mod, with dialogue and banter interactions. She can be found in the forests of Falkreath.
 - [Lucien](https://www.nexusmods.com/skyrimspecialedition/mods/20035) is an expansive, lore-friendly follower who will grow alongside the player. He can be found in Falkreath's Dead Man's Drink.
 - [Mirai](https://www.nexusmods.com/skyrimspecialedition/mods/10908) is a fully voiced companion with her own questline. She can be found in Markarth after being summoned by the Greybeards.
 - [Katana - Jounery in the Shadows](https://www.nexusmods.com/skyrimspecialedition/mods/69622) offers two custom-voiced followers (rogue and healer), a quest, and a unique relationship system.
 - [Meeko Reborn](https://www.nexusmods.com/skyrimspecialedition/mods/17572), [Vigilance Reborn](https://www.nexusmods.com/skyrimspecialedition/mods/17571), and [Unique Barbas Retexture](https://www.nexusmods.com/skyrimspecialedition/mods/17540) give the dogs of Skyrim a more unique look.
 - [Interesting NPCs](https://www.nexusmods.com/skyrimspecialedition/mods/29194) and [Citizens of Tamriel](https://www.nexusmods.com/skyrimspecialedition/mods/29069) make the world feel more lived in and fleshed out by adding many new, fully voiced NPCs.

### Dungeons (an addendum)

This section is an addition to the gameplay guide because I (aljo) am tired of explaining and justifying why Arisen uses the mod [Inconvenient Dungeons](https://www.nexusmods.com/skyrimspecialedition/mods/66784).
 - [Inconvenient Dungeons](https://www.nexusmods.com/skyrimspecialedition/mods/66784) is a mod that removes or otherwise alters the back-exits from **65** dungeons in Skyrim. I included this mod for a few reasons that I will go into here.  
     1. **It's immersive.** Have you ever watched a video analyzing the Elder Scrolls series that discusses how the back-exists in most dungeons both make no sense and are bad design (or even better the [Senile Scribbles Skit](https://www.youtube.com/watch?v=hAbLhKvBDec&t=1059s))? Because I have, and I agree.  
     2. **It freshens up the dungeon experience.** Some (a lot) of people like to complain about how this mod is "tedious" and only causes inconvenience for the player. I disagree. Especially with the "Spawns on the way back" addon that was introduced in the 2.0 version of the mod, I think inconvenient dungeons is fun and allows you to experience the combat more.  
     3. **The paraglider.** There are many dungeons in the list in which you can utilize the paraglider to get around or otherwise negate many of the added "inconveniences" from Inconvenient Dungeons. I highly suggest that you utilize every tool available to you as the player.  
     4. **Ok I understand what you're saying, but I still don't like the mod and would like to remove it.** While I (aljo) do not, and will not, support the modification of the list in such a way, as the mod is baked in decently well and I believe it is part of my core list design as stated above, someone else has made a guide on how to do so [here](https://github.com/aljoxo/Arisen/blob/main/README.md#removing-the-modlist).