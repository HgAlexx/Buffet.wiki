# The basics

Start the source code with:

`local bests = ...`

The variable bests will contains the ids of the best items found in your bags at time of macro update.

Here the available categories:

```
bests.bandage
bests.rune
bests.conjuredFood
bests.conjuredDrink
bests.food
bests.drink
bests.healthstone
bests.manaGem
bests.healthPotion
bests.manaPotion
```

The code must return the full macro content:

`return "/cast item:" .. bests.food`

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

