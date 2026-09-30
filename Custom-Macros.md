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

## Both Food and Drink, with default to hearthstone

```
local bests = ...

local bestfood = bests.conjuredFood or bests.food
local bestdrink = bests.conjuredDrink or bests.drink

local body = ""

if bestfood or bestdrink then
    local content = {}
    table.insert(content, "#showtooltip")

    if bestfood then
      table.insert(content, "/cast item:" .. bestfood)
    end

    if bestdrink and bestfood ~= bestdrink then
      table.insert(content, "/cast item:" .. bestdrink)
    end

    body = table.concat(content, "\n")
else
    -- default to hearthstone
    body = "#showtooltip\n/cast item:6948"
end

return body
```

## Both Food and Drink, including WellFed, with default to hearthstone

```
local bests, cache = ...

local wellFedFood = bests.wellFedFood and cache and cache[bests.wellFedFood] or nil
local wellFedDrink = bests.wellFedDrink and cache and cache[bests.wellFedDrink] or nil
local food = bests.food and cache and cache[bests.food] or nil
local drink = bests.drink and cache and cache[bests.drink] or nil

local highFood = nil
if wellFedFood and food and (wellFedFood.health >= food.health) then
    highFood = wellFedFood.itemId
elseif wellFedFood and not food then
    highFood = wellFedFood.itemId
elseif not wellFedFood and food then
    highFood = food.itemId
end

local highDrink = nil
if wellFedDrink and drink and (wellFedDrink.health >= drink.health) then
    highDrink = wellFedDrink.itemId
elseif wellFedDrink and not drink then
    highDrink = wellFedDrink.itemId
elseif not wellFedDrink and drink then
    highDrink = drink.itemId
end

local bestFood = bests.conjuredFood or highFood
local bestDrink = bests.conjuredDrink or highDrink

local body = ""

if bestFood or bestDrink then
    local content = {}
    table.insert(content, "#showtooltip")

    if bestFood then
        table.insert(content, "/cast item:" .. bestFood)
    end

    if bestDrink and bestFood ~= bestDrink then
        table.insert(content, "/cast item:" .. bestDrink)
    end

    body = table.concat(content, "\n")
else
    -- default to hearthstone
    body = "#showtooltip\n/cast item:6948"
end

return body
```


## Best food, or best drink when in Arena (Retail only)

```
local bests = ...

-- Best food with default to hearthstone
local bestfood = bests.conjuredFood or bests.food or 6948

if C_PvP.IsArena() or C_PvP.IsRatedArena() then
    -- Best drink with default to hearthstone
    bestfood = bests.conjuredDrink or bests.drink or 6948
end

return "#showtooltip\n/cast item:" .. bestfood
```

## Bandage for Undead

```
local bests = ...

local content = ""

if bests.bandage then
    content = "/castsequence reset=120 Cannibalize, item:" .. bests.bandage
else
    content = "/cast Cannibalize"
end

return "#showtooltip\n" .. content
```

## Dictatortvx Drinks for WotLK

Will get _Conjured Mana Strudel_

If not found:
- if out of PvP map, will get _Honeymint Tea_ 
- if in PvP map, will get _Star's Sorrow_

If not found, will default to best available conjured drink

If not found, will default to best available drink

If not found, will default to hearthstone


```
local bests, cache = ...

local itemConjuredManaStrudel = cache and cache[43523] or nil
local itemHoneymintTea = cache and cache[33445] or nil
local itemStarsSorrow = cache and cache[43236] or nil

local isPVPMap = C_PvP.IsPVPMap()
local body = nil

if itemConjuredManaStrudel then
  body = "#showtooltip\n/cast item:43523"
elseif itemHoneymintTea and not isPVPMap then
  body = "#showtooltip\n/cast item:33445"
elseif itemStarsSorrow  and isPVPMap then
  body = "#showtooltip\n/cast item:43236"
else
  local drink = bests.conjuredDrink or bests.drink or 6948
  body = "#showtooltip\n/cast item:" .. (drink)
end

return  body
```

## Worst item first

### food

```
local bests, cache, availables = ...

local id = nil
local items = availables.food
if items then
  id = items[#items].itemId
end

return "#showtooltip\n/cast item:" .. (id or 6948)
```

### drink

```
local bests, cache, availables = ...

local id = nil
local items = availables.drink
if items then
  id = items[#items].itemId
end

return "#showtooltip\n/cast item:" .. (id or 6948)
```

## Castsequence of best health consumable

```
local bests, cache = ...

local hs = bests.healthstone
local pot = bests.healthPotion
local content = ""

if hs and pot then
  local hsData = cache and cache[hs] or nil
  local potData = cache and cache[pot] or nil

  if hsData.health >= potData.health then
    content = "/castsequence reset=120 item:" .. hs .. ", item:" .. pot
  else
    content = "/castsequence reset=120 item:" .. pot .. ", item:" .. hs
  end
elseif hs then
  content = "/cast item:" .. hs
elseif pot then
  content = "/cast item:" .. pot
else
  content = "/cast item:6948"
end

return "#showtooltip\n" .. content
```

