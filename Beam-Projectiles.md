By adding a ``CompProperties_BeamProjectile`` comp you can make your projectile have a beam linking them and their firer. This looks the best on high-speed projectiles as the beam will look unnatural if the firer moves while the projectile is in flight.

Beam def must be have a ``BeamActive`` ``thingClass`` or be a subclass of ``BeamActive``

```cs
    public class CompProperties_BeamProjectile : CompProperties
    {
        public ThingDef beamDef;
    }
```

Here's an example of how it can be added via XML

```xml
    <comps>
      <li Class="AthenaFramework.CompProperties_BeamProjectile">
        <beamType>yourBeamDefName</beamType>
      </li>
    </comps>
```