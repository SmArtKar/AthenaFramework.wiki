``CompProperties_CustomApparelBody`` allows worn apparel to change wearer's body and head textures. Bodygear can also be set to ignore the wearer's bodytype similarly to headgear

```cs
    public class CompProperties_CustomApparelBody : CompProperties
    {
        // Custom graphic for the wearer's head
        public GraphicData bodyGraphicData = null;
        // Custom graphic for the wearer's head
        public GraphicData headGraphicData = null;
        // If bodygear should ignore bodytype in their texture paths similarly to headgear.
        public bool preventBodytype = true;
    }
```