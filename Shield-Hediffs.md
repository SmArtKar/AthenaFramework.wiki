By adding ``HediffCompProperties_Shield`` you can make your hediff apply a shield. Preventing pawns from using ranged weapons isn't supported at the moment.

```cs
    public class HediffCompProperties_Shield : HediffCompProperties_Renderable
    {
        // Maximum amount of energy that the shield can hold
        public float maxEnergy = 0f;
        // How much energy is recharged every tick
        public float energyRechargeRate = 0f;
        // How much energy is lost per unit of damage
        public float energyPerDamageModifier = 0.33f;
        // How long(in ticks) it takes for a shield to go back online after it has been destroyed
        public int resetDelay = 1;
        // What fraction of shield's max energy it has after resetting
        public float energyOnReset = 0.2f;
        // What fraction of shield's max energy should it start after being applied
        public float energyOnStart = 1f;
        // Whenever the shield blocks all damage/stun from the attack that breaks it or not
        public bool blockOverdamage = true;
        // Whenever the shield reduces damage/stun of the attack that broke it by what energy it had left(considering energyPerDamageModifier and energyPerStunModifier)
        public bool consumeOverdamage = false;

        // Whenever the shield blocks ranged/explosive/melee damage
        public bool blocksRangedDamage = true;
        public bool blocksExplosions = true;
        public bool blocksMeleeDamage = false;

        // If the shield should only block particular damage defs or not
        public List<DamageDef> blockDamageDefs;
        // What types of stuns the shield should block. If set to false no stuns will be blocked
        public List<DamageDef> absorbStuns;
        // How much energy is lost per unit of stun.
        public float energyPerStunModifier = 0.5f;

        // What types of damage should cause the shield to instantly shatter
        public List<DamageDef> shatterOn = new List<DamageDef>() { DamageDefOf.EMP };
        // If the shield should create an explosion upon being destroyed
        public bool explosionOnShieldBreak = false;
        // Damage type and radius of the explosion
        public DamageDef explosionDef = DamageDefOf.Flame;
        public float explosionRadius = 2.9f;

        // Shield sounds and flecks
        public SoundDef absorbSound;
        public SoundDef resetSound;

        public FleckDef absorbFleck;
        public FleckDef breakFleck;
        // Effecter that's used upon shield shattering
        public EffecterDef shieldBreakEffecter = EffecterDefOf.Shield_Break;

        // Whenever the shield should display a charge gizmo and what text and hover tip should it have
        public bool displayGizmo = true;
        public string gizmoTitle = "";
        public string gizmoTip = "";

        // Shield scale based on amount of energy left
        public float minDrawSize = 1.2f;
        public float maxDrawSize = 1.55f;
        // Whenever the shield should scale with owner's draw size
        public bool scaleWithOwner = true;
        // Whenever the shield should have the vanilla spinning effect. Turn off in case you're using custom asymmetric textures
        public bool spinning = true;
    }
```

Here's an example of a hediff that applies a shield with EMP blocking and a glow mote effect

```xml
  <HediffDef>
    <defName>ShieldWithEMPBlock</defName>
    <label>shield with an EMP block</label>
    <description>A shield hediff that has 200 energy and blocks EMPs.</description>
    <hediffClass>HediffWithComps</hediffClass>
    <comps>
      <li Class="AthenaFramework.HediffCompProperties_Shield">
        <maxEnergy>200</maxEnergy>
        <energyRechargeRate>0.14</energyRechargeRate>
        <resetDelay>3200</resetDelay>

        <absorbStuns>
          <li>EMP</li>
        </absorbStuns>
        <energyPerStunModifier>0</energyPerStunModifier>
        <shatterOn /> <!-- This makes shatterOn into an empty list, overriding the default behavior of breaking upon being EMPed -->

        <absorbFleck>ExplosionFlash</absorbFleck>
        <breakFleck>ExplosionFlash</breakFleck>
        <shieldBreakEffecter>Shield_Break</shieldBreakEffecter>

        <absorbSound>EnergyShield_AbsorbDamage</absorbSound>
        <resetSound>EnergyShield_Reset</resetSound>

        <displayGizmo>true</displayGizmo>
        <gizmoTitle>shield with an EMP block</gizmoTitle>
        <gizmoTip>A shield hediff that has 200 energy and blocks EMPs.</gizmoTip>

        <minDrawSize>1.2</minDrawSize>
        <maxDrawSize>1.55</maxDrawSize>
        <scaleWithOwner>true</scaleWithOwner>
        <graphicData>
          <texPath>Other/ShieldBubble</texPath>
          <graphicClass>Graphic_Single</graphicClass>
          <shaderType>Transparent</shaderType>
          <color>(1.0, 0.9, 0.5)</color>
        </graphicData>
        <attachedMoteDef>AM_Mote_MechApotheosisGlow</attachedMoteDef>
      </li>
    </comps>
  </HediffDef>
```