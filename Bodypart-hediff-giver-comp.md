By adding ``CompProperties_HediffBodypartGiver`` on your pawn's thingDef you can make them spawn with certain hediffs on certain bodyparts(or whole body if you don't assign a bodypart)

```cs
    public class CompProperties_HediffBodypartGiver : CompProperties
    {
        public List<HediffBodypartPair> bodypartPairs;
    }

    public class HediffBodypartPair
    {
        public BodyPartDef bodyPartDef;
        public HediffDef hediffDef;
    }
```

Here's an example of how this comp can be used

```xml
  <comps>
    <li Class="AthenaFramework.CompProperties_HediffBodypartGiver">
      <bodypartPairs>
        <li>
          <bodyPartDef>YourBodypart</bodyPartDef>
          <hediffDef>YourBodypartHediff</hediffDef>
        </li>

        <li>
          <hediffDef>YourBodypartlessHediff</hediffDef>
        </li>
      </bodypartPairs>
    </li>
  </comps>
```