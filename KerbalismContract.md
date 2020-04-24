# KerbalismContract Parameter

`KerbalismContract` is designed to **track multiple vessels at once**, and test them all for a variable list of **sub parameters**. The sub parameters must be configured in a separate configuration node. 

During time warp, a `KerbalismContract` parameter will do in-between evaluations of vessels and bodies. It is therefore probably best practice to **avoid mixing it with any other vessel parameter** in any contract to avoid inconsistencies with contract configurators built-in evaluation of vessel parameters.

```
PARAMETER
{
  // The parameter name is not used, but should be provided to allow for
  // the possibility of other mods modifying contracts via ModuleManager.
  name = ProvideTvCoverage

  type = KerbalismContract

  // Optional, the title to display in the contract window
  title = This will be difficult

  // Required, name of the associated KerbalismContractRequirement configuration node
  requirementId = TVServiceFixedAntenna

  // Required, the duration of this contract.
  duration = 1y

  // Optional, type of duration.
  // There are 2 types:
  // - countdown (default): will start the clock with duration as soon as all
  //   mission parameters are met. It will continue to count down during times when
  //   not all parameters are met (see allowedDowntime). When the clock reaches 0,
  //   the mission is a success.
  // - accumulating: will accumulate the total time during which mission parameters are met,
  //   but will stop the clock when not all parameters are met (see allowedDowntime).
  //   When the clock reaches 0, the mission is a success.
  durationType = countdown

  // Optional. Amount of time to wait after the contract was acepted before the
  // mission clock starts running. Intended for missions that require an immediate
  // response, like observations of wildfires and such.
  // If the parameters are not met by that time, the mission will reset (or fail,
  // depending on allowReset and allowedDowntime).
  // Default is no wait duration.
  waitDuration = 10m

  // Optional, index of the waypoint in the conract that is created by a WAYPOINT_GENERATOR
  // behaviour. Useful with contracts that have multiple waypoints.
  // Default is waypoint index 0.
  waypointIndex = 0

  // When false, the contracts window will show one status entry for each vessel that
  // is considered in the parameter evaluation. Can become quite verbose, thus not
  // recommended for missions that will likely see many satellites.
  // Default is false.
  hideChildren = False

  // Optional, default is true. When true, the mission timer will be reset to the
  // duration value when the mission parameters are not met. When false, the mission
  // will fail.
  allowReset = false

  // Optional, the amount of time allowed for mission parameters not to be met
  // before the mission timer is reset or the mission fails (see allowReset).
  allowedDowntime = 4h

  // Optional, minimum amount of vessels that need to meet all mission parameters.
  // Default value is 1.
  minVessels = 1

  // Optional, allow vessels without Electricity to be considered in the contract
  // Default value is true
  requireElectricity = true

  // Optional, allow vessels without comm link to KSC to be considered in the contract
  // Default value is false
  requireCommunication = false
}
```

Note that `requireElectricity` and `requireCommunication` will be evaluated only once per update, with no substep evaluation.

# KerbalismContractRequirement

```
KerbalismContractRequirement
{
  // This is the ID referenced from the KerbalismContract parameter
  name = TVServiceFixedAntenna

  // Optional, title to display (in case the parameter doesn't have it's own title)
  title = Provide TV satellite service

  // ------------------------------------------------------------------------------
  // DANGER, WILL ROBINSON
  // ------------------------------------------------------------------------------
  // This is the maximum allowed time step in seconds for this requirement.
  // When time warping very fast, KerbalismContracts will evaluate substeps that are
  // no longer apart than max_steps seconds. In practice this means that, during
  // fast time warps that can easily go up to several days of simulator time in RO,
  // this value will cause hundreds, possibly thousands of substeps to be calculated
  // every frame.
  // ------------------------------------------------------------------------------
  // DO NOT USE. IF YOU DO, USE WITH EXTREME CAUTION, AND SET THIS VALUE AS HIGH AS
  // POSSIBlE, DEPENDING ON THE NATURE OF YOUR MISSION. YOU HAVE BEEN WARNED.
  // ------------------------------------------------------------------------------
  max_step = 3600

  // Sub requirement, any number of sub requirements is possible
  Requirement
  {
    // The type of the sub requirement. There are many types (see below).
    name = SubRequirementType
    ...
  }

  Requirement
  {
    name = OtherSubRequirementType
    ...
  }
}
```

## Sub Requirements

Sub requirements are mission parameters that need to be fulfilled. Only if one (or more) vessels meet all sub requirements, the `KerbalismContract` parameter is fulfilled and the mission timer will run in your favour.

It is possible to extend the list of sub requirements from 3rd party plugins (all they need to do is to implement a class deriving from `SubRequirement`).

The following sub requirements exist:

* [[AboveWaypoint]]
* [[Altitude]]
* [[EquipmentRunning]]
* [[ExperimentRunning]]
* [[ObserveBody]]
* [[SolarElevation]]