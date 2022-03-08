## Rstab GeometryProvider Implementation

Below is the code for the `GeometryProvider` class. The `GeometryProvider` implements the [`IGeometryProvider`](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaStatiCa.BimImporter/IGeometryProvider.cs) interface which is defined in the BimImporter Package.

```csharp
using IdeaStatiCa.BimImporter;

namespace IdeaRstabPlugin.Geometry
{
    internal class RstabGeometryProvider : IGeometryProvider
    {
        private readonly IGeometry _geometry;

        public RstabGeometryProvider(IGeometry geometry)
        {
            _geometry = geometry;
        }

        public IGeometry GetGeometry()
        {
            return _geometry;
        }
    }
}
```