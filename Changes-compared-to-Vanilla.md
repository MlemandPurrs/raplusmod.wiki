## Structures 

- Normalized animation speed on all buildings. 
- All structures have an death sequence now that plays when they get destroyed.
- All base Buildings, most Defenses and Superweapons leave behind an building husk when destroyed.
The building husk always has 20k HP and burns for 200 Dmg a tick until it perishes. Building husks cannot be restored, only removed.
- Removed the bib infront of several buildings: Construction Yard, Power Plant, Advanced Power Plant, Tech Centers, Helipad. This change ensures they can be properly walled in.
- All Support Powers charging pause when on low-power.
- Added seperate queue for France's Fake Structures.
- Expanded the Fake structure roster to include all base buildings. Fake structures now follow the building tech-tree. Some of them require an real version of them first being built and present in order the Fake to become available for building.
- Fake structures are built consistent at 1/4 price of real.
- On many structures expanded tooltip to include hint about Spy Infiltration.
- Structures can be EMP'ed, resulting in pause of production, power outage (if it was an power plant), or its armament getting paused (if it was an Defense)
- Mine and Gem Mine: to get Antfestation to work, had to turn them ground-passable. As an side-effect this resulted in their minimap color not displaying. 
update: To get them targetable for Eco Sabotage power, had to restore their impassable footprint, at the same time was needed them to be impassable for Antfestation in order to function. Reached a compromise of expanding their size by one cell below that is set to passable for the Giant Ant to spawn there. As an side effect one Ore or Gem patch that was placed right below the Mines will be missing, causing that to be an empty cell.

### Construction Yard
- Provides 30 Power.
- Armor type changed to Concrete from Wood. 

### Barracks
- Can be built right-away, doesnt require Powerplant.
- Projects an aura of healing with radius 2c256. Infantry within this radius will self-heal, similar to Hospital enabled regeneration.
- Constructing an Barracks gives 2 free Rifle Infantry units.

### Kennel
- Made available for both Allies and Soviet.

### Refinery
- Can be built right-away, doesnt require Powerplant.
- Replaced with customized ERCC refinery.
- Cost increased to 1500 from 1400. 

### Ore Silo
- Provides passive income over time, that gets paused when low on power.
- Cost bumped to 150 for it's new utility. 

### War Factory
- Second exit cell added so that its production cant be blocked with one vehicle.
- Can be powered down to consume Power. 

### Service Depot
- Cost to 800 from 1200.
- Can be powered down to consume Power.
- On most Soviet countries selectable, an extra support power of that Nation gets provided by Service Depot, mostly in combination with another structure as prerequisite. 

### Radar Dome
- Cost reduced to 1000 from 1800.
- On Soviets, Spy Plane support power is stored and charged by the Radar Dome, instead of Airfield 
- On most Allied countries selectable, an extra support power of that Nation gets provided by Radar Dome, mostly in combination with another structure as prerequisite. 

### Tech Centers
- Cost bumped to 2000 from 1500.
- Build limit of 1. 
- The Tech Center can be infiltrated by an Spy/Saboteur to unlock production of your country's tech unit.

### Airfield
- Made one of the right corner cells ground passable in order to allow Passengers board Cossack Planes.
- Capturing an Airfield as Allied grants you the ability to build Spitfire and Tornado planes. For now they are clones of their soviet counterparts.
- Airfield recharges only Paratroopers anymore. 

### Helipad
- Made the two front cells ground passable after cutting bib.
- Capturing an Helipad as Soviet grants you the ability to build Hind and Mi-2 Scout helicopters.
- Added Paratroopers for Allied too, gets charged on the Helipad. 

### Shipyard and Sub Pen
- Cost set to 750 for both.
- Grants Sonar Pulse power on its own, no longer can be infiltrated.
- Submarine detection reduced to 5c from 10c. 

## Defenses
- All walls changed to have Concrete armor type(exception: Wooden Fence)
- Added buildable Gates.
- All defenses yield no Infantry when sold.
- Stealth detection radius fixed to 3c0 for all Defenses. 

### Pillbox
- Made available for both Allied and Soviet.
- Added hint about default Rifle Infantry in it.
- Cost to 500 with sell-value of 400.
- Detects Stealth only when manned.

### Camo Pillbox
- At default an Rocket Solder is in it.
- Cost to 800 with sell-value of 650.
- Detects Stealth only when manned. 

