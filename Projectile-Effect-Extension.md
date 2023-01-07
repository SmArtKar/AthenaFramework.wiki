``ProjectileEffectExtension`` mod extension allows projectiles to leave flecks, motes and effecters upon impact.

```cs
    public class ProjectileEffectExtension : DefModExtension
    {
        public EffecterDef effecter;
        public ThingDef mote;
        public FleckDef fleck;
    }
```

Here's an example of it in use

```xml
  <ThingDef ParentName="BaseBullet">
    <defName>Bullet_Revolver</defName>
    <label>revolver bullet</label>
    <graphicData>
      <texPath>Things/Projectile/Bullet_Small</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <projectile>
      <damageDef>Bullet</damageDef>
      <damageAmountBase>12</damageAmountBase>
      <stoppingPower>1</stoppingPower>
      <speed>55</speed>
    </projectile>
    <modExtensions>
      <li Class="AthenaFramework.ProjectileEffectExtension">
        <fleck>Fleck_BeamBurn</fleck>
        <effecter>DryadEmergeFromCocoon</effecter>
      </li>
    </modExtensions>
  </ThingDef>
```