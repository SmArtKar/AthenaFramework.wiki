``HediffCompProperties_Modular `` allows to create "modular" hediffs that can have certain modules installed into them.

```cs
    public class HediffCompProperties_Modular : HediffCompProperties
    {
        // IDs of modules that can be inserted into this hediff. A module can be inserted if it has at least one matching ID
        public List<string> moduleIDs = new List<string>();

        // List of groups that are active when none of the inserted modules have overlapping IDs
        public List<ModularHediffGroup> defaultGroups = new List<ModularHediffGroup>();
    }
```

In order to make a certain thing into an implant module it needs two comps:
``CompUsable_HediffModule`` would allow the part to be installed
```xml
  <li Class="CompProperties_Usable">
    <compClass>CompUsable_HediffModule</compClass>
  </li>
```
While ``CompProperties_UseEffectHediffModule`` contains module info
```cs
    public class CompProperties_UseEffectHediffModule : CompProperties_Usable
    {
        public ModularHediffGroup moduleData;
        // If this module can be ejected
        public bool ejectable = true;
        // Sound that is played when the module is ejected
        public SoundDef ejectSound;
        // List of comps that are applied when this module is attached
        public List<HediffCompProperties> comps;
    }
```
Installed modules apply their comps to their hediff and can modify stages in order to apply effects. Amount of stages has to either be equal or more than the amount of stages that the hediff contains (1 for cases when the hediff has no stages)

```cs
    public class ModularHediffGroup
    {
        // List of module IDs. Modules with overlapping IDs conflict and can't be installed together
        // Can be installed into any hediff that has at least one ID from this field
        public List<string> moduleIDs = new List<string>();

        // Stats that this group modifies
        public List<StageOverlay> modifiedStages = new List<StageOverlay>();
    }
```

``StageOverlay`` contain all the fields that a normal stage has and modify the original values by either replacing them(for true/false, string and def valeus) or modify(for factors/offsets)

Modular hediffs require their ``hediffClass`` to be set to one of the following values:

```cs
public class Hediff_Modular : HediffWithComps { }

public class Hediff_ModularAddedPart : Hediff_AddedPart { }

public class Hediff_ModularImplant : Hediff_Implant { }
```