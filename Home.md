# pyechomask  
## A python package that creates and manipulates noise and signal masks using echosounder data

![example mask](https://github.com/rolandproud/pyechomask/blob/master/plots/flagged%20SSLs.png)  

In the above example (underlying data recorded by a EK60 echosounder operating at 18 kHz), sound scattering layers (biological layers formed of mid-trophic level species such as zooplankton and small fish) are first identified (top plot: Sv value, dB re 1m<sup>-1</sup>), following [Proud et al. (2015)](https://research-repository.st-andrews.ac.uk/bitstream/handle/10023/8801/Proud_2015_MEE_Method_AM.pdf?sequence=1&isAllowed=y) and then individually masked (bottom plot: mask value) ready for further analysis (e.g. using [pyechometrics](https://github.com/rolandproud/pyechometrics)).