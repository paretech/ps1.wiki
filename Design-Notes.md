## Unregulated Power Supply
# Power Supply Filtering
Aluminum electrolytics are used for power supply filtering.<sup>[1](#AOE)</sup>

## Positive Voltage Regulator
### Bypass Capacitors
It is recommended that the regulator input be bypassed with capacitor if the regulator load capacitance is large. An input bypass capacitor should be selected to provide good high frequency characteristics to insure stable operation under all load conditions. A 0.33 uF or larger tantalum, mylar or other capacitor having low internal impedance at high frequencies should be chosen. The bypass capacitor should be mounted with the shortest possible leads directly across the regulator input terminals.<sup>[2](#L78)</sup>

No output bypass capacitor is needed for stability but it does improve transient response.<sup>[1](#L78)</sup>

## Reverse Polarity Protection
In addition to protecting against reverse polarity connection caused by operator error or equipment failure, the diodes protect against latch-up problems.<sup>[2](#L78)</sup>

# References
1. <a name="AOE"></a> [Horowitz, Paul, and Winfield Hill. 2015. The art of electronics. New York: Cambridge University Press.](http://artofelectronics.net/)
2. <a name="L78"></a>: [L7800 Datasheet](https://www.mouser.com/ds/2/389/l78-974043.pdf)