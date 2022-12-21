Athena Beams can also have comps:

```cs
    public class CompBeam : ThingComp
    {
        protected virtual BeamRenderer Beam => parent as BeamRenderer;

        public virtual void PostValuesSetup() { }

        public virtual void PreDestroyBeam() { }

        public virtual void PreSelfDestroyBeam() { }

        public virtual void MaxRangeCut() { }
    }
```

``PostValuesSetup`` is called after beam was created and it's fields and textures were loaded
``PreDestroyBeam`` is called when the beam is about to be destroyed
``PreSelfDestroyBeam`` is called when beam is about to destroy itself either due to one of the connected points going out of range, changing maps or when the beam's duration runs out. Called before ``PreDestroyBeam``
``MaxRangeCut`` is called when the beam is about to destroy itself due to one the connected points going out of range. Called before ``PreSelfDestroyBeam`` and ``PreDestroyBeam``