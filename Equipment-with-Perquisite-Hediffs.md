``CompProperties_PerquisiteEquippable`` allows to make ``CompEquippable`` objects require certain hediffs to be equipped.

```cs

    public class CompProperties_PerquisiteEquippable : CompProperties
    {
        // List of perquisite hediffs that are required for apparel to be equipped
        public List<HediffDef> perquisites;
        // If equipment should be dropped without perquisite hediffs
        public bool dropWithoutPerquisites = false;
        // Text that's displayed when required hediffs are missing
        public string cantReason = "Missing required hediffs";
    }
```