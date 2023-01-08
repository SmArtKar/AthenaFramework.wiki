``CompProperties_BeamFadeout`` makes beams that it's attached to leave another beam. ``beamDef`` must be a ``BeamStatic`` object for this to work.

``fadeoutTicks`` field determines how long(in ticks) it takes for the created beam to fade out completely. It also overrides fadeout time and beam duration specified in ``BeamExtension`` of that def.

```cs
    public class CompProperties_BeamFadeout : CompProperties
    {
        public int fadeoutTicks = 10;
        public ThingDef beamDef;
    }
```