### Flame Turret
- Flame Tower renamed to Flame Turret.
- Now has 2 different armaments. Uses an TD-style flamespray at close range and the Fireball launcher at distance. Reduced number of Fireballs per salvo to 1 from 2. 

### Guard Tower (NEW)
- Added as unique defense for Turkey. Requires Tech Center to be built. Cost 1000.
- Specialised anti-infantry defense structure. Shoots Sniper rifle. 

### Gun Turret
- Turret renamed to Gun Turret.
- Cost to 700 from 800. 

### Grand Turret (NEW)
- Added as unique defense for Greece. Requires Tech Center to be built. Cost 1500.
- Triple-barreled Artillery base defense. 

### AA Gun
- Tweaked its weapon to miss every once in a while. 

### Camo Sam Site (NEW)
- Soviets can build an additional version of the SAM Site. This version is stealthed and pop-up to attack. 

### Gap Generator
- Made available for both Allied and Soviet.
- Cost to 1000 from 800.
- Built in Structures queue instead Defense.
- Radius of Shroud generation increased to 9 from 6.

## Tech Structures 

- Tech structures leave behind an husk when destroyed. 
- NYI: They will able to restore themselves over time when destroyed, becoming available again.
- Bio Lab tech structure changed into Nuclear Reactor. Provides 300 Power.
- Appearance of Forward Command structure changed to become faction neutral, it no longer features the soviet symbol above the entrance. 

## Infantry 

- Shrinked all Infantry to Tiberian Dawn size.
- Passenger Pip Color now depends on tech tier of Infantry, green for low, yellow for medium, red for high tier, exception is unarmed infantry, those appear blue.
- Made each civilian use their own appearance. 

### Rocket Soldier
- Adjusted tooltip to hint about not able to use AA weaponry when in Pillboxes.
- Added 1 ammo to link its AA and AG weaponry. what this means is that it cant bypass reload to fire both types of rockets at once. 

### Engineer
- Changed to classic RA method of building capture for player owned buildings. 

### Medic and Mechanic
- Range of heal or repair reduced to 2c from 4c 

### Spy and Thief
- Updated tooltip with describing Espionage mechanic on Spy.
- Can enter Refinery to steal credits.
- Can enter Techcenters to unlock Tech unit of your faction.
- Spy can hijack Vehicles.
- Thief renamed to Saboteur.
- Saboteur can enter Buildings to damage them for 20% of hitpoints in addition to Thief functions. 

### Tanya
- Is Amphibian, can traverse Water terrain and cross Rivers without a ford. 

### Volkov (NEW)
- Commando type unit for Soviet.
- Is armed with explosive gun.
- Resistent to Sniper bullets.
- Cannot be crushed unless its a Mammoth Tank. 

### Sniper (NEW)
- Made available as unique unit for Britain. Requires Tech Center to be built. Cost 900
- Has terrainset dependant appearance displaying camouflage for theatre of war.
- Cloaked when standing still. Can be ordered to prone, reducing its movespeed by 50% yet allowing it to move unseen.
- Given a magazine of 10 with a reload. 

### Grenade Launcher (NEW)
- Added as unique unit for France. Requires Tech Center to be built. Cost 450.
- Weapon is like Grenade with longer range.
- Always explodes on death. 

### Machine Gunner (NEW)
- Added as unique unit for Germany. Requires Tech Center to be built. Cost 400.
- Its weaponry is similar to Jeep machinegun, with an change it strafes one cell further.

### Anti-Air Soldier (NEW)
- Added as unique unit for Spain. Requires Tech Center to be built. Cost 600.
- Has an portable SAM launcher.
- Cannot attack ground units.
- Cannot fire out of Pillboxes. 

### Shotgunner (NEW)
- Added as unique unit for Italy. Requires Service Depot to be built. Cost 225.
- Shotgun is close range and deals good damage per shot against Infantry.
- Moves fast.

### ATGM Soldier (NEW)
- Added as unique unit for Greece. Requires Tech Center to be built. Cost 600.
- Has an long ranged anti-tank rocket that explodes better than default rocket soldier.
- Cannot attack air units.
- Moves slow. 

### Commando (NEW)
- Added as unique unit for Turkey. Requires Tech Center to be built. Cost 1000.
- No build-limit on how many you can train.
- Is armed with same weapon as Rifle Infantry.
- Can C4 buildings.
- Cloaked when standing still. Can be ordered to prone, reducing its movespeed by 50% yet allowing it to move unseen. 

