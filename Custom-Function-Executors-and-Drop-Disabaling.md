# Custom Behavior Configuration

## Overview

BTC allows additional behavior to be configured on living entities and Trial/Structure Cores, and Containers using vanilla commands and NBT data.

Available features include:

- Random function execution when a living entity dies
- Random function execution from Trial/Structure Cores, and Containers (Pots, Chests, Barrels, etc.)
- Item drop control
- Experience drop control

All configuration is performed using vanilla `/data` commands.

---

# Living Entity Functions

## Overview

Living entities can store a list of functions.

When the entity dies, one function from the list is selected at random and executed.

Functions execute at the entity's location and use the entity's rotation.

---

## Adding Functions

Add a function:

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] Functions append value "<function id>"
```

Add multiple functions:

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] Functions append value "<function id>"
data modify entity @e[type=zombie,limit=1,sort=nearest] Functions append value "<function id>"
data modify entity @e[type=zombie,limit=1,sort=nearest] Functions append value "<function id>"
```

Replacing the List:
```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] Functions set value ["<function id>", "<function id>"]
```
---

## Viewing Functions

```mcfunction
data get entity @e[type=zombie,limit=1,sort=nearest] Functions
```

---

## Removing Functions

Remove all functions:

```mcfunction
data remove entity @e[type=zombie,limit=1,sort=nearest] Functions
```

---

# Item Drop Control

## Overview

Item drops can be enabled or disabled for any living entity.

When disabled, the entity will not drop its normal loot when it dies.

---

## Disable Item Drops

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] DropsItems set value false
```

---

## Enable Item Drops

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] DropsItems set value true
```

---

## View Current Setting

```mcfunction
data get entity @e[type=zombie,limit=1,sort=nearest] DropsItems
```

---

# Experience Drop Control

## Overview

Experience drops can be enabled or disabled for any living entity.

When disabled, the entity will not drop experience when it dies.

---

## Disable Experience Drops

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] ExperienceDrops set value false
```

---

## Enable Experience Drops

```mcfunction
data modify entity @e[type=zombie,limit=1,sort=nearest] ExperienceDrops set value true
```

---

## View Current Setting

```mcfunction
data get entity @e[type=zombie,limit=1,sort=nearest] ExperienceDrops
```

---

# Block Stored Functions

## Overview

Blocks of sorts, like the Trial Core (Which most of this is relevant to), the Structure Core (Which most of this is relevant to), and the Container (Chests, Pots, and Barrels) can store a list of functions.

When activated, one function from the list is selected at random and executed.

Like stated most of this section applies to both the Trial and Structure Core, but all is relevant to the Container Blocks, the section named Chance to Run is exclusively for the container blocks `Chest`, `Trapped Chest`, `Barrel`, `Decorated Pot`, and BTC `Fancy Pots` (all colors), and any modded blocks that extend `ChestBlockEntity` (To work the modded chest (of sorts) needs to use the `ChestBlock.FACING` property).

Functions execute from the center of the Block's and use the Block's facing direction if applicable.

---

## Adding Functions

Add a function:

```mcfunction
data modify block <x> <y> <z> Functions append value "<function id>"
```

Add multiple functions:

```mcfunction
data modify block <x> <y> <z> Functions append value "<function id>"
data modify block <x> <y> <z> Functions append value "<function id>"
data modify block <x> <y> <z> Functions append value "<function id>"
```

Replacing the List:
```mcfunction
data modify block <x> <y> <z> Functions set value ["<function id>", "<function id>"]
```

---

## Viewing Functions

```mcfunction
data get block <x> <y> <z> Functions
```

---

## Removing Functions

Remove all functions:

```mcfunction
data remove block <x> <y> <z> Functions
```

---

## Chance to Run (Containers)

This is exclusive to Container Blocks.

To modify the chance of a function running when opened you can modify the NBT named `ChanceToRun`. Chance to run is a float value and is exclusive for 0f-1f. The number you insert acts as a percent chance of happening, with the default being set to 1f (100%). However if you were to set the value to 0.5f there would be a 50% chance of any function running. The chance to run is checked first, then in the case of multiple functions in the list then a random one is chosen to be run in the case of the chance to run passing (RandomFloat < ChanceToRun).

Changing `ChanceToRun`:

```mcfunction
data modify block <x> <y> <z> ChanceToRun <0f-1f>
```


---

# Notes

- Functions use standard Minecraft function identifiers.
- Function lists are saved with the entity or block.
- Living entity functions execute when the entity dies.
- Block functions execute when the Trial Core is activated, Structure Core is placed (a second time, so nbt copying doesn't work) via a structure, and Container is broken (pots), or opened (chest, barrels, etc.).
- Item drops and experience drops can be controlled independently.
- Multiple functions can be assigned to the same entity or Block (Trial/Structure Core, and Containers).
- Function selection is random when more than one function is present.