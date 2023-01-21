``IDamageResponse`` has a single method ``PreApplyDamage`` which is called when a pawn is about to take damage. It works on hediff comps.

```cs
    public interface IDamageResponse
    {
        public abstract void PreApplyDamage(ref DamageInfo dinfo, ref bool absorbed);
    }
```