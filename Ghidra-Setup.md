# setting r2, r13
https://github.com/NationalSecurityAgency/ghidra/issues/325#issuecomment-565208276

Start by right-clicking anywhere in the listing view and selecting `Set Register Values`
![](https://imgur.com/5FFp8wz)

Set `r2` to `0x803d4980` (Repeat this process for `r13` and `0x803d2900`
![](https://imgur.com/H2cl4re)

Navigate to `Window -> Register Manager`and adjust the start and end addresses as shown below.

![](https://i.imgur.com/NcYTOFZ.png)
![](https://i.imgur.com/eJKJQRL.png)


# psq instructions

`quantize()` decompiling, etc.:
https://wiibrew.org/wiki/Paired_single#psq_st