# Kerbalism Contracts Documentation

This documentation is intended for people who want to create their own missions that build on top of Kerbalism Contracts. A good understanding of the [Contract Configurator](https://github.com/jrossignol/ContractConfigurator/wiki) configuration is required.

Kerbalism Contracts extends Contract Configurator by a choice of new contract parameters, requirements and behaviours.

# Kerbalim Contracts specific extensions

These are new extensions to ContractConfigurator added by KerbalismContracts.

## Behaviours

In CC, a `Behaviour` is an action that can be performed when a contract is offered or completed

* [[ShowRadiationField]]

## Requirements

In CC, a `Requirement` is a condition that must be met before a contract can be offered.

* [[HasRadiationField]]


## Parameters

Parameters are the conditions of a contract that must be met in order to complete it.

* [[RadiationField]]
* [[VesselRadiationField]]
* [[VesselExperimentRunning]]

# The KerbalismContract Parameter

The `KerbalismContract` parameter is a bit different from the others, it needs some extra configuration and a bit of knowledge about the internal system. It also is at the core of most of the contracts, which is why it has it's own [[KerbalismContract]](documentation page).
