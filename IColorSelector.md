``IColorSelector`` allows an object to be used alongside a color selector gizmo and menu, similar to renderable apparel and hediffs

```cs
    public interface IColorSelector
    {
        public abstract Color PrimaryColor { get; set; }
        public abstract Color SecondaryColor { get; set; }
        public abstract bool UseSecondary { get; }
    }
```