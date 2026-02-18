Create a polygon around a latitude/ longitude point.

Has parameters for - 
- `Radius`
- `NumberOfPoints`
```csharp
LatitudeLongitude point = new(51.474821, -3.1710057);

List<double[]> result = Polygon.GeneratePolygonAroundPoint(point.Longitude, point.Latitude, 1000, 10);
```