``HediffCompProperties_Renderable`` allows you to make your hediffs display a certain graphic or/and a mote on their parent pawn

```cs
    public class HediffCompProperties_Renderable : HediffCompProperties
    {
        public HediffCompProperties_Renderable()
        {
            this.compClass = typeof(HediffComp_Renderable);
        }

        // Displayed graphic
        public GraphicData graphicData;
        // Mote attached to the hediff
        public ThingDef attachedMoteDef;
        // Offset of the attached mote
        public Vector3 attachedMoteOffset = new Vector3();
        // Scale of the attached mote
        public float attachedMoteScale = 1f;
        // If set to true, attached mote will be destroyed after hediff's removal
        public bool destroyMoteOnRemoval = true;
    }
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