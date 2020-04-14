Requirement that tests for the presence of a radiation field in Kerbalisms radiation model.

```
REQUIREMENT
{
  // The parameter name is not used, but should be provided to allow for
  // the possibility of other mods modifying contracts via ModuleManager.
  name = HasRadiationField
  
  type = HasRadiationField

  // Required, the field to reveal.
  // Possible values:
  // - INNER_BELT
  // - OUTER_BELT
  // - MAGNETOPAUSE
  // - ANY
  field = INNER_BELT

  // Required, the body of the radiation field
  targetBody = Duna
}
```
