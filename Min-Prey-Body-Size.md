``MinPreySizeExtension`` mod extension allows you to specify minimum body size for predator's prey. You can use it by adding it to a pawn's ThingDef

```cs
    public class MinPreySizeExtension : DefModExtension
    {
        public float minPreyBodySize = 0f;
    }
```