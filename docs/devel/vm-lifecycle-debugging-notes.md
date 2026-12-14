# VM Lifecycle Debugging Notes

Quick reference notes for contributors inspecting VM lifecycle transitions and local debugging workflows:

- **Check resource state first:** Inspect VirtualMachine and VirtualMachineInstance status conditions, phases, and events before changing configuration.
- **Correlate control-plane and node logs:** Trace irt-api, irt-controller, and irt-handler logs around the transition timestamp to narrow down scheduling or launch issues.
- **Keep changes minimal and reproducible:** Reproduce the issue with a minimal manifest and verify fixes against clean test cases before opening a PR.