### Shock Trooper
- Requires Tech Center.
- Changed weaponry to not fire from within Pillboxes, added hint about it into tooltip.
- Can charge up unpowered Tesla Coils.
- Cost increased to 475.
- Health increased to 7000 from 5000. 

### Bomb Dog (NEW)
- Added as unique unit for Ukraine. Requires Service Depot to be built. Cost 625.
- Explodes on death, leaps to Vehicles.
- Moves slower than regular dog. 

### Chemical Trooper (NEW)
- Added as unique unit for Belarus. Requires Tech Center to be built. Cost 700.
- Uses spray type chemical weapon at close range.
- Moves slow. 

### Mortar Infantry (NEW)
- Added as unique unit for Kazakhstan. Requires Radar Dome to be built. Cost 500.
- Functions like micro-artillery.
- Moves slow. 

### RPG Trooper (NEW)
- Added as unique unit for Uzbekistan. Requires Flame Turret and Tech Center to be built. Cost 600.
- Shoots an slow rocket that explodes similar to an fireball launcher projectile on impact.
- Explodes on death. 

### Dushka Infantry (NEW)
- Added as unique unit for Turkmenistan. Requires Tech Center to be built. Cost 700.
- Can deploy into an MG Nest. MG Nest uses same weaponry as Pillbox, has far less durability than Pillbox. 

### Flak Trooper (NEW)
- Added as unique unit for Karelia. Requires Tech Center to be built. Cost 600.
- Carries an watered down version of Flak Truck's gun.
- When inside Pillboxes can attack only ground units. 

### Chrono Soldier (NEW)
- Added as tech unit for Italy. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 900.
- Its armament shoots an energy beam that causes Vehicle, Ships and Buildings to overload and malfunction.
- Can teleport like Chrono Tank.
- Can be Chronoed.
- Doesnt get Teleported back if Chronoed. 

### Technician
- Has an proper passenger weight now. 

## Vehicles 

- All vehicles can be EMP'ed, resulting in temporary loss of movement capability and pausing of any its armaments until the effect has worn off.
- Passenger Pip Color now depends on tech tier of Vehicle, green for low, yellow for medium, red for high tier, exception is unarmed or utility vehicles, those appear blue.
- Passenger weight set to 2 for all Vehicles, exception are Mammoth Tank(and its derivatives), M.A.D Tank, MCV, Tank Destroyer, ICBM Launcher and Behemoth. Those have 4 weight with the Behemoth having 8.
- Added fake doubles of Light Tank, Medium Tank, Artillery, MCV, Supply Truck, MGG for being built by France.

### Harvester
- Cost to 1200 from 1100
- Soviet harvesters are armed with same Machinegun as allied Jeep. 

### Jeep
- Can be carried by Chinook.
- Added weakened Scout variant that appears only at start. 

### Flak Truck
- Mobile Flak renamed to Flak Truck.
- Turret turnspeed to 7 from 10.
- Can carry one Infantry.
- Can be carried by Chinook. 

### Mobile Repair Truck (NEW)
- Added as unique unit for Uzbekistan. Requires Service Depot and Tech Center to be built. Cost 700.
- Functions like a fast moving Mechanic.

### APC
- Cost to 650 from 850.
- Regular boxy APC transfered to Allies.
- Added wheeled and turreted Soviet variant that has less Health more Speed than allies counterpart.
- Can be carried by Chinook when empty. 

### Mobile Bunker (NEW)
- Added as tech unit for Greece. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1200.
- Can carry up to 5 Infantry into Battle, that are then capable of firing from out the Pillbox on top.
- Is armed with a Chaingun on its own. 

### Light Tank
- Cost to 600 from 700.
- Added secondary Rocketpod attack.
- Can be carried by Chinook. 
 
### Scout Tank (NEW)
- Added as summoned unit for Turkmenistan. Cost 600.
- Is armed with an 70mm cannon that is between Medium Tank and Heavy Tank in combat strength. 

### Medium Tank
- Cost to 700 from 850.
- Added secondary MG attack. 

### Phase Tank (NEW)
- Added as unique unit for Italy. Requires Tech Center to be built. Cost 900.
- Is capable of cloaking, even while on the move similar to Phase Transport.
- Otherwise identical to Medium Tank minus the secondary machinegun. 

