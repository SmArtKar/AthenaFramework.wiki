``HediffCompProperties_Renderable`` allows you to make your hediffs display a certain graphic or/and a mote on their parent pawn.

```cs
    public class HediffCompProperties_Renderable : HediffCompProperties
    {
        public HediffCompProperties_Renderable()
        {
            this.compClass = typeof(HediffComp_Renderable);
        }

        // Displayed graphic
        public GraphicData graphicData;
        // Altitude for graphic rendering
        public AltitudeLayer altitude = AltitudeLayer.MoteOverhead;
        // Mote attached to the hediff
        public ThingDef attachedMoteDef;
        // Effecter attached to the hediff
        public EffecterDef attachedEffecterDef;
        // Offset of the attached mote
        public Vector3 attachedMoteOffset = new Vector3();
        // Scale of the attached mote
        public float attachedMoteScale = 1f;
        // If set to true, attached mote will be destroyed after hediff's removal
        public bool destroyMoteOnRemoval = true;
        // If this graphic should be rendered only when the pawn is drafted. Overriden by graphic package settings
        public bool onlyRenderWhenDrafted = false;
        // Additional graphic layers with more precise controls. These are drawn on the same layer as pawn by default
        public List<HediffGraphicPackage> additionalGraphics = new List<HediffGraphicPackage>();
    }
```

Similarly to multilayered apparel, renderable hediffs allow users to add multiple layers of graphics with flexible settings. Main difference is that hediff graphics allow usage of gradients based on owner's health and hediff's severity. Only ``firstMask`` can be set to use gradients. In order to prevent lag spikes, gradients are dynamically cached with amount of cached graphics being equal to ``gradientVariants``. Increasing this value will provide more smooth transitions at cost of possible lag spikes at high values.

```cs
    public class HediffGraphicPackage
    {
        // Graphic data for this package.
        public GraphicData graphicData;
        // List of offsets. Specific for every direction if 4 are specified, else applies to all directions
        // Y dimension determines layer offset, use negative values to render the texture below the pawn
        public List<Vector3> offsets;

        // Coloring for the first and second masks respectively. Only firstMask supports gradients
        // In case chosen shader does not support masks, first mask acts as color
        public HediffPackageColor firstMask = HediffPackageColor.None;
        public HediffPackageColor secondMask = HediffPackageColor.None;

        // Gradient points. Requires firstMask to be set to either SeverityGradient or HealthGradient
        public List<GradientPoint> gradient;
        // Determines the amount of graphics generated for the gradient. Higher numbers increase RAM usage but provide a smoother transition.
        public int gradientVariants = 10;

        // If this graphic should be rendered only when the pawn is drafted. Overrides the props field
        public bool onlyRenderWhenDrafted = false;

        // If this graphic adds owner's bodytype (if such exists) to its path, similarly to apparel
        public bool useBodytype = false;
    }

    public enum HediffPackageColor
    {
        None,
        LabelColor,
        FactionColor,
        IdeoColor,
        FavoriteColor,
        SkinColor,
        PrimaryColor,
        SecondaryColor,
        ParentColor,
        SeverityGradient,
        HealthGradient,
        ParentGradient,
    }
```

If at least one package uses ``PrimaryColor`` or ``SecondaryColor``, the hediff will also have a gizmo that allows the player to choose the desired colors. Use ``SecondaryColor`` only when ``PrimaryColor`` is already in use.

``ParentColor`` and ``ParentGradient`` only work when the package is on certain comps, for example - using ``ParentGradient`` on a shield comp will use shield's HP in percentage (0 - 1.0) as gradient value

When using severity or health based gradients, you'll need to specify gradient colors via ``gradient`` field. Each gradient point contains it's position(with 1 being 100% severity or health) and color

```xml
    <li>
      <position>0.5</position>
      <color>(1, 0.5, 0)</color>
    </li>
```

Here's an example of a hediff that gives the owner a glow effect mote

```xml
  <HediffDef>
    <defName>GlowHediff</defName>
    <label>glow hediff</label>
    <description>A hediff that gives the owner a glow effect mote.</description>
    <hediffClass>HediffWithComps</hediffClass>
    <comps>
      <li Class="AthenaFramework.HediffCompProperties_Renderable">
        <attachedMoteDef>Mote_MechResurrectFlash</attachedMoteDef>
      </li>
    </comps>
  </HediffDef>
```

Attached motes will be maintained every tick and forcefully destroyed upon hediff's removal unless ``destroyMoteOnRemoval`` is set to false