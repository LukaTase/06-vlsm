# VLSM Addressing Challenge

_Level: intermediate — Enterprise Campus & LAN — VLSM · Subnetting · Prefix length · Address planning_

**Status: Self-checked.** Completed on 2026-12-29. Some requirements could not be machine-checked in BuildTheNet and rest on the builder's own confirmation, so this is not a machine-checked result.

Snapshot taken 2026-12-29. Built in a simulation — no physical or production equipment was involved.

## Scenario

Ashby Medical Group has been given 172.16.40.0/24 for a new clinic: a 100-host staff floor, a 50-host clinical floor, a 20-host admin office, and two router-to-router links. Plan the addressing so every segment fits with room to grow and nothing is wasted, then build it.

### Why it matters

Addressing is the part of a design you cannot refactor quietly. VLSM is how one /24 serves a 100-host floor and a two-address point-to-point link from the same block.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Divide one private block into subnets sized to each segment. | Passed | Sandbox check |
| 2 | Use /30 or /31 for the router-to-router links. | Passed | Sandbox check |
| 3 | Apply the planned addresses to every interface. | Passed | Sandbox check |
| 4 | Leave room for growth in the largest segment and say where. | Confirmed by learner | Self-check (not machine-checkable here) |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Router-1 | Gi0/0 | 172.16.40.225/30 | 255.255.255.252 | routed |  |
| Router-1 | Gi0/1 | 172.16.40.1/25 | 255.255.255.128 | routed |  |
| Router-2 | Gi0/0 | 172.16.40.226/30 | 255.255.255.252 | routed |  |
| Router-2 | Gi0/1 | 172.16.40.229/30 | 255.255.255.252 | routed |  |
| Router-2 | Gi0/2 | 172.16.40.129/26 | 255.255.255.192 | routed |  |
| Router-3 | Gi0/0 | 172.16.40.230/30 | 255.255.255.252 | routed |  |
| Router-3 | Gi0/1 | 172.16.40.193/27 | 255.255.255.224 | routed |  |
| PC-1 | Eth0 | 172.16.40.5/25 | 255.255.255.128 | VLAN 1 | 172.16.40.1 |
| PC-2 | Eth0 | 172.16.40.140/26 | 255.255.255.192 | VLAN 1 | 172.16.40.129 |
| PC-3 | Eth0 | 172.16.40.200/27 | 255.255.255.224 | VLAN 1 | 172.16.40.193 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Router-1](configs/Router-1.txt)
- [Router-2](configs/Router-2.txt)
- [Router-3](configs/Router-3.txt)
- [Switch-1](configs/Switch-1.txt)
- [Switch-2](configs/Switch-2.txt)
- [Switch-3](configs/Switch-3.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-pt-06-vlsm)
