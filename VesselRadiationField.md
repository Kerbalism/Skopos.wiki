Per-vessel counter for radiation field crossings. Use this if you want to track the radiation field crossing events for a specific vessel.

A radiation field crossing happens when a vessel crosses radiation field boundary, either by entering or leaving the field.

```
PARAMETER
{
  // The parameter name is not used, but should be provided to allow for
  // the possibility of other mods modifying contracts via ModuleManager.
  name = VesselRadiationField
  
  type = VesselRadiationField

  // Required, the field to test.
  // Possible values:
  // - INNER_BELT
  // - OUTER_BELT
  // - MAGNETOPAUSE
  // - ANY
  field = OUTER_BELT

  // Min. and max. amount of crossings of the radiation field boundary.
  // Cannot be used in combination with stay_in or stay_out.
  crossings_min = 0
  crossings_max = 0

  // Requirement to stay inside or outside the given radiation field.
  // Cannot be used in combination with crossings_min or crossings_max.
  stay_in = False
  stay_out = True

  // Required, the body of the radiation field
  targetBody = @/targetBody
}
```