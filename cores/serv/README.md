riscv-formal proofs for SErial RiscV (SERV)
===========================================

Quickstart guide:

First install Yosys, SymbiYosys, and the solvers. See
[here](http://symbiyosys.readthedocs.io/en/latest/quickstart.html#installing)
for instructions. Then clone SERV and generate the formal checks
(`generate.sh` fetches olofk/serv into `serv-src/`, the only external
source tree needed):

```
bash generate.sh
```

Then run the formal checks:

```
make -C checks -j$(nproc)
bash cexdata.sh
```
