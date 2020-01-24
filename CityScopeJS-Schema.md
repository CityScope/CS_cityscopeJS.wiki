# Data Requirements 

## `geogrid:geojson`
Minimal data for initiation is a valid GeoJson `FeatureCollection` of at least one `Polygon` feature. 

```
{
  "type": "FeatureCollection",
  "properties": {
    "header": {},
```
____________________
**optional fields**
```
    "TUI_mapping": {"125":"1","146":"2"},
    "interactive_mapping": {"1245":"1","1472":"2"}
  },
```
____________________
```
  "features": [
    {
      "type": "Feature",
      "properties": {},
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
             __lat__,
              __long__
            ],
            [
             __lat__,
              __long__
            ],
            [
              __lat__,
              __long__
            ],
            [
             __lat__,
              __long__
            ],
            [
             __lat__,
              __long__
            ]
          ]
        ]
      }
    }...
  ]
}
```