# Art brief

This brief lists every picture in Itheros and says how each one should look. The owner (Zkalf) and nabriis try
pictures together and adjust this brief. In the end nabriis delivers the whole set at once.

## How to use this brief
- The [style](#the-style) holds for every picture. Each group below adds its own rules.
- Each table lists every picture of a group. The column "Now" says who drew the picture in the game today:
  - "nabriis": a picture by nabriis.
  - "Claude": a flat SVG that Claude drew as a placeholder (`art/README.md`).
  - "**none**": the game has no picture yet.
- A new picture from nabriis replaces any of them, also his own earlier ones, when it fits the style better.
- The tables come from `packages/game_core/data/*.json` on 2026-12-11. A new thing in the game adds a row here.

## The style
The game should look warm, colourful and clear. A player sees it on a small phone screen, so each thing must be
easy to recognise at a glance.

The adventure map of Heroes of Might and Magic 3 inspires the look: its warm, clear colours, its distinct biomes and
loot that reads at a few pixels (`docs/game-direction.md`). Itheros takes the feel only. Every picture is new and
copies no art from it.

### The view
- The world is seen from above, like a painted map: top-down or slightly tilted (2.5D).
- Objects in the world (a chest, a tree, an ore vein) stand on the ground in that same view.

### Clear at a small size
- A thing must be recognisable at the size of a bag square on a phone 408 dp wide (about 48 dp).
- A strong, simple outline shape (silhouette) tells what the thing is before any detail does.
- The thing stands out from its background: a light thing on a dark ground, or the other way.
- Detail is a bonus. It must never make the shape harder to read.
- A chest on grass is the test: even a few pixels wide, a player sees at once that it is a chest.

### Warm and colourful
- Use rich, warm, painted colour. Prefer saturated colours to grey and brown mud.
- Avoid a gritty, dark or dirty look: it is hard to read on a small screen.
- Light comes from the top left. A thing has a bright edge on that side and a soft shadow on the ground.
- A thin dark-brown outline (`#24140A`) holds the shape. Do not use a black outline.
- No frame: the thing lies on a plain background, and the game draws its frame.

### Rare things
- A rare find has a soft glow and a small sparkle.
- The item qualities have their own colours in the game (spec 0014). The picture of a thing does not change
  with its quality: the game shows the quality around it.

## Biomes
Each part of the world has its own ground, so a player knows where they are without reading. The biomes must
differ clearly from each other, in a pleasant way: snow is white and blue, grass is green, scorched rock is red
and black. This table proposes the ground of each place. The owner and nabriis decide.

| Place | Biome | Ground and colours (proposal) |
|---|---|---|
| Camp | Meadow | Green grass, a dirt path, warm firelight |
| Goblin Woods | Forest | Dark green leaves, moss, brown forest floor |
| Old Graveyard | Graveyard | Dry yellow-grey grass, pale stones, purple dusk |
| Copper Hills | Red hills | Red-brown rock, orange earth, short grass |
| Mirror Lake | Lake | Blue still water, green reeds, sand |
| Smugglers' Cove | Coast | Pale sand, dark rocks with tar, turquoise sea |
| Grey Moor | Moor | Grey-green heath, purple heather, white fog |
| Iron Ridge | Dark ridge | Dark grey-blue stone, iron-brown streaks |
| Troll Bridge | River gorge | Grey stone arches, dark green water, webs |
| Mountain Pass | Snow | White snow, blue shadows, grey rock |
| Mithril Deep | Cave | Black rock, blue-silver light from the veins |
| Dragon's Peak | Scorched peak | Black and red rock, ash, orange glow |

New biomes (#65) follow the same rule: a ground that no other biome has.

## Delivery
- Each picture is one `webp` file. Its file name is the id in the tables, for example `copper_ore.webp`.
- The file goes to `app/assets/images/<folder>/<id>.webp`. The game finds it by its name, so a new picture needs no
  code change. The exceptions say so in their group.
- The sizes today:

| Folder | Size in pixels |
|---|---|
| `items`, `spots`, `achievements`, `slots`, `icons`, `professions`, `talents`, `portraits`, `placeholders`, `places`, `pictures` | 256 x 256 |
| `monsters` | 512 x 512 |
| `pictures/world_map.webp` | 1080 x 1620 |
| `pictures/splash.webp` | 1024 x 1536 |

- A transparent background, except for the world map, the splash, the places and the portraits.

## The order
There are about 380 pictures. This order puts first what a player sees most:
1. The world map, with the biomes.
2. The monsters.
3. The materials and the gear: the bag shows them all day.
4. The places.
5. The people and the player portraits.
6. The tools, the meals and the gathering spots.
7. The talents, the professions, the achievements, the icons and the placeholders.

## Every picture

### Gear: 67

- Weapons lie on the diagonal, the handle at the bottom left. Rings, charms and armour stand up.
- One shape can serve several tiers of the same thing. The material changes its colours:
  - metal: copper (orange-red), iron (grey), mithril (blue-silver),
  - hide: deer, elk, ibex.
- Two pieces of one slot and one tier must still look different, because the player compares them in the bag.

| Id | Name | Slot | Now |
|---|---|---|---|
| `rusty_dagger` | Rusty dagger | mainHand | nabriis |
| `copper_sword` | Copper sword | mainHand | nabriis |
| `copper_spear` | Copper spear | mainHand | Claude |
| `copper_mace` | Copper mace | mainHand | Claude |
| `bone_sword` | Bone sword | mainHand | nabriis |
| `bone_spear` | Bone spear | mainHand | Claude |
| `bone_club` | Bone club | mainHand | Claude |
| `bone_greataxe` | Bone greataxe | mainHand | Claude |
| `kings_blade` | King's blade | mainHand | nabriis |
| `iron_sword` | Iron sword | mainHand | nabriis |
| `iron_spear` | Iron spear | mainHand | Claude |
| `iron_mace` | Iron mace | mainHand | Claude |
| `iron_pike` | Iron pike | mainHand | Claude |
| `troll_bone_maul` | Troll-bone maul | mainHand | nabriis |
| `mithril_sword` | Mithril sword | mainHand | nabriis |
| `mithril_spear` | Mithril spear | mainHand | Claude |
| `mithril_mace` | Mithril mace | mainHand | Claude |
| `mithril_greatsword` | Mithril greatsword | mainHand | Claude |
| `drake_fang_blade` | Drake-fang blade | mainHand | nabriis |
| `drake_fang_spear` | Drake-fang spear | mainHand | Claude |
| `drake_fang_hammer` | Drake-fang hammer | mainHand | Claude |
| `drake_fang_halberd` | Drake-fang halberd | mainHand | Claude |
| `hide_vest` | Hide vest | chest | nabriis |
| `stitched_armour` | Stitched armour | chest | nabriis |
| `wolf_pelt_vest` | Wolf-pelt vest | chest | nabriis |
| `studded_leather` | Studded leather | chest | nabriis |
| `bear_pelt_cloak` | Bear-pelt cloak | cloak | nabriis |
| `troll_hide_armour` | Troll-hide armour | chest | nabriis |
| `mithril_armour` | Mithril armour | chest | nabriis |
| `wyvern_scale_armour` | Wyvern-scale armour | chest | nabriis |
| `dragon_scale_armour` | Dragon-scale armour | chest | nabriis |
| `bone_shield` | Bone shield | offHand | nabriis |
| `ectoplasm_ward` | Ectoplasm ward | offHand | nabriis |
| `iron_shield` | Iron shield | offHand | nabriis |
| `golem_core_shield` | Golem-core shield | offHand | nabriis |
| `iron_helm` | Iron helm | head | nabriis |
| `mithril_helm` | Mithril helm | head | nabriis |
| `dragon_helm` | Dragon helm | head | nabriis |
| `silk_boots` | Silk boots | boots | nabriis |
| `feather_boots` | Feather boots | boots | nabriis |
| `moor_charm` | Moor charm | neck | nabriis |
| `chieftains_amulet` | Chieftain's amulet | neck | nabriis |
| `soul_dust_amulet` | Soul-dust amulet | neck | nabriis |
| `fire_ward_amulet` | Fire-ward amulet | neck | nabriis |
| `dragons_heart` | Dragon's heart | neck | nabriis |
| `garnet_ring` | Garnet ring | ring | Claude |
| `sapphire_ring` | Sapphire ring | ring | Claude |
| `star_diamond_ring` | Star-diamond ring | ring | Claude |
| `oak_charm` | Oak charm | trinket | Claude |
| `ash_totem` | Ash totem | trinket | Claude |
| `pine_idol` | Pine idol | trinket | Claude |
| `deer_hide_gloves` | Deer-hide gloves | gloves | Claude |
| `deer_hide_bracers` | Deer-hide bracers | bracer | Claude |
| `deer_hide_belt` | Deer-hide belt | belt | Claude |
| `lake_scale_greaves` | Lake-scale greaves | legs | Claude |
| `golden_antler_mantle` | Golden-antler mantle | shoulder | Claude |
| `elk_hide_gloves` | Elk-hide gloves | gloves | Claude |
| `elk_hide_bracers` | Elk-hide bracers | bracer | Claude |
| `elk_hide_belt` | Elk-hide belt | belt | Claude |
| `river_scale_greaves` | River-scale greaves | legs | Claude |
| `tusk_mantle` | Tusk mantle | shoulder | Claude |
| `ibex_hide_gloves` | Ibex-hide gloves | gloves | Claude |
| `ibex_hide_bracers` | Ibex-hide bracers | bracer | Claude |
| `ibex_hide_belt` | Ibex-hide belt | belt | Claude |
| `tarn_scale_greaves` | Tarn-scale greaves | legs | Claude |
| `lynx_mantle` | Lynx mantle | shoulder | Claude |
| `drowned_captains_ring` | Drowned Captain's ring | ring | Claude |

### Tools: 24

- Each profession has its tool: a pickaxe, a hatchet, a rod, a bow, a hammer, a pot.
- The old tools are the teachers' own: worn and repaired, with a personal touch.
- Four tiers: old (worn wood, rust, rope), copper, iron, mithril. The tier shows in the colour of the metal.
- Tools lie on the diagonal like the weapons.

| Id | Name | Profession | Now |
|---|---|---|---|
| `copper_pickaxe` | Copper pickaxe | Mining | Claude |
| `copper_hatchet` | Copper hatchet | Woodcutting | Claude |
| `copper_hammer` | Copper hammer | Crafting | Claude |
| `iron_pickaxe` | Iron pickaxe | Mining | Claude |
| `iron_hatchet` | Iron hatchet | Woodcutting | Claude |
| `iron_hammer` | Iron hammer | Crafting | Claude |
| `mithril_pickaxe` | Mithril pickaxe | Mining | Claude |
| `mithril_hatchet` | Mithril hatchet | Woodcutting | Claude |
| `mithril_hammer` | Mithril hammer | Crafting | Claude |
| `old_pick` | Hilde's old pick | Mining | Claude |
| `old_hatchet` | Bram's old hatchet | Woodcutting | Claude |
| `old_hammer` | Garrow's old hammer | Crafting | Claude |
| `copper_rod` | Copper rod | Fishing | Claude |
| `copper_bow` | Copper bow | Hunting | Claude |
| `copper_pot` | Copper pot | Cooking | Claude |
| `iron_rod` | Iron rod | Fishing | Claude |
| `iron_bow` | Iron bow | Hunting | Claude |
| `iron_pot` | Iron pot | Cooking | Claude |
| `mithril_rod` | Mithril rod | Fishing | Claude |
| `mithril_bow` | Mithril bow | Hunting | Claude |
| `mithril_pot` | Mithril pot | Cooking | Claude |
| `old_rod` | Wen's old rod | Fishing | Claude |
| `old_bow` | Sigrun's old bow | Hunting | Claude |
| `old_pot` | Marta's old pot | Cooking | Claude |

### Materials and finds: 65

- Show the thing itself: a lump of ore, a pile of logs, a rolled hide, a bone.
- Ores show their metal clearly, so copper, iron and mithril ore are never mixed up.
- A rare find ("yes" in the column Rare) glows softly and sparkles.

| Id | Name | Rare | Now |
|---|---|---|---|
| `goblin_hide` | Goblin hide |  | nabriis |
| `copper_ore` | Copper ore |  | nabriis |
| `bones` | Bones |  | nabriis |
| `grave_cloth` | Grave cloth |  | nabriis |
| `wolf_pelt` | Wolf pelt |  | nabriis |
| `ectoplasm` | Ectoplasm |  | nabriis |
| `leather` | Leather |  | nabriis |
| `iron_ore` | Iron ore |  | nabriis |
| `silk` | Silk |  | nabriis |
| `troll_hide` | Troll hide |  | nabriis |
| `stone_core` | Stone core |  | nabriis |
| `feathers` | Feathers |  | nabriis |
| `soul_dust` | Soul dust |  | nabriis |
| `mithril_ore` | Mithril ore |  | nabriis |
| `wyvern_scale` | Wyvern scale |  | nabriis |
| `drake_fang` | Drake fang |  | nabriis |
| `dragon_scale` | Dragon scale |  | nabriis |
| `oak_log` | Oak log |  | Claude |
| `ash_log` | Ash log |  | Claude |
| `pine_log` | Pine log |  | Claude |
| `garnet` | Garnet | yes | Claude |
| `sapphire` | Sapphire | yes | Claude |
| `star_diamond` | Star diamond | yes | Claude |
| `oak_heartwood` | Oak heartwood | yes | Claude |
| `ash_heartwood` | Ash heartwood | yes | Claude |
| `pine_heartwood` | Pine heartwood | yes | Claude |
| `kings_shard` | Shard of the Graveyard King | yes | Claude |
| `chieftains_shard` | Shard of the Ogre Chieftain | yes | Claude |
| `dragons_shard` | Shard of the Young Dragon | yes | Claude |
| `common_dust` | Common dust |  | Claude |
| `uncommon_dust` | Uncommon dust |  | Claude |
| `rare_dust` | Rare dust |  | Claude |
| `epic_dust` | Epic dust |  | Claude |
| `legendary_dust` | Legendary dust |  | Claude |
| `perch` | Perch |  | Claude |
| `pike` | Pike |  | Claude |
| `golden_carp` | Golden carp |  | Claude |
| `old_mossback` | Old Mossback | yes | Claude |
| `brown_trout` | Brown trout |  | Claude |
| `eel` | Eel |  | Claude |
| `silver_salmon` | Silver salmon |  | Claude |
| `river_king` | River king | yes | Claude |
| `sea_bass` | Sea bass |  | Claude |
| `mackerel` | Mackerel |  | Claude |
| `moonfish` | Moonfish |  | Claude |
| `old_one_eye` | Old One-Eye | yes | Claude |
| `arctic_char` | Arctic char |  | Claude |
| `frostfin` | Frostfin |  | Claude |
| `glacier_pike` | Glacier pike |  | Claude |
| `the_pale_one` | The Pale One | yes | Claude |
| `venison` | Venison |  | Claude |
| `boar_meat` | Boar meat |  | Claude |
| `elk_meat` | Elk meat |  | Claude |
| `black_boar_meat` | Black boar meat |  | Claude |
| `ibex_meat` | Ibex meat |  | Claude |
| `grouse` | Grouse |  | Claude |
| `deer_hide` | Deer hide |  | Claude |
| `elk_hide` | Elk hide |  | Claude |
| `ibex_hide` | Ibex hide |  | Claude |
| `lake_scale` | Lake scale |  | Claude |
| `river_scale` | River scale |  | Claude |
| `tarn_scale` | Tarn scale |  | Claude |
| `golden_antler` | Golden antler | yes | Claude |
| `old_tusks_tusk` | Old Tusk's tusk | yes | Claude |
| `snow_lynx_pelt` | Snow lynx pelt | yes | Claude |

### Meals: 22

- A meal sits on a plate, in a bowl, in a pie or on a skewer, with a little steam.
- A fish or meat keeps the colours of its raw picture, so the player sees what went into the meal.
- A feast of a rare catch glows.

| Id | Name | Now |
|---|---|---|
| `grilled_perch` | Grilled perch | Claude |
| `pike_steak` | Pike steak | Claude |
| `golden_carp_curry` | Golden carp curry | Claude |
| `venison_skewer` | Venison skewer | Claude |
| `boar_stew` | Boar stew | Claude |
| `mossback_feast` | Mossback feast | Claude |
| `smoked_trout` | Smoked trout | Claude |
| `eel_pie` | Eel pie | Claude |
| `planked_salmon` | Salmon on a plank | Claude |
| `elk_roast` | Elk roast | Claude |
| `black_boar_stew` | Black boar stew | Claude |
| `river_king_feast` | River king feast | Claude |
| `baked_sea_bass` | Baked sea bass | Claude |
| `salted_mackerel` | Salted mackerel | Claude |
| `moonfish_broth` | Moonfish broth | Claude |
| `one_eye_feast` | One-Eye feast | Claude |
| `char_soup` | Char soup | Claude |
| `frostfin_fillet` | Frostfin fillet | Claude |
| `glacier_pike_roast` | Glacier pike roast | Claude |
| `ibex_haunch` | Ibex haunch | Claude |
| `grouse_pie` | Grouse pie | Claude |
| `pale_one_feast` | Pale One feast | Claude |

### Monsters: 18

- The monster stands, seen from the front or a little from the side, as if it meets the player on the map.
- The text in the column "What the game says" is its line in the game. The picture should tell the same thing.
- The three bosses look bigger and grander: the Graveyard King, the Ogre Chieftain and the Young Dragon.
- The Old Bear is a lurker, far above the level of Goblin Woods. It looks old, huge and scarred.

| Id | Name | Level | What the game says | Now |
|---|---|---|---|---|
| `goblin` | Goblin | 1 | Quick fingers, rusty knives. | nabriis |
| `goblin_brute` | Goblin brute | 4 | Twice the size, half the patience. | nabriis |
| `old_bear` | Old Bear | 16 | It was here before the goblins. It will be here after. | nabriis |
| `skeleton` | Skeleton | 6 | Nothing to hurt but bone, and bone is hard. | nabriis |
| `zombie` | Zombie | 8 | Slow, but it never stops coming. | nabriis |
| `graveyard_king` | Graveyard King | 10 | He ruled once. He still thinks he does. | nabriis |
| `wolf` | Wolf | 11 | It bites before you've drawn your sword. | nabriis |
| `ghost` | Ghost | 13 | Your armour means nothing to it. | nabriis |
| `bandit` | Bandit | 15 | All knife, no armour. | nabriis |
| `giant_spider` | Giant spider | 16 | You see the legs before the rest. | nabriis |
| `troll` | Troll | 18 | Cut it and it closes. Cut it faster. | nabriis |
| `ogre_chieftain` | Ogre Chieftain | 20 | The bridge is his. So is the toll. | nabriis |
| `stone_golem` | Stone golem | 21 | A mountain that learned to walk. | nabriis |
| `harpy` | Harpy | 23 | It dives from the sun, claws first. | nabriis |
| `wraith` | Wraith | 25 | Cold hands, and it mends as it fights. | nabriis |
| `wyvern` | Wyvern | 27 | A dragon's little cousin, and just as rude. | nabriis |
| `fire_drake` | Fire drake | 28 | Armoured, burning, and healing in its own fire. | nabriis |
| `young_dragon` | Young Dragon | 30 | Young for a dragon. Old for everything else. | nabriis |

### Gathering spots: 13

- The place where the player gathers: an ore vein in its rock, a tree, a stretch of water, a trail with tracks.
- The ground follows the [biome](#biomes) of the place where the spot is.
- The rare find of the spot glints where it fits.

| Id | Name | Profession | Now |
|---|---|---|---|
| `copper_vein` | Copper vein | mining | Claude |
| `iron_vein` | Iron vein | mining | Claude |
| `mithril_vein` | Mithril vein | mining | Claude |
| `oak_tree` | Oak tree | woodcutting | Claude |
| `ash_tree` | Ash tree | woodcutting | Claude |
| `pine_tree` | Pine tree | woodcutting | Claude |
| `lake_shore` | Lake shore | fishing | Claude |
| `under_the_bridge` | Under the bridge | fishing | Claude |
| `cove_rocks` | Cove rocks | fishing | Claude |
| `cold_tarn` | Cold tarn | fishing | Claude |
| `deer_trail` | Deer trail | hunting | Claude |
| `moor_tracks` | Moor tracks | hunting | Claude |
| `high_crags` | High crags | hunting | Claude |

### Places: 12

- A small scene of the place, seen from above like the world map, in its [biome](#biomes).
- The text in the column "What the game says" is its line in the game.
- The game does not show a picture of a place yet. A small change in the game adds it when the pictures exist.

| Id | Name | What the game says | Now |
|---|---|---|---|
| `camp` | Camp | A fire, a forge, and a notice board. | **none** |
| `goblin_woods` | Goblin Woods | Small thieves, big brothers, and something that growls in the deep. | **none** |
| `copper_hills` | Copper Hills | Red-brown rock that rings when you hit it. | **none** |
| `old_graveyard` | Old Graveyard | The dead here don't rest, and one of them wears a crown. | **none** |
| `grey_moor` | Grey Moor | Fog, wolves, and something that doesn't leave footprints. The Guild keeps an outpost here. | **none** |
| `iron_ridge` | Iron Ridge | Dark stone, heavy ore. | **none** |
| `troll_bridge` | Troll Bridge | Webs under the arches and a toll nobody pays twice. | **none** |
| `mountain_pass` | Mountain Pass | Thin air, falling stones, and a Guild lodge with a warm forge. | **none** |
| `mithril_deep` | Mithril Deep | Silver light in the dark, and a long way down. | **none** |
| `dragons_peak` | Dragon's Peak | Scorched rock and the smell of smoke. Something big sleeps at the top. | **none** |
| `mirror_lake` | Mirror Lake | Still water, reeds, and something big that rolls under the surface at dawn. | **none** |
| `smugglers_cove` | Smugglers' Cove | A crooked jetty, tar on the rocks, and an X nobody bothered to scratch out. | **none** |

### People: 15

- A head-and-shoulders portrait on a plain warm background.
- The title shows in the clothes and in one object: the quartermaster's ledger, the sexton's spade.
- The teachers hold or wear the tool of their profession.

| Id | Name | Who | Now |
|---|---|---|---|
| `odda` | Odda | the quartermaster | Claude |
| `pell` | Pell | the charcoal burner | Claude |
| `aldous` | Aldous | the sexton | Claude |
| `jory` | Jory Tarr | the smuggler | Claude |
| `maud` | Maud | the warden | Claude |
| `tobin` | Tobin | the carter | Claude |
| `corvin` | Corvin | the lodge master | Claude |
| `nessa` | Nessa | the dragon-watcher | Claude |
| `hilde` | Hilde | teacher of Mining | Claude |
| `bram` | Bram | teacher of Woodcutting | Claude |
| `wen` | Wen | teacher of Fishing | Claude |
| `sigrun` | Sigrun | teacher of Hunting | Claude |
| `garrow` | Garrow | teacher of Crafting | Claude |
| `marta` | Marta | teacher of Cooking | Claude |
| `ysolde` | Ysolde | the Guild trainer | Claude |

### Player portraits: 6

- One portrait for each origin and each gender: male, female and neither. That makes 18 portraits.
- The file name is `<origin>_<gender>.webp`, for example `coast_fisher_female.webp`, in the folder `players`.
- The origin shows in the clothes and in one object, like the people above.

| Origin | Title | Now |
|---|---|---|
| `miners_child` | Miner's child | **none** (3 wanted: male, female, neither) |
| `woodcutters_child` | Woodcutter's {son/daughter/child} | **none** (3 wanted: male, female, neither) |
| `smiths_apprentice` | Smith's apprentice | **none** (3 wanted: male, female, neither) |
| `coast_fisher` | Fisher from the coast | **none** (3 wanted: male, female, neither) |
| `hunters_apprentice` | Hunter's apprentice | **none** (3 wanted: male, female, neither) |
| `tavern_cook` | Tavern cook | **none** (3 wanted: male, female, neither) |

### Professions: 6

- One clear emblem for each profession, usually its tool.

| Id | Name | Now |
|---|---|---|
| `mining` | Mining | Claude |
| `woodcutting` | Woodcutting | Claude |
| `fishing` | Fishing | Claude |
| `hunting` | Hunting | Claude |
| `crafting` | Crafting | Claude |
| `cooking` | Cooking | Claude |

### Talents: 20

- One emblem for each talent. The name of the talent says what it does.
- The talents of one tree share a colour, so the player tells the two trees apart.

| Id | Name | Now |
|---|---|---|
| `attack` | Might | Claude |
| `hp` | Toughness | Claude |
| `defense` | Guard | Claude |
| `crit` | Keen eye | Claude |
| `steps` | Swift strikes | Claude |
| `hit` | Precision | Claude |
| `dodge` | Evasion | Claude |
| `quality` | Treasure hunter | Claude |
| `crit` | Impale | Claude |
| `bank` | Deep pockets | Claude |
| `bag` | Bigger bag | Claude |
| `profession` | Nimble hands | Claude |
| `profession` | Practised hands | Claude |
| `material` | Bountiful | Claude |
| `warning` | Wary | Claude |
| `anvil` | Master crafter | Claude |
| `queue` | Quartermaster | Claude |
| `travel` | Light pack | Claude |
| `reroll` | Lucky hammer | Claude |
| `travel` | Wayfarer | Claude |

### Achievements: 42

- Each achievement is a sewn patch: a shield with a dark rim and cream stitches, a sky, and one flat emblem.
- This group keeps the patch style of the achievements nabriis drew first. It does not follow the painted style.
- The four finds (Lucky, Rare, Epic, Legendary) show a gem in the colour of their quality.

| Id | Name | Now |
|---|---|---|
| `first_steps` | First Steps | nabriis |
| `prospector` | Prospector | nabriis |
| `smith` | Smith | nabriis |
| `kings_bane` | King's Bane | nabriis |
| `adventurer` | Adventurer | Claude |
| `angler` | Angler | Claude |
| `lucky_find` | Lucky Find | Claude |
| `goblin_slayer_1` | Goblin Slayer I | nabriis |
| `brute_force` | Brute Force | nabriis |
| `bone_collector` | Bone Collector | Claude |
| `lore_camp` | Guild Archivist | **none** |
| `lore_goblin_woods` | Woodland Tales | **none** |
| `lore_old_graveyard` | Keeper of Graves | **none** |
| `lore_copper_hills` | Carved in Stone | **none** |
| `lore_mirror_lake` | Still Waters | **none** |
| `lore_smugglers_cove` | Smuggler's Tale | **none** |
| `lore_grey_moor` | Moor Tales | **none** |
| `lore_iron_ridge` | Bandits' Ledger | **none** |
| `lore_troll_bridge` | Toll Paid | **none** |
| `lore_mountain_pass` | Lodge Secrets | **none** |
| `lore_mithril_deep` | Silver Dark | **none** |
| `lore_dragons_peak` | Dragon Lore | **none** |
| `marathon` | Marathon | nabriis |
| `seasoned` | Seasoned | Claude |
| `master_smith` | Master Smith | Claude |
| `rare_find` | Rare Find | Claude |
| `smugglers_secret` | Smuggler's Secret | Claude |
| `chieftains_bane` | Chieftain's Bane | nabriis |
| `bear_hunter` | Bear Hunter | nabriis |
| `wolf_pack` | Wolf Pack | Claude |
| `ghost_hunter` | Ghost Hunter | Claude |
| `travelling_salesman` | Travelling Salesman | nabriis |
| `the_long_road` | The Long Road | Claude |
| `champion` | Champion | Claude |
| `epic_find` | Epic Find | Claude |
| `dragonslayer` | Dragonslayer | nabriis |
| `golem_breaker` | Golem Breaker | Claude |
| `troll_slayer` | Troll Slayer | Claude |
| `wyvern_hunter` | Wyvern Hunter | Claude |
| `legendary_find` | Legendary Find | Claude |
| `master_of_a_trade` | Master of a Trade | Claude |
| `deep_waters` | Deep Waters | Claude |

### Gear slots (folder `slots`): 14

- An empty slot of the character sheet: a faint outline of the thing that fits in it.

| Id | Now |
|---|---|
| `belt` | Claude |
| `boots` | Claude |
| `bracer` | Claude |
| `chest` | Claude |
| `cloak` | Claude |
| `gloves` | Claude |
| `head` | Claude |
| `legs` | Claude |
| `mainHand` | Claude |
| `neck` | Claude |
| `offHand` | Claude |
| `ring` | Claude |
| `shoulder` | Claude |
| `trinket` | Claude |

### Icons (folder `icons`): 8

- Small marks on the map and in lists. They must read at a very small size: one shape, two or three colours.

| Id | Now |
|---|---|
| `bank` | Claude |
| `fire` | Claude |
| `forge` | Claude |
| `level` | Claude |
| `quest_offer` | Claude |
| `quest_ready` | Claude |
| `spot` | Claude |
| `talent` | Claude |

### Map marks (folder `places`): 6

- Marks on the world map: fog over unexplored places, a forge, monsters, a locked road, water.

| Id | Now |
|---|---|
| `fog` | nabriis |
| `forge` | nabriis |
| `monsters` | nabriis |
| `no_monsters` | nabriis |
| `road_lock` | Claude |
| `water` | Claude |

### Big pictures (folder `pictures`): 5

- `world_map` is the whole world in one painting, with every [biome](#biomes). It is the most important picture.
- `splash` shows when the game starts.
- `lore_page`, `locked_patch` and `skull` appear in the Lore tab, the achievements and the fight results.

| Id | Now |
|---|---|
| `locked_patch` | nabriis |
| `lore_page` | Claude |
| `skull` | nabriis |
| `splash` | nabriis |
| `world_map` | nabriis |

### Placeholders (folder `placeholders`): 25

- The game shows a placeholder when a thing has no picture. With the full set from nabriis, few of them show.

| Id | Now |
|---|---|
| `gear_belt` | nabriis |
| `gear_boots` | nabriis |
| `gear_bracer` | nabriis |
| `gear_chest` | nabriis |
| `gear_cloak` | nabriis |
| `gear_gloves` | nabriis |
| `gear_head` | nabriis |
| `gear_legs` | nabriis |
| `gear_mainHand` | nabriis |
| `gear_neck` | nabriis |
| `gear_offHand` | nabriis |
| `gear_ring` | nabriis |
| `gear_shoulder` | nabriis |
| `gear_trinket` | nabriis |
| `generic` | nabriis |
| `material` | nabriis |
| `meal` | nabriis |
| `monster` | nabriis |
| `player` | nabriis |
| `tool_cooking` | nabriis |
| `tool_crafting` | nabriis |
| `tool_fishing` | nabriis |
| `tool_hunting` | nabriis |
| `tool_mining` | nabriis |
| `tool_woodcutting` | nabriis |
