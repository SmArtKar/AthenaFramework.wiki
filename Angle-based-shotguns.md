Athena allows modders to make angle-based shotguns that deal AOE damage instead of targeting a single target. Shooting such a shotgun creates a slight lag spike but in most cases it should unnoticeable as long as pellet amount is kept at sane levels.

To turn your shotgun angular you'll need to add ``AthenaFramework.AngularShotgunExtension`` to your gun's mod extensions

```cs
    public class AngularShotgunExtension : DefModExtension
    {
        // Amount of pellets that your shotgun fires
        public int pelletCount;
        // Angle betweet fired pellets
        public float pelletAngle;
        // Chance for a pellet to hit a downed target when passing through a tile with one
        public float downedHitChance = 0.20f;
    }
``` 

After that you'll need to change ``Verb_Shoot`` to ``AthenaFramework.Verb_ShootAngularShotgun`` and it should be done