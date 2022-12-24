This article is for C# users who wish to use beams in their mods. All beam manipulation is done via ``MapComponent_AthenaRenderer`` map components. Beams split into two categories: active beams which are attached to their targets and static beams which keep their initial position. 

Active beams can be created by using one of two following methods
```cs
public BeamInfo CreateActiveBeam(Thing firstPoint, Thing secondPoint, ThingDef beamDef) { }

public BeamInfo CreateActiveBeam(Thing firstPoint, Thing secondPoint, ThingDef beamDef, Vector3 startOffset, Vector3 endOffset) { }
```
And static beams use these methods
```cs
public StaticBeamInfo CreateStaticBeam(Thing firstPoint, Thing secondPoint, ThingDef beamDef) { }

public StaticBeamInfo CreateStaticBeam(Vector3 firstPoint, Vector3 secondPoint, ThingDef beamDef, Map map) { }
```

All of these return BeamInfo objects

```cs
public class BeamInfo : IExposable
{
    public Thing beamStart;
    public Thing beamEnd;
    public BeamRenderer beam;
    public Vector3 startOffset;
    public Vector3 endOffset;
}

public class StaticBeamInfo : IExposable
{
    public Vector3 beamStart;
    public Vector3 beamEnd;
    public BeamRenderer beam;
}
```
Beams can be destroyed via ``DestroyBeam`` by passing either beam's ``BeamInfo`` or the beam object itself. If deletion was successful, it'll return true
```cs
public bool DestroyBeam(BeamInfo beamInfo) { }

public bool DestroyBeam(StaticBeamInfo beamInfo) { }

public bool DestroyBeam(BeamRenderer beam) { }
```
In case you need to get ``BeamInfo`` or ``StaticBeamInfo`` of your beam you can use
```cs
public BeamInfo GetActiveBeamInfo(BeamRenderer beam) { }

public StaticBeamInfo GetStaticBeamInfo(BeamRenderer beam) { }
```
If it can't find the required ``BeamInfo`` which can happen when the beam is located on a different map or you're attempting to get a wrong type of beam info, it will return null.

While it's recommended to use ``CompBeam``s, in some cases you may want to subclass ``BeamRenderer`` thing class
```cs
    public class BeamRenderer : ThingWithComps
    {
        public Vector3 firstPoint;
        public Vector3 secondPoint;
        public Matrix4x4 matrix;

        public List<List<Material>> materials; //First list is for distance-based textures, second list is for frames
        public Material currentMaterial;

        public int frameAmount = 0;
        public int frameDelayAmount = 0;
        public int currentFrame = 0;
        public int currentFrameTick = 0;

        public int sizeTextureAmount = 0;
        public int currentSize = 0;

        public int ticksLeft = -1;
        public int fadeoutTicks = -1;

        public float maxRange = 25.9f;
        public bool multipleTex = false;
    }
```
