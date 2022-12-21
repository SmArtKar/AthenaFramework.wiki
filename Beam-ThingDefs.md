Athena Framework allows modders to create Thing-based beams. (instead of vanilla's mote stream beams)

Your thing's ``thingClass`` should be set to ``BeamRenderer`` or it's child. It'll also need a ``BeamExtension`` mod extension which will hold your beam's parameters.

```cs
    public class BeamExtension : DefModExtension
    {
        // Range at which the beam is cut
        public float maxRange;
        // Delay between beam frames
        public int textureChangeDelay;
        // Amount of texture frames
        public int textureFrameAmount = 1;
        // Amount of textures for different beam lengths
        public int sizeTextureAmount = 1;
        // Duration after which beam will be destroyed. Disabled if set to -1
        public int beamDuration = -1;
    }
```

AF's beams can cycle through multiple textures based both on current tick(like frames) and on beam's current length. Your beam's textures could be set in multiple ways:

When your beam only has one frame and one size texture:

```BeamTexPath```

Due to how game loads it's assets, it's important that ``BeamTexPath.png`` still exists, even if your beam uses frame/size textures.

When your beam has only one size texture but multiple frames:

```
BeamTexPath
BeamTexPath1
BeamTexPath2
BeamTexPath3
```

When your beam has only one frame but multiple size textures

```
BeamTexPath
BeamTexPathA
BeamTexPathB
BeamTexPathC
```

When your beam has both multiple frames and size textures


```
BeamTexPath
BeamTexPathA1
BeamTexPathA2
BeamTexPathB1
BeamTexPathB2
```

In order to spawn your beam, you'll need to get your map's ``MapComponent_AthenaRenderer`` and call one of two following functions:
``BeamInfo CreateActiveBeam(Thing firstPoint, Thing secondPoint, ThingDef beamDef)`` allows to create "active" beams that follow their target
``StaticBeamInfo CreateStaticBeam(Thing firstPoint, Thing secondPoint, ThingDef beamDef)`` and ``StaticBeamInfo CreateStaticBeam(Vector3 firstPoint, Vector3 secondPoint, ThingDef beamDef, Map map)`` create "static" beams which don't move. ``Vector3`` overload uses object's ``DrawPos`` coordinates and not map tile coordinates.

To destroy a certain beam you can call ``DestroyBeam`` with either your ``BeamInfo``, ``StaticBeamInfo`` or ``BeamRenderer`` object as argument. You can also get ``BeamInfo`` or ``StaticBeamInfo`` from a ``BeamRenderer`` object by using ``GetActiveBeamInfo`` and ``GetStaticBeamInfo`` respectively. 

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

