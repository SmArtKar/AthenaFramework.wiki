By adding ``Class="AthenaFramework.Tool_Shockwave"`` to your ``<tools>`` element you can make said attack create an explosion upon hitting.

```cs
    public class Tool_Shockwave : AdvancedTool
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