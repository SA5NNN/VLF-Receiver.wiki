# Buffer amplifier circuit using BJT

The buffer amplifier creates a relatively high input impedance and low output impedance. This avoids the problem in electronics when low impedance
loads the output of another circuit such that it does not function as designed. In other words it provides impedance matching.

There are several variations and you can also use MOSFETs or OP-amps, BJT is not going to going to be able to compete with MOSFET or OP-amps as they
have naturally very high input impedance, but often BJT is good enough and certainly very simple to do and cheap as well.

Consider the following circuit:

![Buffer](https://user-images.githubusercontent.com/57589120/210811595-13c08be1-f5a1-4fa1-8ebc-4fe4d9f7087b.png)
Figure 1

C1 and C2 block DC from our circuit but allows the signal to buffer in and out.
Q1 is a NPN transistor such as BC547B.
R1 and R2 are a bias network for setting the Q point or quiescent point for the base of Q1.
Re limits the current Ic.

The transistor circuit is called emitter follower, voltage follower och common collector. It's amplification is slightly below one, but is considered to have unity gain, that is 1x amplification.

Unloaded input impedance $Z_{in} = R_1 \parallel R_2 \parallel h_{fe} r_e + (h_{fe} + 1) R_E$ where $h_{fe}$ denotes the small signal current gain.\
Unloaded output impedance $Z_{out} = R_E \parallel r_e$ where $r_e$ is the internal base-emitter junction resistance.\
   -> $r_e \approx \frac{0.025}{I_E}$, this requires transistor Q-point set correctly and room temprature.

It can be designed using the following procedure:
1. Calulate $V_B$ as $\frac{V_{CC} - V_{BE}}{2}$, this gives the Q-point or quiescent point a DC bias to allow the input signal the maximum swing. $V_{BE}$ can be had from the datasheet. It is usually around 0.7 V (a junction voltage drop).
1. Use the fact that $V_B = V_{CC} (\frac{R_2}{R_1 + R_2})$ and assign either R1 or R2 a value to calculate the other. $R_1 \parallel R_2$ often sets $Z_{in}$ since $h_{fe} r_e + (h_{fe} + 1) R_E$ becomes very large. If you want 50 k Ohm, maybe guess $R_1 = 100 kOhm$.
1. Calculate $R_E = \frac{$V_E$}{$I_E$}$ where $V_E = V_B - V_{BE}$. Select $I_E$ from a datasheet, i.e. 10 mA.
