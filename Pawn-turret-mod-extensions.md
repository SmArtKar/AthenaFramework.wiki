Vanilla turrets have a nasty flaw in their texture rendering - instead of using gun's ``graphicData`` they only use it's ``texPath``, preventing turret guns from using their ``drawSize`` of ``graphicClass``. You can solve this by adding a ``TurretGraphicOverride`` mod extension to the gun's def.

In case you want to make a mortar turret, you can add ``TurretRoofBlocked`` to a turret's gun and prevent it from firing under roofs.

You can add them by adding the following lines in your gun's def(not the pawn def)
```xml
    <modExtensions>
      <li Class="AthenaFramework.TurretGraphicOverride" />
      <li Class="AthenaFramework.TurretRoofBlocked" />
    </modExtensions>
```