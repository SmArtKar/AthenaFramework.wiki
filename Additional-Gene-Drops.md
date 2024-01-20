``GeneButcherProductExtension`` makes pawns with the affected genes drop additional loot upon being butchered

```cs
    public class GeneButcherProductExtension : DefModExtension
    {
        public Dictionary<ThingDef, int> additionalDrops;
        public bool affectedByEfficiency = false;
    }
```