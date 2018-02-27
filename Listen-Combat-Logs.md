## Want to listen combat logs?

It can be simply calling the function below. Specifiate a spell array you want to listen and the function put as callback gonna be called each time one of these spells are casted in the world map

    function ListenSpellsAndThen(spellArray, filters, enabled, callback);
```lua
    -- Naive Example
    -- This function holds a callback in a shared table
    -- This callback is gonna Charge a rogue when he tries to be stealth
    ListenSpellsAndThen({RogueSpells.VANISH, RogueSpells.STEALTH}, nil, true, -- true to enable the feature
        function(event, srcName, targetGuid, targetName, spellId, object, x, y, z)
            CastSpellByID(WarriorSpells.CHARGE, object)
        end
    )
```