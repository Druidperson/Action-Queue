# Action Queue

A to-do list for Melvor Idle that actually does the work. Pick a skill goal or a Township task, line up the steps, press Start and go to bed. The queue runs them one after another and picks up where it left off.

This used to be three mods: Action Queue, Skill Trainer and Township Task Helper. They're all back in this one now, so it's the only thing you need to install. If you still have Skill Trainer or Township Task Helper, uninstall them.

## Getting started

Action Queue adds two buttons to the bottom-right menu:

- The chart button opens the Train window. Pick a skill and a goal.
- The list button is your queue.

They're there on every page. Where the game hides that menu, like the Bank or Combat, the two buttons stay in the same corner on their own.

Township tasks also get a green play button next to every requirement. Click one to plan that task.

Once there's something in the list, press Start and walk away.

## Train a skill

Open the Train window, choose a skill, then choose what you're after:

- A level, like Smithing 40
- An amount of an item, like 500 Bronze Bars

The item list is grouped the way the game groups its recipes, like Standard Bars, Bronze Gear and Iron Gear for Smithing.

Make 500 Bronze Bars and the queue mines the ore, smelts it and stops at 500. If you already have some of the ore in your bank, it uses that first.

Aim for a level and it works out the best method for each stretch of the climb. It counts everything a method takes, materials included, so you never end up farming ore for hours to earn a few points of XP. It only switches methods when a clearly better one opens up. If a better method is held back by another skill, like iron bars needing Mining, it checks whether training that skill first gets you there sooner.

Some recipes need things the queue can't gather or craft directly. Feathers, compost and shards come from the shop. Herbs get grown in Farming. Seeds, gems and other drops come from whatever drops them fastest: a skill, a safe fight, a Thieving target that's safe for you, or something you open like a Bird Nest or a Herb Sack. Ash and Charcoal come from burning logs, and Perfect dishes from cooking. Potions come from their Herblore recipe at every tier, but the tier you brew depends on your mastery of that recipe (tier II from mastery 20, III from 50, IV from 90). If you ask for a tier your mastery can't brew yet, the window tells you the mastery it needs. Items you upgrade in the bank, like (G) Adamant Shield from (S) Adamant Shield, Gold Bars and GP, plan through the upgrade: the queue gets the parts, then asks you before each upgrade that costs GP. When a source exists but you're not high enough for it yet, the window names the level instead of saying there's no source. If the queue still can't get something, it shows up as a step for you to do yourself, and the queue waits there until you have it.

Cooking burns food, so the queue gathers extra raw food to cover it. If a craft runs short anyway, it goes back, gathers what's missing and carries on.

## Skills it can train

Woodcutting, Mining, Fishing, Cooking, Smithing, Fletching, Crafting, Runecrafting, Herblore, Firemaking, Thieving, Summoning, Astrology, Magic, Agility, Farming, Cartography, Archaeology and Harvesting, plus the combat skills: Attack, Strength, Defence, Hitpoints, Ranged, Prayer and Slayer. Township trains through Township itself.

- Firemaking, Thieving and Astrology don't make anything you'd ask for, so they only take level goals. Firemaking cuts the logs it needs first.
- Thieving only runs when it's safe while you're away: food equipped and auto eat set above the target's biggest hit. If your food runs out, the queue stops.
- Summoning shards come from the shop. It uses the ones in your bank first.
- Magic trains with Alt Magic, using your runes. Superheat turns ores into bars, and Just Learning and Item Alchemy are cast on something the queue can gather or make, like arrowtips or bars. Alchemy goes for the item that makes the most GP. Rags to Riches II and III only need runes, so they train Magic too and count as a way to get gems. Your other bank items are never used.
- Harvesting shows up once the Abyssal realm is unlocked.
- Farming plants on your unlocked plots with seeds you own, waits for the crops and harvests them. Compost you own goes on first, and a Farming goal offers to buy some. While crops grow, the queue works on other steps. If a crop needs a kind of plot you haven't unlocked yet, like a Herb plot, the queue asks you before unlocking one with GP.
- Cartography makes paper from logs, or surveys the map around where you stand.
- Archaeology digs at sites where you have a map with charges, and picks the map and your tools. With no map, the goal offers to make one first. If you haven't found a dig site yet, the goal finds one: it surveys in Cartography one hex at a time toward the closest site, travels onto it (asking first when a trip costs GP) and that discovers it.

## Queue anything with a right-click

Right-click a rock, tree, fishing spot, Thieving target, constellation, Firemaking log or a recipe in Smithing, Fletching, Crafting, Runecrafting, Herblore or Summoning. You get a small window where you pick how long to keep at it, like 3 hours of mining Iron, or an amount of what it makes, like 500 Iron Ore. Add a few in a row and you've got your night planned.

The time only counts while the step is actually running, so pausing the queue or closing the game doesn't eat into it. Crafting steps get their own materials when they run out, and that time counts too. Shift + right-click gives you the browser's normal menu.

## Make 1 and Max upgrade

The crafting screens (Smithing, Fletching, Crafting, Runecrafting, Herblore and Summoning) get a Make 1 button next to Create. It makes one of what you have selected and stops, getting the materials first if you need them. Handy when you just want one new helmet and not 40.

In the bank, items that can be upgraded get a Max upgrade button. It takes the item as far up its upgrade chain as you can go right now, like Rune Platebody to (S) to (G), and gets the bars it needs. It tells you what stops the next upgrade, and every upgrade asks before spending GP.

## Agility course builder

