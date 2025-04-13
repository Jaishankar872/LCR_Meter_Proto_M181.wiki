# RC Series Basic Circuit
## Forward Gerenal Method

General formula $V_T=I_T*Z$ (or) $I_T=V_T/Z$

 Polar form, $Z=Z \angle  \theta$
 Cartesian Form, $Z= R + jX_c$
 
 
 To find value, $Z=\sqrt{R^2+X_c^2}$
Capactive Impedance $X_c=\frac1{2\pi fC}$
Phase shift, $\angle \theta = \tan^{-1}(\frac{X_c}R)$

## Do this Reverse to find ESR, $X$ Value
Input Value List $V_T, \angle \theta ,I_T, f,R$

Phase shift time to Degree
$$
\angle \theta = 360 \degree * t*f \\
\angle \theta = 2 \pi * t*f \\
where \space t\space time \space period,\space measured
$$
***
As pervious calculating method 
$Z=V_T/I_T$
$Z= R + jX_c$


$R_c$ is the calculated value from the measurement.
$$
Z = \sqrt{R_c^2 + X_c^2}
$$
$$
Z^2 = R_c^2 + X_c^2 \quad \text{Equation - 1}
$$
$\tan \theta = \frac{X_c}{R_c}$
$$
X_c = \tan \theta \cdot R_c \quad \text{Equation - 2}
$$
Applying Equation 2 in Equation 1:
$$
Z^2 = R_c^2 + (\tan \theta \cdot R_c)^2
$$
$$
Z^2 = R_c^2 \cdot (1 + \tan^2 \theta)
$$
$$
Z = R_c \cdot \sqrt{1 + \tan^2 \theta}
$$
Solving for $R_c$:
$$
R_c = \frac{Z}{\sqrt{1 + \tan^2 \theta}}
$$
Now solving for $X_c$:
$$
X_c = \sqrt{Z^2 - R_c^2}
$$
Similarly equation also applied to Calculated inductor $X_L$ as well
****
Capacitance, $C=1/2\pi f X_c$
Capactior's, $ESR = R_c-R$
Dissipation factor, $D= \tan (ESR/X_c)$
****