### Heavy Tank 1-B (NEW)
- Single-barrel turreted variant of heavy tank. Available to any Soviet. Cost 850.
- Is an simply economic alternative, having same HP and speed as regular Heavy Tank. 

### Mammoth Tank
- Tooltip adjusted to hint about it's extra capabilities (crushing walls, self-healing) 

### Tesla Mammoth (NEW)
- Added as tech unit for Russia. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 2400.
- Is armed with Tesla coil weapon and anti-air rocket pods.
- Can crush concrete walls.
- Self-repairs when under 50% health. 

### Flame Mammoth (NEW)
- Added as tech unit for Ukraine. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1600.
- Is armed with dual Flamethrower weapon and anti-tank rocket pods.
- Can crush concrete walls.
- Self-repairs when under 50% health. 

### Grand Cannon (NEW)
- Added as tech unit for Turkey. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1200.
- Carries one Cruiser gun.
- Otherwise behaves like Artillery. 

### Minelayer
- Cost to 700 from 800.
- Minelayers of Karelia are armed with Machineguns.

### Mole Minelayer (NEW)
- Added as tech unit for Spain. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1400.
- Its weaponry acts like subterranean Artillery. 

### Flak Tank (NEW)
- Added dedicated mobile anti-air unit for Allies. Available to every Allied nation.
- Requires Radar Dome and Service Depot. Cost 700.
- Armed with same Flak weapon as Flak Truck, and two extra anti-air rocket pods that reload slow.
- Durability-wise is the same as Light Tank.
- Detects cloaked units in 3c Radius.
- Can be carried by Chinook. 

### Mobile SAM (NEW)
- Added as tech unit for Turkmenistan. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 750.
- Sports an SAM battery firing in volleys of 3x Rocket Soldiers AA missile. 
- Low durability and same speed as Flak truck.

### Tank Destroyer (NEW)
- Added as tech unit for Germany. Requires Service Depot and Tech Center to be built and an rival Tech center infiltrated. Cost 1200.
- Its cannon packs an punch over the distance and its durable yet slow moving. 

### Self-propelled Gun (NEW)
- Added as unique unit for Turkmenistan. Requires Service Depot and Tech Center to be built. Cost 800.
- Acts like an mobile Gun turret. 

### Mobile Radar Jammer
- Continues to function when in a naval Transport. 

### Mobile Headquarters (NEW)
- Added as unique unit for Karelia. Requires Radar Dome and Tech Center to be built. Cost 1000.
- Detects cloaked units within sight-radius.
- Boosts damage and healing rate of friendlies within 4c radius.
- Is armed with same machinegun as allies Jeep. 

### Chrono Tank
- Doesnt get teleported back when Chronoed.

### Phase Transport
- Cost 950 form 1000.
- Chassis gained new appearance.
- Is armed with anti-air rockets via turret on top, has turn to face target for using anti-ground rockets. 
- Can carry 3 Infantry, down from 4.

### Hellhound (NEW)
- Added as unique unit for Spain. Requires Service Depot to be built. Cost 800.
- Is an wheeled Light Tank armed with Flamethrower.
- Explodes on death. 

### Assault APC (NEW)
- Added as unique unit for Turkey. Requires Tech Center to be built. Cost 800.
- Has an turret with twin-linked Mortar.
- Can transport up to 3 Infantry. 

### Mobile GAP Generator
- Made available for both Allied and Soviet.
- Cost to 800 from 1000.
- Can be toggled on-off via Deploy command. 

### Mirage Tank (NEW)
- Added as tech unit for France. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1350.
- Can change apperance to any Allied Vehicle to fool the opponent. Loses disguise when attacking.
- Weaponry is that of Medium Tank cannon. 

### Tesla Tank
- Immune to EMP. 

### Demolition Truck
- Can disguise as an Supply Truck.
- Detonates from within naval Transport if it sinks.
- Detonates when Iron Curtained or Chronoshifted. 

### M.A.D Tank
- Made into Belarus special unit. No longer available for all Soviet.
- Loses Iron Curtain when ordered to Detonate, if had it on.
- Its weaponry has been tweaked during buildup to force Infantry to prone and slowdown Vehicles with each thump.
- Its explosion at the final thump has been tweaked to deal damage to Vehicles and Buildings only. Halved its damage to Vehicles.
- Takes slightly longer to finish charging-up.
- Cost to 1500 from 2000. 

