``IHediffGraphicGiver`` and ``IEquippableGraphicGiver`` are used by renderable apparel and hediffs to get additional graphics. Can be used on hediff and apparel comps.

```cs
    public interface IHediffGraphicGiver
    {
        public abstract List<HediffGraphicPackage> GetAdditionalGraphics { get; }
    }

    public interface IEquippableGraphicGiver
    {
        public abstract List<ApparelGraphicPackage> GetAdditionalGraphics { get; }
    }
```