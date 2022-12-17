Using ``HediffCompProperties_DamageAmplifier`` hediffs can change the amount of damage that any attacks instigated by the owner deal

```cs
    public class HediffCompProperties_DamageAmplifier : HediffCompProperties
    {
        //Modifier for 
        public float damageMultiplier = 1f;
    }
```

Here's an example of a hediff that amplifies all outgoing damage by 20%

```xml
  <HediffDef>
    <defName>DamageAmplifier</defName>
    <label>damage amplifier</label>
    <description>A swarm of powerful amplifying nanites that enhance both armor and weapons.</description>
    <hediffClass>HediffWithComps</hediffClass>
    <comps>
      <li Class="AthenaFramework.HediffCompProperties_DamageAmplifier">
        <damageMultiplier>1.2</damageMultiplier>
      </li>
    </comps>
  </HediffDef>
```

This is intentionally a comp and not a mod extension for the sake of flexibility. ``DamageMultiplier`` getter is virtual and can be overridden if needed.