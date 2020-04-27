This part module models a piece of equipment (navigation system transmitter, UHF TV transponder, earth observing equipment etc.) on the vessel. It will consume the configured amount of electricity and start/stop the equipment if the required bandwidth minimum (if any) is not met.

Used in conjunction with the [[EquipmentRunning]] sub parameter.

```
MODULE
{
  name = ModuleKsmContractEquipment

  // equipment ID. this is referenced in the EquipmentRunning parameter.
  id = transitTransmitter 

  // UI display name, for the right-click menu on the part
  title = TRANSIT transmitter 

  // The amount of EC/s consumed while this is working. Should not be 0.
  RequiredEC = 0.001

  // Optional, the amount of data in MB/s that can be transmitted over the
  // established data connection to KSC
  RequiredBandwidth = 0.002 // in MB/s

  // Optional, name of the animation on the part to play on the part when this
  // is turned on or off
  animationName = extendAntenna

  // Optional, name of the group for the right-click menu on the part
  uiGroupName = Equipment

  // Optional, user-facing (maybe localized) name of the group, this will be
  // displayed in the right-click menu on the part. If not set, uiGroupName is used.
  uiGroupDisplayName = Expensive Transmitter
}
```
