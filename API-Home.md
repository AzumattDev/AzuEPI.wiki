## AzuExtendedPlayerInventory API Documentation

If you don't see something in the API and you need something, feel free to ask. If you don't fully understand it. Let me know!

### Table of Contents

1. [Info for Mod Authors](#Info-for-mod-authors)
2. [Download the API](#Download-the-API)
3. [Merge the DLL](#Merge-the-DLL)
4. [Reference AzuExtendedPlayerInventory](#Reference-AzuExtendedPlayerInventory)
5. [Use the API](#Use-the-API)
6. [API Methods](#API-Methods)
7. [Events](#events)
8. [Usage Examples](#Usage-Examples)


# Info for mod authors

If you want to use the AzuExtendedPlayerInventoryAPI.dll in your own mod, to add group features to your mod, follow this short tutorial. This is only used, if you want a *soft* dependency on AzuEPI, meaning that your mod will still work, even without AzuEPI.

If your mod shouldn't work without AzuEPI, then simply reference the AzuExtendedPlayerInventory.dll in your project, set a *hard* dependency on AzuEPI and ignore the tutorial.

### Download the API

In the release section on the right side, you can download the AzuExtendedPlayerInventoryAPI.dll. Download the file and add it to your mods project. Set the "Copy to output directory" setting to "Copy if newer" in the properties of the file.

### Merge the DLL

Add the NuGet package ILRepack.Lib.MSBuild.Task to your project. Add a file with the name ILRepack.targets to your mod and paste the following content into this file. Please note, if you are not putting this into the root of your project and maybe something like a Libs folder prefix the `AzuExtendedPlayerInventoryAPI.dll` in this content with the path relative to root.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
    <Target Name="ILRepacker" AfterTargets="Build">
        <ItemGroup>
            <InputAssemblies Include="$(TargetPath)"/>
            <InputAssemblies Include="$(OutputPath)AzuExtendedPlayerInventoryAPI.dll"/>
        </ItemGroup>
        <ILRepack Parallel="true" DebugInfo="true" Internalize="true" InputAssemblies="@(InputAssemblies)" OutputFile="$(TargetPath)" TargetKind="SameAsPrimaryAssembly" LibraryPath="$(OutputPath)"/>
    </Target>
</Project>
```

### Reference AzuExtendedPlayerInventory

Add a reference to the AzuExtendedPlayerInventoryAPI.dll. Then set a *soft* dependency on AzuExtendedPlayerInventory, to make sure your mod is loaded after AzuExtendedPlayerInventory, like this:

`[BepInDependency("Azumatt.AzuExtendedPlayerInventory", BepInDependency.DependencyFlags.SoftDependency)]`

### Use the API

Keep in mind that you will receive default values from the API, if AzuEPI isn't loaded for the client. You can also check if AzuEPI is loaded via the API using the IsLoaded() method.


### API Methods

#### `IsLoaded() -> bool`

- Checks if the API is loaded.
  
#### `AddSlot(string, Func<Player, ItemDrop.ItemData?>, Func<ItemDrop.ItemData, bool>, int) -> bool`

- Adds a new slot.
  
#### `RemoveSlot(string) -> bool`

- Removes an existing slot by name.

#### `GetSlots() -> SlotInfo`

- Retrieves information on all slots.

#### `GetQuickSlots() -> SlotInfo`

- Retrieves information on quick slots. Note these are the three static slots for any item that AzuEPI adds.

#### `GetQuickSlotsItems() -> List<ItemDrop.ItemData>`

- Retrieves items from quick slots. Note these are the three static slots for any item that AzuEPI adds.

#### `GetAddedRows(int) -> int`

- Retrieves the number of added rows based on inventory width.

---

### Events

- `OnHudAwake`
- `OnHudAwakeComplete`
- `OnHudUpdate`
- `OnHudUpdateComplete`
- `SlotAdded`
- `SlotRemoved`

---

### Usage Examples

```csharp
using AzuExtendedPlayerInventory;

// Subscribe to events
API.OnHudAwake += (hud) => { /* code here */ };
API.SlotAdded += (slotName) => { /* code here */ };

// Use API methods
bool isAPILoaded = API.IsLoaded();

bool slotAdded = API.AddSlot("NewSlot", GetItem, IsValidItem);
```
Here is how I have added a Quiver slot in BowsBeforeHoes inside of my Awake() method of my plugin.

```csharp
            if (AzuExtendedPlayerInventory.API.IsLoaded())
            {
                AzuExtendedPlayerInventory.API.AddSlot($"Quiver", player => Functions.GetQuiverSlot(player, Functions.GetEquippedQuiverSlotName(player)), Functions.IsQuiverSlot);
            }
```

And another example, here is how I have done this in Fenrir's Curse
```csharp
            if (AzuExtendedPlayerInventory.API.IsLoaded())
            {
                int index = 1;
                foreach (GameObject item in AmplificationItems)
                {
                    AzuExtendedPlayerInventory.API.AddSlot($"Ring {index++}", player => Util.GetSlotItem(player, item.name), i => i?.m_dropPrefab.GetComponent<CustomSlotItem>()?.name == item.name);
                }
            }
```


And, another example of how you might make a slot for AdventureBackpacks

```csharp
API.AddSlot("AdvPack", GetBackpackItem, IsBackpackItem);

private ItemDrop.ItemData? GetBackpackItem(Humanoid player)
    {
        ItemDrop.ItemData? utilitySlot = player.GetInventory().GetEquippedItems().FirstOrDefault(i => i != null && i.m_dropPrefab
                                                                                                                && i.m_dropPrefab.name
                                                                                                                    is "BackpackMeadows"
                                                                                                                    or "BackpackBlackForest"
                                                                                                                    or "BackpackSwamp"
                                                                                                                    or "BackpackMountains"
                                                                                                                    or "BackpackPlains"
                                                                                                                    or "BackpackMistlands"
                                                                                                                    or "CapeSilverBackpack"
                                                                                                                    or "CapeIronBackpack");

        return utilitySlot;
    }

    private bool IsBackpackItem(ItemDrop.ItemData? item)
    {
        return item != null && item.m_dropPrefab && item.m_dropPrefab.name
            is "BackpackMeadows"
            or "BackpackBlackForest"
            or "BackpackSwamp"
            or "BackpackMountains"
            or "BackpackPlains"
            or "BackpackMistlands"
            or "CapeSilverBackpack"
            or "CapeIronBackpack";
    }
```