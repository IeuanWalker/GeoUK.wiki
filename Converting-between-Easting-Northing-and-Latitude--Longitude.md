
## Easting/Northing to Latitude/ Longitude
```csharp
EastingNorthing eastingNorthing = new EastingNorthing(318768 , 175746);

LatitudeLongitude latLong = LatitudeLongitude.FromEastingNorthing(eastingNorthing.Easting, eastingNorthing.Northing);
```

## Latitude/ Longitude to Easting/Northing
