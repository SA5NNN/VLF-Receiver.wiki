The ferrite rod antenna is a resonant construction, the parts for the schematics to look out for is:

![image](https://user-images.githubusercontent.com/57589120/210967854-4b436277-4916-4a29-8ef5-a8dec0e94bba.png)
Figure 1

The diodes are special diodes designed to provide capacitance as the forward voltage increase. They are called varactors or varicaps. Since they require DC to regulate the capacitance, capacitor C3 is added to block the DC from entering the rest of the circuit. If we decide to use capacitors instead the schematics can be written like this:

![image](https://user-images.githubusercontent.com/57589120/210969014-44074993-24c6-4927-8e51-63a384ed27ef.png)
Figure 2

It now becomes a bit clearer that this circuit is a parallel resonance circuit where L is out antenna so it will pickup signals that will excite the resonator. We can calculate the frequency where the circuit is resonant with the formula $f = \frac{1}{2 \pi \sqrt{LC}}$\
Entering the component values from the scematics we get $f = \frac{1}{2 \pi \sqrt{0.0885 * 1.5e-12}} = 13813$ Hz.