Pick Agility in the Train window and it shows which empty slots it can fill, with a Build my course button. An Agility goal fills them first too.

- For each empty slot, it picks the obstacle with the most XP per second that you can build and that has no negative bonus.
- Nothing gets built until you say so. The queue shows the obstacle, its cost and bonuses, and waits for Build or Skip.
- If an obstacle needs items, like logs, the queue gathers them first. GP has to be in your bank already.
- It never replaces an obstacle you've built.

## Combat

Combat skills train by fighting, with the gear you have on. The queue picks the fight with the best XP per hour that's safe while you're away. Safe means food equipped, auto eat above the monster's biggest hit (special attacks and the combat triangle included), and nothing that can take half your HP in one hit. If your food gets low, the queue stops before it runs out.

- It sets the attack style that trains your skill and puts yours back when the step ends.
- Attack and Strength need a melee weapon, Ranged needs a bow and ammo, Magic needs a magic weapon and a spell. If another equipment set has the right weapon, the queue switches to it, and back when the goal is done or you stop it. If not, it waits for you.
- Prayer turns on your best prayer. When points run low it picks up the bones the fight drops and buries them, along with any in your bank, then prays again. With none left it keeps fighting with the prayer off until bones drop. It picks monsters that die fast and drop good bones, since that's what keeps a prayer going.
- Slayer fights in Slayer areas you can enter, or on your Slayer task. With no task, it asks before rolling one and tells you how many of that tier's monsters are safe for you.
- If you start a fight yourself while the queue runs, it pauses and leaves your fight alone.

You can also pick a prayer for any fight, in the Train window for combat skills or the Township window for monster tasks. Automatic picks the best one you have for what you're training (accuracy for Attack, max hit for Strength, evasion for Defence and Township fights). The queue keeps it going by burying the bones the fight drops, and if it runs out it keeps fighting without it until more drop. It's off by default and remembers your last pick.

If you play while the queue runs and eat yourself, turn on "Fights don't need auto eat" in the mod settings. Fights then count as safe without auto eat, but it still won't fight anything that can hit for half your HP. For a single Township fight, use the checkbox in its window instead (see below).

## Township tasks

Every requirement in your Township task list gets a green play button. Press it and you see the steps for exactly what you still need. Already have the logs? That step is skipped. Not high enough level? You find out right away.

- Stardust and Golden Stardust: the plan takes you to Astrology and asks which constellation to study, or uses the best XP per hour.
- Drops: for items that only drop, like Bird Nests or Bones, it picks the quickest way, a skill that drops it or a fight that's safe for you. It checks your Slayer task too. You can always pick a different tree or monster.
- Monster tasks show how the enemy attacks, what it's weak to and where to find it. You can check your food and swap equipment sets without closing the window.
- If a monster task isn't safe while you're away, like a boss that hits harder than where your auto eat starts, the window says why. Tick "I'll stay and eat myself during this fight" and you can still add it. The queue then runs that fight without waiting for auto eat, so stay and eat. If you don't, you can die and lose an item. A monster that can kill you in one hit from full HP, or having no food equipped, still can't be added.
- Dungeon bosses, like Mumma Chicken, run the whole dungeon from the first room. One run counts as one kill of the boss.
- XP tasks use the same planner as the Train window and switch methods as you level up.
- If it can't find where an item comes from, it points you to the wiki.

## Selling what a goal makes

Tick "Sell what it makes, and what's left over at the end" in the Train window and the queue sells what a level goal crafts as it goes. When the goal is done it also sells the leftovers its steps made, like bars or ore it didn't end up needing. Anything you had before the goal started is never sold.

## The panel

- Start, pause, resume and stop
- See how long is left and roughly when it'll be done
- Move steps up, down or to the top, or remove them
- Do this first runs a step right away without moving it in the list
- Finished steps leave the list on their own (you can turn that off in the settings)
- Clear Queue removes finished steps, Clear All empties the list
- Drag the panel anywhere, it remembers where you put it
- It won't queue the same step twice

Your queue is saved per character, so it's still there after a reload.

## Settings

- Auto-start begins the queue as soon as you add something
- Auto-sell sells the extras a step makes, never anything you already owned
- Buy from the shop without asking, for things like feathers, shards and compost
- Clear finished steps automatically, so the queue only shows what's left
- Work on other steps while crops grow, then come back for the harvest
- Claim mastery tokens automatically while the queue runs, so they don't clog your bank. It never claims past a full mastery pool.
- Prefer mastery XP when training a skill
- Fights don't need auto eat

They're all in the mod settings. The first three are also buttons at the top of the panel, and mastery is in the Train window.

## It asks before spending

Anything that costs something stops and asks you first, with a Skip button if you'd rather not. The only exception is shop purchases when you turn on "Buy from the shop without asking". That one's off by default. Agility obstacles, Slayer tasks and dig site maps always ask.

## For mod makers

Other mods can add steps through `mod.api.actionQueue` (or `window.actionQueue`). The API covers adding and removing steps, starting and stopping the runner, settings, shop helpers, ask steps and adding your own button next to the queue button. The training planner is on `window.skillTrainer`.

## Tests

There's a test suite in `tests/action-queue.tests.js`. Load your game with the mod on, paste the file into the browser console and run `await AQTests.run()`. It puts back your queue, settings and anything it adds to your bank. Keep the game in front while it runs, the game pauses when it's hidden.

## Bugs and ideas

Found a bug or have an idea? Open an issue. Say which skill, goal or Township task you picked and what you expected to see.

## License

MIT, see [LICENSE](LICENSE).
