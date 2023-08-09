``Projectile_AOEHediff`` acts like a normal explosive projectile but instead of creating an explosion, it applies a hediff to all pawns in a specified radius

Radius, hediff def and hediff severity can be specified via a ``HediffProjectileExtension`` extension

```cs
    public class HediffProjectileExtension : DefModExtension
    {
        public float radius;
        public HediffDef hediff;
        // Severity that the hediff is set to if it didn't exist before
        public float initialSeverity = 1f;
        // Severity that is added to pawns that already had the hediff
        public float addedSeverity;

        public FleckDef tileFleck;
        public ThingDef tileMote;
        public EffecterDef tileEffecter;

        public FleckDef pawnFleck;
        public ThingDef pawnMote;
        public EffecterDef pawnEffecter;
    }
```