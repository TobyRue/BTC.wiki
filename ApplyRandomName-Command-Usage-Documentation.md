# ApplyRandomName Command Documentation

## Overview

`/applyrandomname` is a command that assigns randomly generated custom names to entities using a JSON-defined naming pattern. Each part of the name can be selected from a pool of possible values, allowing for procedurally generated names, titles, prefixes, suffixes, ranks, and more.

Every target entity receives its own independently generated name.

---

## Command Syntax

```mcfunction
/applyrandomname <targets> <namePatternJson>
```

### Arguments

| Argument | Type | Description |
|-----------|--------|-------------|
| `targets` | Entity Selector | The entities to rename. |
| `namePatternJson` | JSON Array | Defines how names are generated. |

Requires permission level 2 (operator).

---

# Basic Example

Command:

```mcfunction
/applyrandomname @e[type=minecraft:zombie,limit=5] [{"pool":["Bob","Steve","Greg"]}]
```

Possible Results:

```
Bob
Greg
Steve
Steve
Bob
```

Each zombie gets a random name from the pool.

---

# Name Pattern Structure

The command expects a JSON array:

```json
[
  {
    "pool": [...]
  },
  {
    "pool": [...]
  }
]
```

Each object in the array represents one segment of the final name.

Example:

```json
[
  {
    "pool": ["Ancient", "Forgotten", "Dark"]
  },
  {
    "separator": " ",
    "pool": ["Knight", "Mage", "Hunter"]
  }
]
```

Possible outputs:

```
Ancient Knight
Dark Mage
Forgotten Hunter
```

---

# Separators

Separators are inserted before a segment when it is not the first segment.

Example:

```json
[
  {
    "pool": ["Fire", "Ice"]
  },
  {
    "separator": "-",
    "pool": ["Lord", "King"]
  }
]
```

Possible results:

```
Fire-Lord
Ice-King
Fire-King
```

---

# Styling

A segment may define formatting:

```json
[
 {
   "pool": ["Legendary"],
   "color": "gold",
   "bold": true
 }
]
```

Supported properties:

| Property | Type | Description |
|-----------|---------|-------------|
| `color` | String | Minecraft formatting color |
| `bold` | Boolean | Makes text bold |
| `italic` | Boolean | Makes text italic |
| `underlined` | Boolean | Underlines text |

---

## Example

```json
[
  {
    "pool": ["Legendary"],
    "color": "gold",
    "bold": true
  },
  {
    "separator": " ",
    "pool": ["Warrior", "Knight"]
  }
]
```

Possible results:

```
Legendary Warrior
Legendary Knight
```

with **Legendary** displayed in gold and bold.

---

# Per-Choice Overrides

Instead of plain strings, pool entries can be objects.

Example:

```json
[
 {
   "pool": [
     {
       "text": "Dragon",
       "color": "red",
       "bold": true
     },
     {
       "text": "Phoenix",
       "color": "gold"
     }
   ]
 }
]
```

Each choice can override formatting independently.

---

## Supported Override Properties

| Property | Type |
|-----------|--------|
| `text` | String |
| `separator` | String |
| `color` | String |
| `bold` | Boolean |
| `italic` | Boolean |
| `underlined` | Boolean |

---

# Advanced Example

```json
[
  {
    "pool": [
      {
        "text": "Ancient",
        "color": "dark_purple"
      },
      {
        "text": "Legendary",
        "color": "gold",
        "bold": true
      }
    ]
  },
  {
    "separator": " ",
    "pool": [
      "Dragon",
      "Phoenix",
      "Titan"
    ]
  },
  {
    "pool": [" of "] 
  },
  {
    "pool": [        
      { "text": "Fire", "color": "red" },
      { "text": "Ice", "color": "aqua" }
    ]
  }
]
```

Possible outputs:

```
Ancient Dragon of Fire
Legendary Phoenix of Ice
Ancient Titan of Fire
```

with the specified formatting applied.

---

# Generating RPG-Style Names

Example:

```json
[
  {
    "pool": [
      "Sir",
      "Lord",
      "Captain",
      "Master"
    ]
  },
  {
    "separator": " ",
    "pool": [
      "Aldric",
      "Theron",
      "Valen",
      "Ragnar"
    ]
  },
  {
    "separator": " the ",
    "pool": [
      "Brave",
      "Cruel",
      "Wise",
      "Mighty"
    ]
  }
]
```

Possible results:

```
Lord Valen the Wise
Captain Ragnar the Mighty
Sir Aldric the Brave
```

---

# Example Usage In-Game

Rename all zombies:

```mcfunction
/applyrandomname @e[type=zombie] [{"pool":["Bob","Steve","Greg"]}]
```

Rename nearest villager:

```mcfunction
/applyrandomname @e[type=villager,sort=nearest,limit=1] [{"pool":["Merchant","Trader","Shopkeeper"]}]
```

Create boss-style names:

```mcfunction
/applyrandomname @e[type=wither] [{"pool":["Ancient","Dark","Forsaken"]},{"separator":" ","pool":["Destroyer","Harbinger","Overlord"]}]
```

Possible result:

```
Dark Overlord
```

---

# Error Handling

If the JSON is invalid:

```mcfunction
/applyrandomname @e not_json
```

The command returns:

```
Invalid JSON format supplied. Must be a valid JSON array.
```

---

# Notes

- Every entity receives a separate random selection.
- Names are automatically made visible (`setCustomNameVisible(true)`).
- Formatting can be applied globally per segment or individually per pool entry.
- Supports unlimited name segments.
- Supports nested styling overrides for highly customizable procedural name generation.
