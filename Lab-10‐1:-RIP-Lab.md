### Configure RIPv2 on Cisco Routers

1. Type `enable` to enter privileged user mode.
2. Then type `config terminal` or `conf t` to enable configurations.
3. Then type `router rip' to configure rip.
4. Then to use version 2 you need to type `version 2` or `v 2`

### Notes and Issues
Had a problem that the R3 network wasnt being recognized by the others, I just forgot to turn that RIP to version 2.
In packet tracer even though I am using ripv2 for all my routers, inside the pdu details it says rip v1.

