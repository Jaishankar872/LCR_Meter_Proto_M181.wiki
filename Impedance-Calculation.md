# RC Series Basic Circuit
## Forward General Method

General formula $V_T=I_T \cdot Z$ (or) $I_T=\frac{V_T}{Z}$

- Polar form: $Z=Z \angle \theta$
- Cartesian form: $Z= R + jX_c$

To find value:  
$Z=\sqrt{R^2+X_c^2}$  
Capacitive Impedance: $X_c=\frac{1}{2\pi fC}$  
Phase shift: $\angle \theta = \tan^{-1}\left(\frac{X_c}{R}\right)$

## Reverse Method to Find ESR and $X$ Value
Input Value List: $V_T$, $\angle \theta$, $I_T$, $f$, $R$

### Phase Shift Time to Degree
$\angle \theta = 360^\circ \cdot t \cdot f$  
or  
$\angle \theta = 2 \pi \cdot t \cdot f$  
where $t$ is the time period (measured).

---

### Previous Calculation Method
$Z = \frac{V_T}{I_T}$  
$Z = R + jX_c$

$R_c$ is the calculated value from the measurement:  
$Z = \sqrt{R_c^2 + X_c^2}$  
$Z^2 = R_c^2 + X_c^2 \quad \text{(Equation 1)}$  
$\tan \theta = \frac{X_c}{R_c}$  
$X_c = \tan \theta \cdot R_c \quad \text{(Equation 2)}$

Applying Equation 2 in Equation 1:  
$Z^2 = R_c^2 + (\tan \theta \cdot R_c)^2$  
$Z^2 = R_c^2 \cdot (1 + \tan^2 \theta)$  
$Z = R_c \cdot \sqrt{1 + \tan^2 \theta}$

Solving for $R_c$:  
$R_c = \frac{Z}{\sqrt{1 + \tan^2 \theta}}$

Now solving for $X_c$:  
$X_c = \sqrt{Z^2 - R_c^2}$

Similarly, the equation can also be applied to calculate inductive reactance $X_L$.

---

### Additional Calculations
Capacitance:  
$C = \frac{1}{2\pi f X_c}$

Capacitor's ESR:  
$\text{ESR} = R_c - R$

Dissipation Factor:  
$D = \tan\left(\frac{\text{ESR}}{X_c}\right)$