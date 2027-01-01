# Units

Units are trained in cities. All of them cost Build, and most take Fuel and Living too. Soldiers and Colonists also **take people out of the city**.

| Unit | Build | Fuel | Living | People | Moves | Strength | Sees |
|---|---|---|---|---|---|---|---|
| **Scout** | 10 | 2 | 1 | - | 3 | 1 | 3 |
| **Carrier** | 12 | 1 | 1 | - | 3 | - | 2 |
| **Prospector** | 14 | 2 | 1 | - | 2 | - | 2 |
| **Colonist** | 24 | - | 2 | 1 | 2 | - | 2 |
| **Warrior** | 18 | 4 | 1 | 1 | 1 | 4 | 2 |
| **Thrower** | 22 | 4 | 1 | 1 | 2 | 2 | 3 |
| **Lancer** | 28 | 8 | 2 | 1 | 2 | 7 | 2 |
| **Colossus** | 50 | 16 | 4 | 2 | 1 | 13 | 2 |

Throwers, Lancers and Colossi need a **Barracks**, and the right technology: *Ballistics*, *Alloy Arms* and *Core Tapping*.

## Peaceful units

**Scout.** Fast and cheap, and never needs supply. Use it to find elements, city sites and other races.

It can also **forage** (<kbd>G</kbd>): it gathers Food near your nearest city and brings it in, 3 a trip, over and over by itself. It uses hexes in your land or unclaimed ones, up to 5 hexes from the city, and needs no Harvester and none of the city's people. It carries on until you give it another order.

It's your envoy as well. Take it into another race's city, or right beside it, and press <kbd>O</kbd> to [open relations](diplomacy.md#meeting-a-race): **+10 ties** each way. It works once with each race, and the Scout isn't used up.

**Colonist.** Founds a city with <kbd>F</kbd>, and is used up by it. The site must be at least 4 hexes from every other city, and not on another race's land. The new city starts with 1 person and 4 Food, so it needs a food Harvester quickly, or a Scout foraging for it.

**Prospector.** The most versatile unit in the game:

- **Survey** (<kbd>E</kbd>): shows what's under this hex and the ones around it
- **Mine** (<kbd>R</kbd>): digs a mine here, for 6 Build
- **Pave** (<kbd>V</kbd>): press it twice to pave this hex, or click one beside it, even outside your land. **Click a city or a hex further off and it lays the whole road by itself**, one hex a turn. Before you click, it shows the route and what it will cost. If you run out of Road it waits for more
- **Bridge**: right-click a Barrier hex beside it. Costs 12 of your Road element
- **Salvage**: right-click an enemy building, road or wall beside it, during a war, to strip it for materials
- **Take down your own building** (<kbd>X</kbd>, twice): stand on it once nobody works there. If it has workers, click the building and stand it down first. You get its material back, 4 a turn

**Carrier.** Runs a route between two cities by itself, with up to 10 of something. Between your own cities, it takes what one has spare to where it's wanted. To another race's city, it [trades](diplomacy.md#trade).

## Soldiers

**Warrior.** Slow, but anyone can train one. Mostly a guard: one in each border city makes an attack cost something.

**Lancer.** The soldier for attacking: nearly twice a Warrior's strength, and it keeps up with the war.

**Thrower.** Hits from up to 2 hexes away with munitions, and nobody hits back. What a throw does depends on what the element is to the target. See [War](war.md#throwing).

**Colossus.** Very strong, very slow, very expensive. Send it at a city that nothing else can take.

Soldiers have three needs: **supply** (being near home, a Depot or a Fort), **Fuel** (1 for each soldier every 3 turns) and **time to heal**. [War](war.md) covers all three. Scouts need none of this.

## Movement and healing

- Ordinary ground costs 1 move, rough ground 2, and high peaks 3. **A road costs half a move** whatever is under it, and anybody can use yours.
- *Pathfinding* gives every unit +1 move.
- *Trailcraft* makes rough ground cost 1 move and high peaks 2. Worth having early if a city sits in frost, forest, fen or crags. A unit with only 1 move gains nothing until you have *Pathfinding* too.
- Every unit has 10 health. It heals 2 a turn, or 4 in one of your cities.
- Right-click a faraway hex and a unit keeps walking there over the next turns.
- <kbd>Q</kbd> makes a unit hold its ground and dig in, for +25% defence.

**Next:** [Ground, roads and walls](ground.md)
