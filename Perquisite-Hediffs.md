``HediffCompProperties_PerquisiteHediff`` can be used to make hediffs that require a certain other hediff to be implanted or to work.
Similarly to disableable hediffs, ``replacementDef`` must contain ``HediffCompProperties_HediffRestorer`` comp that acts as a temporary holder.

```cs
    public class HediffCompProperties_PerquisiteHediff : HediffCompProperties
    {
        public List<HediffDef> perquisites;
        // If hediff can be implanted without perquisites
        public bool applyWithoutPerquisites = false;
        // Wherever perquisite hediffs must be located on the same bodypart
        public bool samePartPerquisites = false;
        // If hediff should be disabled if one or multiple perquisites are missing
        public bool disableIfMissing = true;
        //Def of a hediff that will replace this hediff upon being disabled
        public HediffDef replacementDef;
    }
```