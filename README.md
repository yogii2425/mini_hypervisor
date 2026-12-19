# Mini Hypervisor Simulator (Distributed Computing, Module 3)

A small Python program that simulates one physical host (4 cores, 8192 MB) and the hypervisor that manages
virtual machines on it: VM lifecycle, admission control, vCPU overcommitment, templates, utilization and CPU scheduling.
No dependencies. Python 3.9+.

## Run
    python hypervisor_sim.py        (use `python3` on Mac/Linux; type one command at a time; `quit` to leave)
    python demo.py                  (replays the five required scenarios automatically)

## Files
- `hypervisor_sim.py`: the simulator
- `transcript.txt`: terminal transcript of the five required scenarios
- `explanations.md`: vCPU vs core, why pause keeps memory, overcommitment vs CPU ready time
- `demo.py`: scripted demo

## Commands
create NAME VCPU MEMORY_MB [DISK_GB] | start | pause | resume | stop | delete NAME | list | host | tick |
save-template VM TEMPLATE | create-from-template TEMPLATE NEWNAME | templates | help | quit
