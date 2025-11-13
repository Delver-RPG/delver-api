# delver-api
Backend for Delver-RPG

## Main Features, order of importance
- Classes
- Dungeons
- Store
- professions
- trading
- talents
- meta progression


## Character Class
- userid: int
- name: str
- healthmax: int
- health: int
- staminamax: int
- stamina: int
- defense: int
- level: int
- experiencemax: int
- experience: int

- classtype: Warrior, Mage, Rogue, Ranger, etc.
- weapon1: item
- weapon2: item
- armor: item
- helm: item
- boots: item
- trinket1: item
- trinket2: item


## Dungeon Class
- type: manyMonsters, big boys, rp, crafting
- timehours
- xp
- isGroup
    - if true, def/atk/sup requirements
- description
- startDate
- endDate
- expirationDate
- reward: itemType
- level???


## Item Class
- type: Armor, Weapon, Trinket
- subtype:
- name
- rarity

### Armor
- subtype: light/med/heavy
- health
- defense
- stamina

### Weapon
- subtype: 1h, 2h, off-hand
- atk
- stamina

### Trinket
- subtype: ring, necklace, charm
- health
- defense
- atk
- stamina


## Store
buy items at 2x value
players can sell for 50% value

Always available
- essential consumables
- random green item
- dungeon reset

random
- random blue item
- random stat potion, atk/def/sup




## Crafting
can craft base items

upgrade

add/remove random effect

dismantle 

will create "item box"
- lv 5 1h weapon box

- Weaponsmith, 1h/2h weapons
- armor, head/chest/boots
- alchemy/cooking, consumables, food buff for map


## Trading
players sell items at 100% value
- 75/50/25 off to trade, x/day

request/offer system
- player1 offers "LV 10 helmet box" = 20g

recipe request
- player1 offers "armor upgrade box" = materials, gold, blue gem
