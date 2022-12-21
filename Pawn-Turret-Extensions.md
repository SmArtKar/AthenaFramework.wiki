Vanilla turrets have a nasty flaw in their texture rendering - instead of using gun's ``graphicData`` they only use it's ``texPath``, preventing turret guns from using their ``drawSize`` of ``graphicClass``. You can solve this by adding a ``TurretGraphicOverride`` mod extension to the gun's def.

In case you want to make a mortar turret, you can add ``TurretRoofBlocked`` to a turret's gun and prevent it from firing under roofs.

You can add them by adding the following lines in your gun's def(not the pawn def)
```xml
    <modExtensions>
      <li Class="AthenaFramework.TurretGraphicOverride" />
      <li Class="AthenaFramework.TurretRoofBlocked" />
    </modExtensions>
```

``TurretGraphicOverride`` also supports turret offsets - by passing one or four vectors you can change turret's graphic offset

```cs
    public class TurretGraphicOverride : DefModExtension 
    { 
        public List<Vector3> offsets;
    }
```

Here's an example of how it could be done through XML. This would always offset turret by the same amount

```xml
    <modExtensions>
      <li Class="AthenaFramework.TurretGraphicOverride">
        <offsets>
          <li>(5.0, 0, 0)</li>
        </offsets>
      </li>
    </modExtensions>
```

While this would offset the turret based on the owner's direction


```xml
    <modExtensions>
      <li Class="AthenaFramework.TurretGraphicOverride">
        <offsets>
          <li>(5.0, 0, 0)</li>
          <li>(0, 0, 5.0)</li>
          <li>(-5.0, 0, 0)</li>
          <li>(0, 0, -5.0)</li>
        </offsets>
      </li>
    </modExtensions>
```
