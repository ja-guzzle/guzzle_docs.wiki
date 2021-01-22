## Table of Contents
* **[Workload on Guzzle VM](#workload-on-guzzle-vm)**
* **[VM Sizing requirement](#vm-sizing-requirement)**
* **[Memory](#memory)**
* **[CPU](#cpu)**
* **[Disk](#disk)**
* **[Netwrk](#netwrk)**
* **[Recommended Shapes](#recommended-shapes)**


# Workload on Guzzle VM
1. Guzzle runs following services: Node, API and ES
2. Additionally Atlas can enabled on Guzzle VM and it takes xx minutes
3. When running Orchestration (job group or job) or external jobs 
4. Atlas sync will trigger local spark to sync up metadata
5. Running Guzzle jobs on Local spark (not recommended sizing is not required for it)


# VM Sizing requirement
## Memory


## CPU

## Disk

## Netwrk


## Recommended Shapes
1. Light env (<10 users, <100 guzzle jobs running every hour - assuming jobs finish fast) one without Atlas:
1. Light env (<10 users, <100 guzzle jobs running every hour - assuming jobs finish fast) with Atlas:
1. Large env (<100 users, <1000 guzzle jobs running every hour - assuming jobs finish fast) with Atlas:

