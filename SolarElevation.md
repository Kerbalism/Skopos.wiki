Test the angle of sunlight on the surface directly below the vessel. Angles can be negative too, which allows you to require the vessel to be on the night side of a body.

```
Requirement
{
  name = SolarElevation

  // min. angle of sunlight on the surface, in degrees
  // 90 = sun is directly behind satellite
  // 0 = sun is at the horizon
  // <0 = sun is below the horizon
  min = 45.0

  // max. angle of sunlight on the surface, in degrees
  max = 86.0

  // Opitonal description
  description = Daylight, but avoid glints
}
```