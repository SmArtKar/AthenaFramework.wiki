By adding ``CompProperties_AdditionalApparelGraphics`` to your apparel, you can make it display additional textures when worn.
```cs
    public class CompProperties_AdditionalApparelGraphics : CompProperties
    {
        // Mote attached to the equipment piece
        public ThingDef attachedMoteDef;
        // Effecter attached to the equipment piece
        public EffecterDef attachedEffecterDef;
        // Offset of the attached mote
        public Vector3 attachedMoteOffset = new Vector3();
        // Scale of the attached mote
        public float attachedMoteScale = 1f;
        // Additional graphic layers with precis
        // Additional graphic layers with precise controls
        public List<ApparelGraphicPackage> additionalGraphics = new List<ApparelGraphicPackage>();
    }
```
You can precisely control each layer via ``ApparelGraphicPackage`` objects. These layers can be used with normal, transparent or masked graphic classes and shaders. You can also dynamically change the texture's color(in case of graphics without masks) or mask colors by using ``firstMask`` and ``secondMask``. These can be set to any value of ``ApparelPackageColor`` in order to dynamically change graphics' colors based on the apparel and it's wearer.
```cs 
    public class ApparelGraphicPackage
    {
        // Graphic data for this package.
        public GraphicData graphicData;
        // List of offsets. Specific for every direction if 4 are specified, else applies to all directions
        // Y dimension determines layer offset, use negative values to render the texture below the pawn
        public List<Vector3> offsets;
        // When set to true, graphic will change with the owner's bodytype, similarly to apparel
        public bool useBodytype = false;

        // Coloring for the first and second masks respectively
        // In case chosen shader does not support masks, first mask acts as color
        public ApparelPackageColor firstMask = ApparelPackageColor.None;
        public ApparelPackageColor secondMask = ApparelPackageColor.None;
    }

    public enum ApparelPackageColor
    {
        None,
        ApparelColor, //Apparel's material color
        FactionColor,
        IdeoColor,
        FavoriteColor,
        PrimaryColor,
        SecondaryColor
    }
```

If at least one package uses ``PrimaryColor`` or ``SecondaryColor``, the apparel will also have a gizmo that allows the player to choose the desired colors. Use ``SecondaryColor`` only when ``PrimaryColor`` is already in use.