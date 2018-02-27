## Apply a filter to any function of the shared-API!
 
As you had see, you can add additional filters to some shared functions.
These filters allow you to perform some checks to apply or not the callback function you specified.
For example, you can apply a filter that check the party health: if the whole party members health is upper 40%, the script is going to work, not otherwise  
You can find all filters in shared_filters.lua, see below an example

```lua
-- This is a custom filter. The callback will be applied until the player isnt in arena
local custom_filter = function() return IsArena() end

-- This callback is gonna dispel party1/2 until their life is below 40%
-- The filter: filter_party_health is a filter defined in shared_filters.lua
-- You also can add custom filters
KeepEyeOn({party1, party2}, {Auras.HOJ}, {filter_party_health, custom_filter}, true,
	function(_, unit)
		CastSpellByID(PriestSpells.DISPEL_MAGIC, unit)
	end
)
```

Just put nil if no filter wanted.  
Some configurations don't have filters by default.  
You can add filters to any configuration e.g below

```lua
-- Spell list to swd when casted on you
SWD_INSTANT_CONTROL = {
	ENABLED = true,
	FILTERS = {filter_party_health}, -- you can remove this line if you dont want any filter
	SPELL_LIST = {
		HunterSpells.SCATTER,
		DkSpells.HUNGERING_COLD,
		RogueSpells.BLIND,
		RogueSpells.GOUGE,
		PaladinSpells.REPENTENCE
	}
}
```

## Wrap a custom function with filters

Indeed, you can wrap yourself a function with some filters.

```lua
-- Wrap a function with some filters
-- Returns a new function that will call or not the callback depending if all the filters returned true
function CreateFilterWrapper(callback, filters);

-- This filter authorizes the wrapper to call your callback only if you health is upper 10k HP
local custom_filter = function()
	if UnitHealth(player) > 10000 then
		return true
	else
		return false
end

-- Create the wrapper
local wrappedFunction = CreateFilterWrapper(
	function()
		print("I am called.")
	end,
	
	{custom_filter}
)

-- Use it in macro
-- This macro is going to write on your chat "I am called" only if you have your HP > 10k
/script wrappedFunction()
```