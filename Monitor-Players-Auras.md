## Want to watch auras of some objects on the map?

You can check and apply whatever you want on all objects present on the map. That includes players considered as object.
Define an array with all aura ids and apply a function as callback that is going to be called each time one player is found on the map with the aura u specified

* Callback prototype: `function(auraId, object, name, position);`

```lua
function KeepEyeOnWorld(auraArray, filters, enabled, callback);

-- Naive Example
-- This function holds an advanced callback in a shared table 
-- The callback is gonna cast mass dispel when a player is found with divine shield in the world map
KeepEyeOnWorld({Auras.DIVINE_SHIELD}, nil, true, -- true to enable the feature
	function(_, object, x, y, z)
		CastSpellByID(PriestSpells.MASS_DISPEL)
		ClickPosition(x, y, z)
	 end
)
```

## Want to watch on more specifics players?

You can monitor only your party for example. This can be done with the following function.  

* Callback prototype: `callback(auraId, unit)`

```lua
function KeepEyeOn(units, auraArray, filters, enabled, to_apply);

-- Naive Example
-- This function holds a simple callback in a shared table
-- The callback is gonna dispel party1 and party when they are under HOJ
KeepEyeOn({party1, party2}, {Auras.HOJ}, nil, true, -- true to enable the feature
	function(auraId, unit)
		CastSpellByID(PaladinSpells.CLEANSE, unit)
	end
)
```