# setting r2, r13
https://github.com/NationalSecurityAgency/ghidra/issues/325#issuecomment-565208276

Start by right-clicking anywhere in the listing view and selecting `Set Register Values`
![](https://i.imgur.com/5FFp8wz.png)

Set `r2` to `0x803d4980` (Repeat this process for `r13` and `0x803d2900`
![](https://i.imgur.com/H2cl4re.png)

Navigate to `Window -> Register Manager`and adjust the start and end addresses as shown below.

![](https://i.imgur.com/NcYTOFZ.png)
![](https://i.imgur.com/eJKJQRL.png)


# psq instructions

`quantize()` decompiling, etc.:
https://wiibrew.org/wiki/Paired_single#psq_st