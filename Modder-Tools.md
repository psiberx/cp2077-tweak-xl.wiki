## Console commands

#### `TweakXL.ImportAll()`

Imports all static tweaks from `r6/tweaks` directory.

#### `TweakXL.ImportDir(dir)`

Imports all static tweaks from a subdirectory. 

```lua
TweakXL.ImportDir("MyMod")
```

#### `TweakXL.Import(file)`

Imports a static tweak by the file name.

```lua
TweakXL.Import("MyMod/Test.yaml")
```

#### `TweakXL.ExecuteAll()`

Executes all scriptable tweaks.

#### `TweakXL.Execute(class)`

Executes a scriptable tweak by the class name.

```lua
TweakXL.Execute("NoCyberwareEquipReqs")
```

#### `TweakXL.Reload()`

Imports all static tweaks and executes all scriptable tweaks.

#### `TweakXL.Version()`

Returns the loader version. 

```lua
print(TweakXL.Version())
```

## Logging

The loader is pretty verbose about all actions. 
You can find the log file in one of these locations:

- `<Cyberpunk 2077>/red4ext/logs/tweakxl.log`
- `<Cyberpunk 2077>/red4ext/plugins/TweakXL/TweakXL.log`
