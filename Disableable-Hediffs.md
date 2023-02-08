Using ``HediffCompProperties_DisableOnDamage`` you can disable hediffs upon the owner being damaged. Main use of this is to make implants that disable upon being hit with EMP. Upon triggering, original hediff would be temporary removed and "stored" in a new ``replacementDef`` hediff. Upon that hediff being destroyed, the original would be restored.

```cs
    public class HediffCompProperties_DisableOnDamage : HediffCompProperties
    {
        //Def of a hediff that will replace this hediff upon being disabled
        public HediffDef replacementDef;
        // Minimal amount of damage required to disable the hediff
        public float minDamage = 0f;
        // White and black lists for damageDefs. Defaults to all damage defs
        public List<DamageDef> damageDefWhitelist;
        public List<DamageDef> damageDefBlacklist;
        // After what time the hediff should be reenabled. When set to -1, parent hediff will only be reenabled when the replacement hediff is disabled
        public int disabledDurationTicks = -1;
        // When set to true, disabled duration will be increased even when the hediff is already disabled
        public bool increaseDisabledDuration = true;
        // When set, disabledDurationTicks will be replaced by values from this curve with X being the amount of damage dealt
        public SimpleCurve durationScaling;
    }
```

``replacementDef`` must contain ``HediffCompProperties_HediffRestorer`` comp that acts as a temporary holder. It's also recommended to add ``HediffCompProperties_SeverityPerDay`` to remove the holder hediff after a certain period of time and restore the original.