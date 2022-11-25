TweakDB is a proprietary database from REDengine 4. It's designed for readonly in-game access.

It consist of _flats_ and _records_.

Flats are single values and can be of next types:

- Scalars
  * `Int32`
  * `Float`
  * `Bool`
  * `String`
  * `CName`
  * `TweakDBID`
  * `gamedataLocKeyWrapper` (localization primary key)
  * `raRef:CResource` (resource path)
- Structures
  * `Quaternion`
  * `EulerAngles`
  * `Vector3`
  * `Vector2`
  * `Color`
- Arrays
  * `array:Int32`
  * `array:Float`
  * `array:Bool`
  * `array:String`
  * `array:CName`
  * `array:TweakDBID`
  * `array:gamedataLocKeyWrapper`
  * `array:raRef:CResource`
  * `array:Quaternion`
  * `array:EulerAngles`
  * `array:Vector3`
  * `array:Vector2`
  * `array:Color`

Records are groups of named flats (properties).

Flats that don't belong to any record also called _free flats_.

The `TweakDBID` type is used as a _foreign key_ to define relationships between records. 

TweakXL allows mods to change and add new data right after the initialization of TweakDB.
