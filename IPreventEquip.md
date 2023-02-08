``IPreventEquip`` allows to prevent objects with ``CompEquippable`` from being equipped by pawns

```cs
    public interface IPreventEquip
    {
        public abstract bool PreventEquip(Pawn pawn, out string cantReason);

        // Must be added to AthenaCache.equipCache to work
        // AthenaCache.AddCache(this, AthenaCache.equipCache, parent.thingIDNumber)
    }
```