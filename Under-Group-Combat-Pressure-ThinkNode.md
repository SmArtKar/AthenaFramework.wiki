This conditional think node works similarly to ``ThinkNodeConditional_UnderCombatPressure`` but instead of checking for a fixed amount of enemies it checks for enemies based on the amount of nearby allies. Required amount of enemies is ``groupPawnMultiplier`` multiplied by the amount of nearby allies(including the owner), and if that number is lower than ``soloMinPawns`` it's set to it instead.

```cs
    public class ThinkNodeConditional_UnderGroupCombatPressure : ThinkNode_Conditional
    {
        // Maximum distance to enemies
        public float maxThreatDistance = 3f;
        // At what distance allies are considered to be nearby
        public float maxAllyDistance = 3f;
        // Minimal amount of hostile pawns which is required the condition would be fulfilled
        public int soloMinPawns = 3;
        // How much hostile pawns are added to the minimum per ally nearby. With default settings, it will be 3 with 0 allies, 4 with 1, 6 with 2 and etc
        public int groupPawnMultiplier = 2;  
    }
```