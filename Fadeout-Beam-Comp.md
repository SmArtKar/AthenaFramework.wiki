``CompProperties_BeamFadeout`` makes beams that it's attached to leave a fading temporary copy of them. Created beams are static and locked in place, even 
if the original beam was active.

``fadeoutTicks`` field determines how long(in ticks) it takes for the created beam to fade out completely

```cs
    public class CompProperties_BeamFadeout : CompProperties
    {
        public int fadeoutTicks = 10;
    }
```