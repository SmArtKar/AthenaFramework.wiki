``CompProperties_ProjectileScattershot`` will make projectiles that its attached to burst into a shotgun shot mid-flight. Projectile's def must have an ``AngularShotgunExtension`` for it to function.

```cs
    public class CompProperties_ProjectileScattershot : CompProperties
    {
        public float scatterRange = 4.9f;
        public float pelletRange = 7.9f;
    }
```