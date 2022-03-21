## Introduction

The main format for static tweak files is [YAML](https://yaml.org/spec/1.2.2/).

A tweak file can have any name, but must have a `.yaml` or `.yml` extension.

To load a tweak file it must be placed in the `<Cyberpunk 2077>/r6/tweaks` directory.
You can organize tweak files in subdirectories.
The loader recursively searches for all files with supported extensions in this directory.

At the top level, a tweak file defines named [flats](#flats) and [records](#records).

```yaml
# Free flats examples
FreeCameraParams.baseSpeed: 10.0
timeSystem.netrunnerBreach.easeInCurve: DiveEaseIn

# A record example
Items.Preset_Katana_Default:
  mass: 20.0
  quality: Quality.Random
```

## Flats

Flats can be [scalars](#scalars), [structures](#structures) or [arrays](#arrays).

### Edit existing flat
 
Assigning the value to flat is trivial, you just need its name and a compatible value:

```yaml
PreventionSystem.setup.totalEntitiesLimit: 40
```

### Create new flat

Using a name that doesn't exist, you can create new flats:

```yaml
MySystem.triggerState: n"Combat"
MySystem.probabilities: [ 0.2, 0.5, 0.3 ]
```

To define the type of the new flat you must use an [explicit value format](#explicit-and-implicit-formats).

## Records

### Edit existing record

To change the properties of a record, you need to use record name to refer it, 
and then assign values to the individual properties: 

```yaml
Vehicle.v_standard2_archer_bandit_player:
  trafficSuspension: Vehicle.TrafficSuspension_Sport
  enableDestruction: false
```

### Create new record

To create a record you need to choose a non-existent name and use the `$type` attribute 
to specify the type of the new record:

```yaml
Items.MyGlasses_01:
  $type: Clothing
  entityName: my_mod_item_01
  appearanceName: my_mod_item_01_
  displayName: MyMod-Glasses-01-Name
```

All unspecified properties will be filled with default values.

The type name can be in any of the following forms:

| Form        | Example                   | Comment                                          |
|:------------|:--------------------------|:-------------------------------------------------|
| Base name   | `Clothing`                | Used in tools such as WolvenKit and this loader. |
| Script name | `Clothing_Record`         | Used in redscript.                               |
| Native name | `gamedataClothing_Record` | Used in CET and RED4ext.                         |

### Clone existing record

For very complex record types, such as items or vehicles with hundreds of properties and related records, 
it can be very difficult to set up a record from scratch. In this case, it's more convenient to copy 
an existing record and use it as the base for a new record. To clone an existing record, you must use 
the `$base` attribute to specify the source record:

```yaml
Items.MyGlasses_01:
  $base: Items.GenericFaceClothing # Prefills most of the properties
  entityName: my_mod_item_01
  appearanceName: my_mod_item_01_
  displayName: MyMod-Glasses-01-Name
```

### Inline records

One way to work with related records is to define all the necessary records 
and then use the record names to create relationships:

```yaml
# Create UI data
Vehicle.v_my_archer_quartz_data:
  $type: VehicleUIData
  driveLayout: LocKey#45371
  horsepower: 250.0
  info: LocKey#53579
  mass: 1070.0
  productionYear: 2041-2077

# Create vehicle and associate UI data
Vehicle.v_my_archer_quartz:
  $base: Vehicle.v_standard2_archer_quartz_player
  vehicleUIData: Vehicle.v_my_archer_quartz_data
```

With inline syntax, you can combine both definitions into one:

```yaml
Vehicle.v_my_archer_quartz:
  $base: Vehicle.v_standard2_archer_quartz_player
  vehicleUIData:
    driveLayout: LocKey#45371
    horsepower: 250.0
    info: LocKey#53579
    mass: 1070.0
    productionYear: 2041-2077
```

You can also use the `$base` attribute to create an inline record by cloning another record:

```yaml
Vehicle.v_my_archer_quartz:
  $base: Vehicle.v_standard2_archer_quartz_player
  vehicleUIData:
    $base: Vehicle.v_standard2_archer_quartz_gt_inline0
    horsepower: 250.0
```

Usually you don't need to use the `$type` attribute to specify the type of the inline record,
because the type is always known from the property type of the parent record. 
But you have to use it for polymorphic relationships to create records of derived types:

```yaml
Items.MyWeapon:
  $type: WeaponItem
  statModifiers:
    - $type: ConstantStatModifier
      statType: BaseStats.BaseDamage
      value: 50.0
    - $type: RandomStatModifier
      statType: BaseStats.BaseDamage
      min: 0.0
      max: 10.0
```

## Explicit and implicit formats

Most types allow multiple formats for defining values, 
which can be divided into _explicit_ and _implicit_ formats. 

The _explicit_ format unambiguously defines the type of a value. It may be used in any context, 
and must be used in contexts where the expected value type cannot be determined by the loader.

This is an example of defining a flat of `CName` type using the _explicit_ format:

```yaml
Tweak.variable: CName("Value")
```

The result of this statement depends on what `Tweak.variable` is:
- If it exists and is of `CName` type, then new value will be assigned.
- If it exists and is of different type, an error will be thrown that value is not compatible.
- If it doesn't exist, then new flat of type `CName` will be created.

The _implicit_ format doesn't imply a value type. 
It can only be used when the expected value type is known to the loader.

This is a similar example using the _implicit_ format:

```yaml
Tweak.variable: Value
```

This statement also depends on what `Tweak.variable` is, but the logic is different:
- If it exists and is of `CName` type, then `Value` will be treated as a name `CName("Value")`.
- If it exists and is of `String` type, then `Value` will be treated as a string `"Value"`.
- If it doesn't exist, an error will be thrown that `Value` is ambiguous 
  and the type cannot be detemined to create a new flat.

The benefit of the _implicit_ format is simplicity. It's easier to read and edit when editing tweak files by hand.  

> **Record properties are always implicit**  
> When working with records you can always use the _implicit_ format for properties, 
> because all properties are predefined and the loader always knows the type of any property.

## Scalars

### Integer

_Native Type:_ `Int32`

| Example  | Mode       | Comment                   |
|:---------|:-----------|:--------------------------|
| `220`    | _Explicit_ | Positive decimal integer. |
| `-1`     | _Explicit_ | Negative decimal integer. |
| `0xC0DE` | _Explicit_ | Hexadecimal integer.      |

### Float

_Native Type:_ `Float`

| Example | Mode       | Comment                                                                  |
|:--------|:-----------|:-------------------------------------------------------------------------|
| `50.0`  | _Explicit_ | Positive float.                                                          |
| `-7.25` | _Explicit_ | Negative float.                                                          |
| `123`   | _Implicit_ | No decimal point: can be a float or an integer depending on the context. |

### Boolean

_Native Type:_ `Bool`

| Example | Mode       |
|:--------|:-----------|
| `true`  | _Explicit_ |
| `false` | _Explicit_ |

### String

_Native Type:_ `String`

| Example                 | Mode       | Comment                                                 |
|:------------------------|:-----------|:--------------------------------------------------------|
| `"This is a string"`    | _Explicit_ | Regular string.                                         |
| `"Quoted \\ backslash"` | _Explicit_ | Quoted strings require escaping.                        |
| `This can be a string`  | _Implicit_ | Unquoted text can be a string depending on the context. |
| `Unquoted \ backslash`  | _Implicit_ | Unquoted strings don't support escape sequences.        |

### Name

_Native Type:_ `CName`

| Example          | Mode       | Comment                                               |
|:-----------------|:-----------|:------------------------------------------------------|
| `n"Thing"`       | _Explicit_ | Redscript style.                                      |
| `CName("Thing")` | _Explicit_ | CET style.                                            |
| `Thing`          | _Implicit_ | Unquoted text can be a name depending on the context. |

### TweakDBID

_Native Type:_ `TweakDBID`

| Example                     | Mode       | Comment                                              |
|:----------------------------|:-----------|:-----------------------------------------------------|
| `t"Package.Item"`           | _Explicit_ | Redscript style.                                     |
| `TweakDBID("Package.Item")` | _Explicit_ | CET style.                                           |
| `<TDBID:12AB56CD:1F>`       | _Explicit_ | Defines ID using hash value.                         |
| `Package.Item`              | _Implicit_ | Unquoted text can be an ID depending on the context. |

### LocKey

_Native Type:_ `gamedataLocKeyWrapper`

| Example                       | Mode       | Comment                                                 |
|:------------------------------|:-----------|:--------------------------------------------------------|
| `l"Secondary-Loc-Key"`        | _Explicit_ | Redscript style (not supported by redscript).           |
| `LocKey("Secondary-Loc-Key")` | _Explicit_ | CET style using secondary key.                          |
| `LocKey(12345)`               | _Explicit_ | CET style using primary key.                            |
| `Secondary-Loc-Key`           | _Implicit_ | Unquoted text can be a key depending on the context.    |
| `12345`                       | _Implicit_ | Unquoted integer can be a key depending on the context. |

### Resource

_Native Type:_ `raRef:CResource`

| Example                          | Mode       | Comment                                                  |
|:---------------------------------|:-----------|:---------------------------------------------------------|
| `r"path\to\resource.ext"`        | _Explicit_ | Redscript style.                                         |
| `ResRef("path\to\resource.ext")` | _Explicit_ | CET style using path.                                    |
| `ResRef(123456789)`              | _Explicit_ | CET style using hash.                                    |
| `path\to\resource.ext`           | _Implicit_ | Unquoted text can be a path depending on the context.    |
| `123456789`                      | _Implicit_ | Unquoted integer can be a hash depending on the context. |

> **Resource path delimiters**  
> The path can use backslashes `\`, double backslashes `\\`, and slashes `/`.  
> For example, all of these paths are valid and equal:
> - `path\to\resource.ext`
> - `path\\to\\resource.ext` 
> - `path/to/resource.ext`

## Structures

Structures can be defined in one line using curly braces:

```yaml
Tweak.struct: { foo: 1, bar: 2 }
```

Or multiline:

```yaml
Tweak.struct:
  foo: 1
  bar: 2
```

In an _implicit_ mode, when the type is known, you can omit selected or all fields. 
Omitted fields will have default values.

### Quaternion

_Native Type:_ `Quaternion`  
_Field Type:_ `Float`

| Example                               | Mode       | Comment                                     |
|:--------------------------------------|:-----------|:--------------------------------------------|
| `{ i: 0.0, j: 0.0, k: -0.9, r: 0.4 }` | _Explicit_ | Full form explicitly defines the structure. |
| `{ k: 0.1, r: 0.2 }`                  | _Implicit_ | Short form is allowed in an implicit mode.  |

### Euler Angles

_Native Type:_ `EulerAngles`  
_Field Type:_ `Float`

| Example                                 | Mode       | Comment                                     |
|:----------------------------------------|:-----------|:--------------------------------------------|
| `{ roll: 30.0, pitch: 90.0, yaw: 0.0 }` | _Explicit_ | Full form explicitly defines the structure. |
| `{ yaw: 150.0 }`                        | _Implicit_ | Short form is allowed in an implicit mode.  |

### Vector3  

_Native Type:_ `Vector3`  
_Field Type:_ `Float`

| Example                       | Mode       | Comment                                     |
|:------------------------------|:-----------|:--------------------------------------------|
| `{ x: 0.5, y: -0.8, z: 0.0 }` | _Explicit_ | Full form explicitly defines the structure. |
| `{ z: 2.0 }`                  | _Implicit_ | Short form is allowed in an implicit mode.. |

### Vector2

_Native Type:_ `Vector2`  
_Field Type:_ `Float`

| Example                | Mode       | Comment                                     |
|:-----------------------|:-----------|:--------------------------------------------|
| `{ x: 20.0, y: 40.0 }` | _Explicit_ | Full form explicitly defines the structure. |
| `{ x: 250.0 }`         | _Implicit_ | Short form is allowed in an implicit mode.  |

### Color

_Native Type:_ `Color`  
_Field Type:_ `Uint8`

| Example                                        | Mode       | Comment                                     |
|:-----------------------------------------------|:-----------|:--------------------------------------------|
| `{ red: 51, green: 102, blue: 0, alpha: 255 }` | _Explicit_ | Full form explicitly defines the structure. |
| `{ red: 255, alpha: 127 }`                     | _Implicit_ | Short form is allowed in an implicit mode.  |

## Arrays

Arrays can be defined in one line using brackets:

```yaml
Tweak.array: [ First, Second, Third ]
```

Or multiline:

```yaml
Tweak.array:
  - First 
  - Second
  - Third
```

### Element types

Array elements can be of any [scalar](#scalars) or [structure](#structures) type.
Arrays are homogeneous, and the element type is defined by the first element.

| Example                    | Mode       | Comment                                                           |
|:---------------------------|:-----------|:------------------------------------------------------------------|
| `[ 1.0, 2.0, 3.0 ]`        | _Explicit_ | Array of floats.                                                  |
| `[ { x: 0.5, y: 0.5 } ]`   | _Explicit_ | Array of `Vector2` structures.                                    |
| `[ n"First", n"Second" ]`  | _Explicit_ | Array of names.                                                   |
| `[ First, Second, Third ]` | _Implicit_ | Can be array of strings, names, lockeys depending on the context. |
| `[]`                       | _Implicit_ | An empty array with the actual type determined from the context.  |

### Array operations

Existing arrays can be mutated using operations. 

#### Add element

_Syntax:_ `!append {Value}`

```yaml
Vehicle.vehicle_list.list:
  - !append Vehicle.v_012_corpo_suv
  - !append Vehicle.v_standard25_villefort_columbus_corpo
```

#### Add unique element

_Syntax:_ `!append-once {Value}`

Adds an element if it's not already in the array.

```yaml
Vehicle.vehicle_list.list:
  - !append-once Vehicle.v_standard2_villefort_cortes_police
```

#### Add elements from another array

_Syntax:_ `!append-from {TweakDBID}`

Adds all elements from another array, discarding duplicates.
The source array can be any free flat or record property.

```yaml
Items.RiflePossibleScopesList:
  itemPartList:
    - !append-from Items.SniperPossibleScopesList.itemPartList
```

## Anchors and aliases

You can use anchors to repeat some definitions without the need for copy-paste: 

```yaml
# Define the item addition for one vendor
Vendors.wat_lch_clothingshop_01: &AddToVendor
  itemStock:
    - !append
      item: Items.MyClothing
      quantity: [ Vendors.IsPresent ]

# Repeat for other vendors
Vendors.wat_kab_clothingshop_01: *AddToVendor
Vendors.wat_nid_clothingshop_01: *AddToVendor
Vendors.wbr_jpn_clothingshop_01: *AddToVendor
```

## Magic tweaks

### String localization keys

While using a [specialized type](#lockey) for localization keys for one half of the records, 
the game also uses plain strings like `LocKey#1234` for the other half of the records. 
Originally you can only use numeric primary keys, which are very difficult to maintain 
and error prone. 
The loader allows you to use secondary keys in the form `LocKey#Mod-Sec-Key`,
and converts them internally to primary keys. 

### Item icons

Item records use a `iconPath` string property to refer to the icon. 
This is an example of how icon must be defined originally:

```yaml
# Icon must have UIIcon. prefix
UIIcon.MyItemIcon:
  atlasResourcePath: mod\icons.inkatlas
  atlasPartName: icon_my_item

Items.MyItem:
  # Must use only the part after UIIcon. prefix
  iconPath: MyItemIcon 
```

The loader simplifies this using inline syntax:

```yaml
Items.MyItem:
  icon: # This property is not used by the game originally
    atlasResourcePath: mod\icons.inkatlas
    atlasPartName: icon_my_item
```

The loader will create a `UIIcon` record, generate a correct name, and fill `iconPath` property. 
So you don't have to define an extra record for each item and maintain an extra set of names.
