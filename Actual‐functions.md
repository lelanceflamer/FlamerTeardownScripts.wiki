# Actual-functions wiki (see link for Actual-functions just below)
This is the wiki for [Actual-function](https://github.com/LlFPrograms/TeardownScripts-Only/tree/main/Actual-functions). Each of the function is documented in this page.
## BetterPrint-ForTeardown_1.0.lua
This function has been made specifically for the game **[Teardown](https://teardowngame.com/)**!
What it does is just like the default function `DebugPrint` but it supports an infinity amount of arguments, everytime you put a new argument, it adds a space between the previous and next argument. Here's the first example explaining this:
```lua
local myVariable = 123
DebugPrint("My variable is equals to " .. tostring(myVariable)) --Outputs _My variable is equals to 123_
BetterPrint("My variable is equals to", myVariable) --Outputs _My variable is equals to 123_
```
So, as you can see, you do not have to convert it to `string` and you do not need to put a space before the value anymore.
This function also supports table. Here's an example with tables:
```lua
local fruits = {
[1] = "Apple",
[2] = "Pear",
[3] = "Strawberries",
[4] = "Cherry",
[5] = "Tomato"
}

local rankMoneyBonuses = {
["Starter"] = 0,
["Trainee"] = 1.5,
["Fast trainee"] = 2.25,
...
}

--With DebugPrint
for i, fruit in ipairs(fruits) do
    DebugPrint("Fruit #" .. tostring(i) .. " is " .. fruit) --Outputs Fruit #1 is Apple" and so on.
end

for rank, moneyBonus in pairs(rankMoneyBonuses) do
    DebugPrint("\"" .. rank .. "\" rank has a " .. moneyBonus .. "% money boost.") --Outputs "Starter" rank has a 0% money boost. 
end

--With BetterPrint (Didn't have any other name than that)
for i, fruit in ipairs(fruits) do
    BetterPrint("Fruit #", i, "is", fruit) --Outputs Fruit #1 is Apple" and so on.
end

for rank, moneyBonus in pairs(rankMoneyBonuses) do
    BetterPrint("\"" .. rank .. "\" rank has a", tostring(moneyBonus) .. "% money boost.") --Outputs "Starter" rank has a 0% money boost. 
end
```
Note: the `BetterPrint` function does not supports tables in tables yet.

## More coming soon....