### Tank Hunter (NEW)
- Added as unique unit for Kazakhstan. Requires Tech Center to be built. Cost 650.
- Fast armored car that is armed with anti-tank Rocket.
- Cannot attack Air units.
- Added an Scout variant that appears at game begin for Soviet player. 

### Behemoth Tank (NEW)
- Added as tech unit for Belarus. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 3000.
- Build limit of 1.
- Artillery tank of majestic proportions.
- Fires two pairs of 203mm shells then Reloads for long.
- Has chaingun pods to use against Infantry.
- Can crush concrete walls.
- Self-heals when under 50% health.
- Slowest vehicle in the game. 

### Heavy APC (NEW)
- Added as tech unit for Turkmenistan. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 800.
- Can carry up to 8 Infantry.
- Immune to Mines.
- Is armed with a Flamethrower. 

### MCV
- Cost to 2500 from 2000.
- Added cheaper variant for Uzbekistan, that still builds at same time as regular. 

### Supply Truck
- Requires an Refinery for becoming available to build. 

### Stalin's Fist (NEW)
- Added as unique unit for Belarus. Requires Iron Curtain to be built. Cost 2000.
- Build limit of 1.
- Is an mobile weapons factory. Can deploy into an factory that is capable of producing only low tech and some medium tech vehicles. 

### ICBM Launcher (NEW)
- Added as tech unit for Kazakhstan. Requires Missile Silo to be built and an rival Tech center infiltrated. Cost 800.
- Build limit of 1.
- Explodes like an Demolition Truck on death if had the missile on.
- Launches an nuclear missile. Requires long minimum firing distance. 

## Aircraft 
- Any armed aircraft can attack another aircraft. 

### Badger
- Added Allied recolor variant named B-52
- Added seperate clone or dropping Crates, with less DropRange.

### Chinook
- Can carry most light vehicles.
- Health to 20k from 12k.
- Added Soviet clone that gets built from Airfield. 

### Iroquois Scout (NEW)
- This light-weight helicopter is armed with chainguns and can use depthcharges against submarines.
- AI builds an dumbed down version of this, without the depthcharges.
- Cost 1350.
- Is fast but carries less ammo.
- Soviets have an clone named Mi-2 Scout, that they can only build when captured an Helipad. 

### Apache
- Renamed Apache Longbow to just Apache.
- Gained chainguns in addition to rockets.

### Hind
- Gained anti-ground rockets in addition to chainguns.
- Made available for all Soviet. 

### MI-2 Scout
- Added as unique unit for Uzbekistan.
- Was supposed to have an Flare gun that shoots flares that illuminated where they land until they expired. Idea could not be implemented. Is now unarmed unit.
- Has good sight radius, decent speed and 3c range Detection.
- Can carry one Infantry. 

### Yak
- Hp to 8000 from 6000.
- Weaponry changed to strafe attack.
- Gained ability to drop depthcharges against submarines.
- AI builds an dumbed down version of this, without the depthcharges. 
- Allies have an clone named Spitfire, that they can only build when captured an Airfield. 

### Mig
- Hp to 10000 from 7500.
- Gained anti-air rockets.
- Cost reduced to 1800 from 2000.
- Allies have an clone named Tornado, that they can only build when captured an Airfield. 

### Cossack (NEW)
- Superheavy cargo lifter plane.
- Maximum 1 can be built.
- Can carry up to 16 Infantry or Vehicles. Those can then be ordered to be paradropped via Force Fire.
- Cost 2750. 

### Harrier VTOL (NEW)
- Added as tech unit for Britain. Requires Tech Center to be built and an rival Tech center infiltrated. Cost 1500.
- Rearms like an Helicopter, flies like an Plane. 

### Blackhawk
- Disabled 

### Baloon Mine (NEW)
- Added as unique unit for Italy. Requires Service Depot to be built. Cost 650.
- Its an remote-controlled dirigible mine in the sky, that can deal heavy damage to passing by enemy aircraft if it manages to hit. 

## Naval 

- Shallow mud crossings became passable for Naval units. Ships can cross them while getting slowed down, Submarines will forcibly Surface in order to pass.
- Submarines see less when Submerged and more when Surfaced.
- Submarines cannot be targeted for Repairs when Submerged. 
- Submarines can be ordered to surface via deploy command. Exception: Attack Submarine and why: interferes with deploy order used to make Infantry exit.
- Implemented Sea Mines. An Submarine that hits an sea mine will also momentarily pause its submerging.

