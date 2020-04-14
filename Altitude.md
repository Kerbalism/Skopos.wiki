```
Requirement
{
  name = Altitude

  // min/max or minR/maxR must be provided.
  // if both are given, min/max will override minR/maxR.
  
  // min/max: minimum and maximum altitude in meters above the surface.
  // either min or max can be omitted.
  min = 0
  max = 90000 // absolute altitude

  // minR/maxR: minimum and maximum altitude expressed in body radii above the surface.
  // either minR or maxR can be omitted.
  maxR = 0.15 // fraction of body radius: this is 90 km on Kerbin, 955km on Earth

  // optional, if not provided a description will be auto-generated
  description = Don't be too low
}
```
