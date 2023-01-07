The first amplifier is the one giving us real amplification of the signal from the resonant circuit. It is based on a MOSFET and looks like this:

![image](https://user-images.githubusercontent.com/57589120/211156479-c8ce826e-a670-461a-a486-d44551ddc8aa.png)\
Figure1

This circuit is known as common source amplifier. The specific one that Paul uses has a couple of extra features such as source degeneration and oscillation protection. The full schematics in the radio shows also decoupling and DC block capacitors, those are removed here so we can see the forrest despite the trees.

MOSFET signal input is on the gate, and the gate is isolated on the substrate, you can expect several GOhm of resistance! Therefore we have a gate current of 0. The BJT relies on current amplification, but MOSFET has no current in, so relies on voltage amplification. We have the following values for small signals at low frequencies:

Voltage gain: $A_V = - \frac{g_m R_D}{1+g_m R_S}$ where $g_m$ is the transconductance or transfer admittance (Y), the change in output current caused by a certain change in input voltage.\
Unloaded input inpedance: $Z_{in} = \infty$\
Unloaded output inpedance: $Z_{out} = R_D$

## An example
Lets consider Pauls construction where non-essential components are removed for simplicity:

![image](https://user-images.githubusercontent.com/57589120/211158297-f1bb9f5f-e3aa-4203-9d4c-1571f8540d10.png)\
Figure 2

Before using the gain formula, we need to find a value for the transconductance $g_m$. We use the datasheet for this, and 


