``CompProperties_AbilityShockwave`` acts similarly to shockwave tool, creating an explosion upon casting the ability. Explosion can also be made directional and spread in a cone using the ``explosionAngle`` field

```cs
    public class CompProperties_AbilityShockwave : CompProperties_AbilityEffect
    {
        public DamageDef explosionDamageDef;
        public int explosionDamage;
        public float explosionPenetration;
        public ThingDef spawnedThingDef;
        public int spawnThingCount;
        public float spawnThingChance;
        public GasType? explosionGasType;
        public float explosionFireChance;
        public bool damageFalloff;
        public bool doExplosionVFX;
        public float propagationSpeed;
        public float? explosionAngle;
        public float explosionRadius;
    }
```