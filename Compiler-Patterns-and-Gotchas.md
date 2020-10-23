###  Modulo instruction generation

This pattern denotes a modulo operation: `r3 % r4`:
```
divwu r0, r3, r4
mullw r0, r0, r4
subf  r0, r0, r3
```