# Topology Plan

## Scenario

A small technical facility contains:

- an administration workstation;
- staff PCs and laptops;
- guest wireless clients;
- IoT sensors and actuators;
- an IoT registration server;
- centralized monitoring services.

## Initial Device Plan

- 1 router or multilayer switch for inter-VLAN routing
- 2 access switches
- 1 wireless access point or wireless router
- 1 IoT registration server
- 1 monitoring server
- 1 administration PC
- 2 staff clients
- 1 guest client
- several IoT sensors and actuators

## Design Priorities

1. Clear VLAN separation
2. Simple and explainable routing
3. Explicit access-control policies
4. Observable permitted and blocked traffic
5. IoT behavior visible in Packet Tracer
6. Reproducible verification evidence

## Out of Scope for the First Version

- multiple dynamic routing protocols;
- route redistribution;
- enterprise-scale redundancy;
- complex WAN simulation;
- claims of production-grade security.
