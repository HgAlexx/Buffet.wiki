# The basics

Start the source code with:

`local bests, cache = ...`

- The variable _bests_ will contains the ids of the best items found in your bags at time of macro update.
- The variable _cache_ will contains the item cache with all the data about them.

You can ommit cache if you don't need it:

`local bests = ...`



Here the available categories:

```
bests.bandage
bests.rune
bests.conjuredFood
bests.conjuredDrink
bests.food
bests.drink
bests.wellFedFood
bests.wellFedDrink
bests.healthstone
bests.manaGem
bests.healthPotion
bests.manaPotion
```

The code must return the full macro content, example:

`return "#showtooltip\n/cast item:" .. (bests.food or 6948)`


# Accessing cached itemData

If you need to access item data, use the _cache_ variable, be sure to check for nil like this:

```
local itemData = cache and cache[itemIdYouWant] or nil

if itemData then
-- here you can access all the data about that item:
--    itemData.itemId
--    itemData.isHealth
--    itemData.isMana
--    itemData.isConjured
--    itemData.isWellFed
--    itemData.isPct
--    itemData.isFoodAndDrink
--    itemData.isPotion
--    itemData.isBandage
--    itemData.isRestricted
--    itemData.isOverTime
--    itemData.health
--    itemData.mana
--    itemData.overTime
end
```


# Custom macro icon

You can specify the macro icon to use by adding a second parameter to the return statement

`return "/cast item:" .. bests.food, "INV_Misc_QuestionMark"`

This second parameter is optional and default to "INV_Misc_QuestionMark"


# Examples

## Old Buffet behavior:

### AutoHP

```
local bests = ...

local food = bests.conjuredFood or bests.food or bests.healthstone or bests.healthPotion
local pot = bests.healthstone or bests.healthPotion

local body = "#showtooltip\n/use "

if bests.bandage then
    body = body .. "[mod,target=player] item:" .. bests.bandage .. "; "
end

if pot then
    body = body .. "[combat] item:" .. pot .. "; "
end

body = body .. "item:" .. (food or "6948")

return body
```

### AutoMP

```
local bests = ...

local drink = bests.conjuredDrink or bests.drink or bests.manaPotion
local pot = bests.healthPotion

local body = "#showtooltip\n/use "

if pot then
    body = body .. "[combat] item:" .. pot .. "; "
end

body = body .. "item:" .. (drink or "6948")

return body
```

## Both Food and Drink

```
local bests = ...

local bestfood = bests.conjuredFood or bests.food
local bestdrink = bests.conjuredDrink or bests.drink

local content = {}
table.insert(content, "#showtooltip")

if bestfood then
    table.insert(content, "/cast item:" .. bestfood)
end

if bestdrink and bestfood ~= bestdrink then
    table.insert(content, "/cast item:" .. bestdrink)
end

return table.concat(content, "\n")
```

