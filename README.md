This repository contains a series of circuit simulations performed in LTspice, ranging from power electronics to basic RC transient analysis.

1. Half-Wave Rectifier with Capacitive Filter
   This simulation demonstrates the conversion of a high-voltage AC signal into a smoothed DC output.

   Circuit Schematic & Waveform
   Key Components:
   Input: $220V_{RMS}$ ($311V_{peak}$) at $50Hz$.
   Transformer: $8100\mu H$ primary to $100\mu H$ secondary (approx. 9:1 step-down).
   Filtering: $1000\mu F$ capacitor ($C1$) and $100\Omega$ load ($R1$).

   Observations:
   The output voltage ($V_{out}$) stabilizes around $30V$.
   The green trace in the simulation shows the characteristic "sawtooth" ripple as the capacitor charges during the diode's conduction phase and discharges through the load.


 2. RC Low-Pass Filter Transient Response
      This simulation explores how a resistor-capacitor (RC) network responds to a square wave (pulse) input.

      Circuit Schematic & Waveform
      Key Components:
      Input (V1): Pulse signal ($0V$ to $5V$) with a $10ms$ pulse width and $20ms$ period.
      Network: $1k\Omega$ resistor ($R1$) and $1\mu F$ capacitor ($C1$).
      Time Constant ($\tau$): Calculated as $\tau = R \times C = 1k\Omega \times 1\mu F = 1ms$.

      Observations:
      V(vin) (Green): Represents the sharp transitions of the input pulse.
      V(vout) (Blue): Shows the exponential charging and discharging curves.
      Because the pulse width ($10ms$) is much longer than the time constant ($1ms$), the capacitor has ample time to reach the full $5V$ steady state before the next transition.
