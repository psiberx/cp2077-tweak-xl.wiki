## What is TweakDB

TweakDB is a database from REDengine 4 designed for readonly in-game access.
It contains static information about characters, items, AI behavior, etc.

At runtime it consists of _flats_ and _records_.

Flats store a single value of one of the next types:

- Scalar
  * `Int32`
  * `Float`
  * `Bool`
  * `String`
  * `CName` (string constant)
  * `TweakDBID` (flat or record ID)
  * `gamedataLocKeyWrapper` (localization key)
  * `raRef:CResource` (resource path)
- Structure
  * `Quaternion`
  * `EulerAngles`
  * `Vector3`
  * `Vector2`
  * `Color`
- Array of any of the above types 

Records are typed objects that combine several flats (properties). 

Flats that don't belong to any record also called _free flats_.

A `TweakDBID` value identifies a flat or record.
It's used as a _foreign key_ to define relationships between records.
It represented as a hash of the flat or record name.
TweakDB doesn't have access to the original names at runtime 
and operates with hashed IDs only.

## Modding TweakDB

TweakXL allows mods to change and add data using:

- [YAML Tweaks](https://github.com/psiberx/cp2077-tweak-xl/wiki/YAML-Tweaks) – A proprietary TweakXL file format
- [RED Tweaks](https://github.com/psiberx/cp2077-tweak-xl/wiki/RED-Tweaks) – An original REDengine / REDmod file format
- [Scripts](https://github.com/psiberx/cp2077-tweak-xl/wiki/Script-Extensions) – With new API added by TweakXL
