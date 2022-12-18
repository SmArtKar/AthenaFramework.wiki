By adding a ``BeamProjectile`` mod extension you can make your projectile have a beam linking them and their firer. This looks the best on high-speed projectiles as the beam will look unnatural if the firer moves while the projectile is in flight.

```cs
    public class BeamProjectile : DefModExtension
    {
        // BeamRenderer thing def
        public ThingDef beamType;
    }
```

Here's an example of how it can be added via XML

```xml
    <modExtensions>
      <li Class="AthenaFramework.BeamProjectile">
        <beamType>yourBeamDefName</beamType>
      </li>
    </modExtensions>
```