### Transport
- Capacity increased to 16. The ship gets slowed down by 50% when more than 8 cargo slots are occupied. 

### Gunboat
- Added secondary machinegun weapon.
- Seperated depthcharges attack to new turret at rear of ship.

### Patrol Boat (Gunboat variant)
- Soviet version of an Gunboat, that they can only build when captured an Shipyard.
- Is armed with anti-ground missile launcher, machinegun and depthcharges. 

### Repair Ship (NEW)
- Added as unique unit for Germany. Requires Service Depot to be built. Cost 750.
- Light support ship that can repair nearby Ships and Submarines.
- Carries up to 3 Sea Mines, that it can lay to destroy unwary enemy Ships and Submarines.
- Sea Mines get restocked when near a Naval yard or an Sub Pen.
- Can detect Submarines. 

### Destroyer
- Seperated depthcharges attack to new turret at rear of ship.
- Strengthened depthcharges attack to throw two at once. 

### Frigate (NEW)
- Soviet version of an Destroyer, that they can only build when captured an Shipyard.
- Is armed with 70mm cannon and same Flak gun as Flak truck.
- Doesnt detect Submarines. 

### Battleship (NEW)
- Added as unique unit for Greece. Requires Radar Dome and Tech Center to be built. Cost 1150.
- Uses same hull as the Destroyer.
- As armament carries singleshot Cruiser's gun, Depthcharge and Pillbox's MG.
- Detects Submarines.

### Cruiser
- Cost reduced to 2000 from 2400.

### GAP Cruiser (NEW)
- Added as unique unit for Spain. Requires Tech Center to be built. Cost 2400.
- As armament carries one of Cruiser's gun, Gunboat's gun at the same time.
- Has mobile GAP generator inbuilt. 

### Missile Cruiser
- Soviet version of an Cruiser, that they can only build when captured an Shipyard.
- Fires up to 4 missiles that explode similar to V2.

### Helicraft Carrier
- Added as unique unit for Britain. Requires Helipad to be built. Cost 1500.
- Support vessel that can be deployed to rearm Helicopters at Sea.

### Submarine
- Cost reduced to 775 from 950.

### Attack Submarine (NEW)
- Submerged multi-role unit armed with torpedoes and grenadelauncher. Cost 950.
- Can carry up to 2 Infantry. Cannot be ordered to surface for Repairs as that interferes with exit on deploy of carrying Infantry. 

### Missile Submarine
- Gained new sprite appearance.
- Cost reduced to 1750 from 2000.
- Removed anti-air attack, seperating it into its own unit. 

### SAM Submarine (NEW)
- Submerged unit with anti-air capabilities. Cost 1250.

### Tesla Boat (NEW)
- Added as unique unit for Russia. Requires Tesla Coil and Tech Center to be built. Cost 850.
- Immune to EMP. 

### Flame Submarine (NEW)
- Added as unique unit for Ukraine. Requires Flame Turret and Tech Center to be built. Cost 800.
- As armament launches the same Fireball as Flame Turret. 

### Sea Scorpion (NEW)
- Added as unique unit for Kazakhstan. Requires Tech Center to be built. Cost 750.
- Quick, light-weight boat armed with Flak cannon.
- Carries up to 3 Sea Mines, that it can lay to destroy unwary enemy Ships and Submarines.
- Sea Mines get restocked when near a Naval yard or an Sub Pen. 

### Magnetic Mine (NEW)
- Added as unique unit for Karelia. Requires Service Depot to be built. Cost 625.
- Dirigible, slow moving sea-mine.
- Cloaked when standing still.
- Can be ordered to detonate via Deploy command or upon sucessfull Attacking. 

### Patrol Boat (NEW)
- Added as unique unit for Turkmenistan. Requires Service Depot to be built. Cost 600.
- Lightweight boat that is armed with MG and a pair of Torpedoes. 

## Support Powers 

- Germany's improved Chronoshift became the default Chronoshift.
- Invulnerability and Chronoshift recharge in 3 min.
- Parabombs is stored on the Tech Center.
- Implemented nation specific Support Powers. 
- Ordering of support powers changed to, from top to down: Nuke, Nation specific power(s), Paratroopers, Spy Plane, Invulnerability or Chronoshift, Sonar Pulse. 
