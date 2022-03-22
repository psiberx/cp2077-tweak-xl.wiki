## Accessing data

### TweakDBInterface

TweakXL extends `TweakDBInterface` with additional methods for accessing records and flats. 

```swift
public importonly class TweakDBInterface {
    public final static native func GetFlat(path: TweakDBID) -> Variant
    public final static native func GetRecord(path: TweakDBID) -> ref<TweakDBRecord>
    public final static native func GetRecords(type: CName) -> array<ref<TweakDBRecord>>
    public final static native func GetRecordCount(type: CName) -> Uint32
    public final static native func GetRecordByIndex(type: CName, index: Uint32) -> ref<TweakDBRecord>
    public final static func GetRecords(keys: array<TweakDBID>) -> array<ref<TweakDBRecord>>
    public final static func GetRecordIDs(type: CName) -> array<TweakDBID>
}
```

You can enumerate all records of some type:

```swift
for record in TweakDBInterface.GetRecords(n"Achievement_Record") {
  Log(ToString((record as Achievement_Record).EnumName()));
}
```

With generic getter for flats you can check if flat exists or get the flat type:

```swift
let v = TweakDBInterface.GetFlat(t"PreventionSystem.setup.totalEntitiesLimit");
Log(ToString(IsDefined(v)));
Log(ToString(VariantTypeName(v)));
```

## Modifying data

### ScriptableTweak

Scriptable tweaks allow you to modify TweakDB from scripts. 

```swift
public abstract native class ScriptableTweak {
  protected cb func OnApply() -> Void
}
```

Similar to scriptable systems, you must define your own class derived from `ScriptableTweak`.
When TweakDB is initialized, the loader instantiates all of the scriptable tweaks and calls the `OnApply` callbacks. 

Example #1:

```swift
public class EnableMoreSpawns extends ScriptableTweak {
  protected cb func OnApply() -> Void {
    TweakDBManager.SetFlat(t"PreventionSystem.setup.totalEntitiesLimit", 40.0);
  }
}
```

Example #2:

```swift
public class ThisIsEpic extends ScriptableTweak {
  protected cb func OnApply() -> Void {
    for record in TweakDBInterface.GetRecords(n"Clothing") {
      this.MakeEpic(record);
    }
    for record in TweakDBInterface.GetRecords(n"WeaponItem") {
      this.MakeEpic(record);
    }
  }

  protected func MakeEpic(record: ref<TweakDBRecord>) -> Void {
    TweakDBManager.SetFlat(record.GetID() + t".quality", t"Quality.Epic");
    TweakDBManager.UpdateRecord(record.GetID());
  }
}
```

> **Scriptable tweak lifecycle**  
> TweakDB initialization happens at such early stage that `GameInstance` is not ready yet. 
> This makes all game systems unavailable during `OnApply` callback.

### TweakDBManager

The manager class provides functions to modify TweakDB data.

```swift
public abstract native class TweakDBManager {
  public final static native func SetFlat(path: TweakDBID, value: Variant) -> Bool
  public final static native func CreateRecord(path: TweakDBID, type: CName) -> Bool
  public final static native func CloneRecord(path: TweakDBID, base: TweakDBID) -> Bool
  public final static native func UpdateRecord(path: TweakDBID) -> Bool
  public final static func SetFlat(name: CName, value: Variant) -> Bool
  public final static func CreateRecord(name: CName, type: CName) -> Bool
  public final static func CloneRecord(name: CName, base: TweakDBID) -> Bool
}
```

It can only be used from scriptable tweaks.
Any call to the manager function outside of scriptable tweaks has no effect.

All functions except `UpdateRecord` have two versions: taking `TweakDBID` or `CName` as the first argument.
The only difference is that when you pass `CName`, the name will be registered as a known TweakDB name, 
and CET's TweakDB Editor will show human-readable names for your flats and records.
When the `TweakDBID` version is used, newly created flats and records can only be seen as hash values.
