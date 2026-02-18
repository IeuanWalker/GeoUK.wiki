
## Easting/Northing to Latitude/ Longitude
```csharp
EastingNorthing eastingNorthing = new(318768 , 175746);

LatitudeLongitude latLong = LatitudeLongitude.FromEastingNorthing(eastingNorthing.Easting, eastingNorthing.Northing);
```

## Latitude/ Longitude to Easting/Northing
```csharp
LatitudeLongitude latitudeLongitude = new(51.474821, -3.1710057);

EastingNorthing latLong = EastingNorthing.FromEastingNorthing(latitudeLongitude.Latitude, latitudeLongitude.Longitude);
```
