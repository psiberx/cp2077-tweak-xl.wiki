## Hot Reload

TweakXL supports hot reloading and integrates with [Red Hot Tools](https://github.com/psiberx/cp2077-red-hot-tools) + Visual Studio Code.

## Console

#### `TweakXL.Reload()`

Hot reload all tweaks from `r6/tweaks` and execute scriptable tweaks.

#### `TweakXL.ExecuteAll()`

Execute scriptable tweaks only.

#### `TweakXL.Execute(class)`

Executes a scriptable tweak by class name.

```lua
TweakXL.Execute("NoCyberwareEquipReqs")
```

#### `TweakXL.Version()`

Returns the mod version. 

```lua
print(TweakXL.Version())
```

## Logs

You can find the log file at `<Cyberpunk 2077>/red4ext/plugins/TweakXL/TweakXL.log`.
