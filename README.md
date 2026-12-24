# allodynia-dsp-pipeline
python and c++ storage for main code files
QUENCH: project summary

#Title: Breaking the Allodynic Loop: Real-Time Embedded Closed-Loop Control of KCC2-Mediated Pathological Bistability via a 3-Population Spinal Network Model

#The problem and the idea
Mechanical allodynia is pain triggered by normally harmless touch, and it can persist long after an injury heals. Current treatments are mostly slow, systemic drugs or spinal cord stimulators that deliver fixed, open-loop stimulation. QUENCH asks whether persistent allodynia can be modeled as a stuck, self-sustaining high-activity state in a spinal network, and whether a small embedded controller can detect that state and clear it in real time. The mechanism comes from the literature: loss of the chloride transporter KCC2 weakens inhibition, and microglial activation contributes.

#The model
It's a three-population Wilson-Cowan model with excitatory (E), inhibitory (I) and microglial (M) populations, with time constants of 10, 20 and 500 ms. Inhibition onto E is scaled by (1 − alpha·M), where alpha represents KCC2 damage. Past a tipping point (alpha ≈ 0.296 in Python), the network becomes bistable: both a Calm state (E ≈ 0.01) and a Stuck-On state (E ≈ 0.5) are stable. Equilibria are found with fsolve from many random seeds, and stability is classified from Jacobian eigenvalues. Your hand-verified fixed points check out against the equations.

#The controller
A simulated injury pushes E up. After a settle window, if E is still above 0.25, the controller declares Stuck-On, applies a negative "kick" to the drive P (−8 for 500 ms in the firmware), then releases it. Because the system is bistable, a push that crosses the boundary between the two basins lets the network settle back into Calm on its own. That's why the controller acts only when needed, unlike fixed stimulation.

#The build
Python model and rescue test to validate the equations, find the tipping point and test the rescue across a range of alpha.
C++ firmware on a hardware-in-the-loop rig: a knob sets alpha, a button triggers an injury, LEDs show Stuck-On, and an interrupt on pin 3 gives a second timestamp.
Four firmware versions, each driven by a finding:
- v2 added a settle window, because detection could fire even at alpha = 0.
- v3 added timing instrumentation and sub-stepping, which showed the ODE cost about 410 µs but the average pass was about 45,400 µs.
- v4 fixed the real bottleneck, 14 separate Serial.print calls per line, by sending one buffered Serial.write.
- Monte Carlo sweep of about 156,000 injuries, with parameters varied ±10% around literature values and 5% noise, to test robustness.

#Results (from your final results doc)
- 30 hardware trials: 22 reached Stuck-On and 8 stayed calm, with all 30 matching Python.
- All 22 Stuck-On cases were detected and cleared. 17 of 22 (77%) recovered in under 10 ms, and the other 5 took 13.4 to 13.7 ms because of serial printing.
- Average firmware loop pass: 0.4 ms.
- Monte Carlo: 50% stuck at alpha 0.29, and the rescue kick cleared 98.2 to 100% of stuck cases at 5% noise.
