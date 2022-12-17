By adding ``HediffCompProperties_RemoveOnSeverity`` you'll be able to make your hediff remove itself upon reaching a certain severity - for example to make a disease which causes an explosion upon reaching a certain stage using it in combination with ``HediffCompProperties_Bomb``

```cs
    public class HediffCompProperties_RemoveOnSeverity : HediffCompProperties
    {
        // Hediff will remove itself upon it's severity raising above this number
        public float removeSeverity = 1f;
    }
```