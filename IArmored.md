``IArmored`` interface can be implemented on pawn, hediff and apparel comps. It's called in ``GetPostArmorDamage`` every time an armor calculation is required. ``armorStat`` is the relevant damage stat and ``metalArmor`` determines the VFX that are emitted upon partial/full damage mitigation

```cs
    public interface IArmored
    {
        public abstract void ApplyArmor(ref float amount, float armorPenetration, StatDef armorStat, 
        BodyPartRecord part, ref DamageDef damageDef, out bool metalArmor);
    }
```