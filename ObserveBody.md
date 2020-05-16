Tests if there is a line of sight from a vessel to the target body. Will test for occluders (moons and planets).

```
Requirement
{
  name = ObserveBody

  // Optional, max. distance to the body in meters.
  maxDistance = 120000

  // Optional, max. distance to the body expressed in AU.
  // 1 AU = the average distance from the home body to its sun.
  maxDistanceAU = 1.2

  // Optional, percentage of the surface that needs to be seen
  // by at least one of the vessels that meet all requirements of
  // the KerbalismContract parameter.
  minSurface = 85

  // Optional, min. angular velocity in degrees per minute
  // (angular velocity = rate of elevation change, or how fast a tracking
  // dish on the surface needs to turn to track the satellite)
  minAngularVelocity = 1

  // Optional, max. angular velocity in degrees per minute
  maxAngularVelocity = 14

  // Optional, min. elevation above horizon
  minElevation = 15
}
```