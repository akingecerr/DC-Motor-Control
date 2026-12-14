# From armature voltage to angular speed

A standard linear motor model uses armature voltage $v$, current $i$, shaft speed $\omega$ and opposing load torque $\tau_L$.

$$
L\frac{di}{dt}=v-Ri-K_e\omega
$$

$$
J\frac{d\omega}{dt}=K_t i-b\omega-\tau_L
$$

Here $R$ and $L$ are armature resistance and inductance. $J$ is inertia, $b$ is viscous friction, and $K_e$ and $K_t$ are the back-EMF and torque constants. With zero load torque and zero initial state, the voltage-to-speed transfer function is

$$
\frac{\Omega(s)}{V(s)}=\frac{K_t}{(Ls+R)(Js+b)+K_eK_t}.
$$

## Proposed model checks

1. Compare the steady-state response to a voltage step with the DC gain from the transfer function.
2. For a finite pulse, record both amplitude and duration. Check convergence as the integration step near each edge decreases.
3. Add the load dynamics separately and compare motor speed with load speed.
4. When evaluating a feedback controller, report tracking error and actuator effort alongside settling time.

This derivation uses symbolic parameters. No identified motor constants, closed-loop performance or hardware measurements are claimed.
