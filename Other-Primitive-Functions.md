## Wanna perform a script like in a PQR way?

You can make a script that's going to be called in a loop, like PQR does.  
Simply use the function below

* Callback prototype: `none`

```lua
function RegisterSimpleCallback(enabled, filters, callback);

RegisterSimpleCallback(true, nil,
    function()
        --your script here

        RunMacroText("/party this is a flood ;)")

        --script end
    end
)
```