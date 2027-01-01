# The Poetry of Phasors (AC Theory)

*By www.JoshTheSparky.com | Sparkys Journal | [November 20th, 2026]*

Published: 2026-11-21 14:03 UTC  
Source: https://joshthesparky.substack.com/p/the-poetry-of-phasors-ac-theory  
Type: newsletter
Cover image: ![](../images/7e96f514dea565bf.jpg)

---
When you first step onto a jobsite or open an electrical engineering textbook, Alternating Current (AC) theory can feel like a wall of terrifying math. You see complex numbers, imaginary operators like *j*, square roots, and trigonometric functions, and it is easy to wonder why simple DC rules like *V = I × R* suddenly do not seem to apply.

This Substack is reader-supported. To receive new posts and support my work, consider becoming a free or paid subscriber.

The moment everything changes is when you stop looking at the equations as dry calculations and start seeing them as a language. When you zoom in step by step, you realize that AC math is not broken—it is standard right-triangle geometry describing invisible forces in motion. Centuries ago, brilliant minds like Charles Steinmetz, Joseph Fourier, and Leonhard Euler realized that rotating magnetic fields and oscillating currents could be represented as simple vectors on a circle.

In this complete masterclass guide, we are going to trace that exact journey from the ground up: from spinning clock hands to 90° phase shifts, parallel vector currents where 5 A + 5 A = 7.07 A, the Racecar Power Analogy, power factor correction, three-phase systems, and AC Ohm’s Law.

Thanks for reading! This post is public so feel free to share it.

[Share](https://joshthesparky.substack.com/p/the-poetry-of-phasors-ac-theory?utm_source=substack&utm_medium=email&utm_content=share&action=share)

### 1. Waveforms, Frequency, & The Clock Analogy

To understand Alternating Current, we must first contrast it with Direct Current (DC). Direct current flows continuously in one constant direction with steady polarity, much like water flowing through a garden hose from a battery. In contrast, Alternating Current continuously varies in magnitude and periodically reverses its direction of flow over time.

How AC Electricity is Created  
AC electricity is generated through mechanical rotation or electronic inversion:

- The Alternator: Mechanical generators in power plants and automobiles rotate a magnetic field past stationary wire coils. As the positive and negative magnetic poles sweep past the conductors, they induce an alternating voltage that pushes electrons forward and then pulls them back.
- The Inverter: Modern solid-state inverters take steady DC power from solar panels or battery banks and electronically switch current direction back and forth at precise high speeds to create an AC waveform.

The dynamic rhythm of alternating electricity is governed by three fundamental timing metrics:

- Cycle: One complete sequence starting from zero, rising to a positive peak, falling through zero to a negative peak, and returning to zero.
- Frequency (*f*): The number of complete cycles occurring per second, measured in Hertz (Hz). Standard power grids run at 50 Hz or 60 Hz.
- Period (*T*): The time duration in seconds required for a single cycle to evolve (*T* = 1 / *f*).

The Clock Analogy: How Circular Motion Becomes a Sine Wave  
Instead of struggling with abstract wave formulas right away, picture a simple clock face. Imagine a clock hand—a rotating vector known in electrical engineering as a phasor—spinning counter-clockwise around the center at a steady angular velocity (ω).

If you track only the vertical height of the clock hand’s tip and project that height onto a wall as time moves forward, the tip traces out a perfect, smooth sine wave:

- 12:00 (Top, 90°): The clock hand reaches its maximum vertical height → Positive Peak Voltage (*V\_m*).
- 3:00 (Right, 0° / 360°): The hand is completely horizontal → Zero-Crossing as the wave heads downward.
- 6:00 (Bottom, 270°): The hand reaches its lowest vertical point → Negative Peak Voltage.
- 9:00 (Left, 180°): The hand is level again → Zero-Crossing as the wave climbs back up.

Translating this geometry directly into electrical properties reveals the anatomy of the wave:

- Phase Angle (φ) = The exact position or angle on the clock face in degrees or radians.
- Frequency (*f*) = How fast the clock hand spins per second (e.g., 60 rotations per second = 60 Hz).
- Amplitude (*V\_m*) = The physical length of the rotating clock hand.

Instantaneous Voltage vs. Effective RMS Value  
Because the clock hand is in constant motion, the voltage at any exact instant in time *t* is calculated using the instantaneous voltage equation:

v(t) = V\_m × sin(ωt + φ)

Because an AC voltage is constantly rising and falling between positive and negative peaks, standard handheld multimeters display the Root Mean Square (RMS) or effective value. The RMS value represents the exact equivalent DC voltage or current that delivers the same thermal heating power to a resistive load:

- *V\_rms* = *V\_m* / √2 ≈ 0.707 × *V\_m*
- *V\_m* = √2 × *V\_rms* ≈ 1.414 × *V\_rms*

For a standard residential wall outlet rated at 120 V (RMS) and 60 Hz, the actual sine wave reaches a peak voltage of *V\_m* ≈ 170 V, and each single cycle completes in a period of *T* ≈ 16.67 ms.

[Leave a comment](https://joshthesparky.substack.com/p/the-poetry-of-phasors-ac-theory/comments)

[Get 30 day free trial](https://joshthesparky.substack.com/subscribe?coupon=4930aea5&utm_content=225737448)

### 

### 2. Phasors, Phase Shifts, & The 5 A + 5 A = 7.07 A Paradox

A phasor (phase vector) represents an oscillating sinusoidal signal as a complex number (*A ∠ θ*) with magnitude *A* and phase angle *θ*. By shifting analysis from the time domain to the frequency domain, phasors eliminate the need for multi-page calculus differential equations, replacing them with linear vector algebra.

Circuit Component Behaviors & Phase Shifts

- Pure Resistance (*R*): Resistors convert electrical energy directly into heat without storing it. Voltage and current rise and fall in complete synchronization—they are in phase (φ = 0°).
- Inductive Reactance (*X\_L*): Inductors store energy in magnetic fields. Self-induction creates a counter-EMF that opposes rapid changes in current. This causes current to lag behind voltage by 90°.
- Capacitive Reactance (*X\_C*): Capacitors store energy in electrostatic fields. Current flows immediately onto the plates to build up charge before voltage can develop. This causes current to lead voltage by 90°.

Parallel AC Vector Addition: Resolving 5 A + 5 A = 7.07 A  
In DC parallel circuits, branch currents simply add together (5 A + 5 A = 10 A). However, in AC parallel circuits containing both resistive and reactive elements, simple arithmetic fails because the branch currents reach their peak values at different times.

Consider a 100 V (RMS) AC power supply connected across two parallel branches:

- Branch 1 (Resistive): A 20 Ω resistor draws *I\_R* = 5 A in phase with voltage (0°).
- Branch 2 (Inductive): A 20 Ω inductive reactance draws *I\_L* = 5 A lagging voltage by 90°.

Because these two 5 A currents are separated by a 90° phase shift, they form the adjacent and opposite legs of a right triangle in the complex plane. Total line current (*I\_t*) is the hypotenuse:

I\_t = √(I\_R² + I\_L²) = √(25 + 25) = √50 ≈ 7.07 A

The total line current lags the applied source voltage by exactly 45°.

### 3. Demystifying AC Power & The Racecar Analogy

In DC circuits, power is simply voltage times current (*P = V × I*). In AC circuits, because phase shifts push current and voltage out of step, total power splits into three distinct components.

Real (True) Power  
Symbol & Units: *P* in Watts (W) or kW  
Meaning: Actual power converted into useful work (heat, light, motion).  
Formula: *P = V × I × cos(φ) = I²R*

Reactive Power  
Symbol & Units: *Q* in VAR or kVAR  
Meaning: Non-working energy oscillating back and forth between the source and reactive fields (inductors and capacitors).  
Formula: *Q = V × I × sin(φ) = I²X*

Apparent Power  
Symbol & Units: *S* in VA or kVA  
Meaning: Total power supplied by the grid to the circuit.  
Formula: *S = V × I = I²Z*

Power Factor  
Symbol & Units: PF (dimensionless, 0 to 1)  
Meaning: Efficiency ratio of real working power to total apparent power.  
Formula: *PF = P / S = cos(φ)*

The Racecar Power Analogy 🏎️  
While old textbooks often use the beer mug analogy, the Racecar Analogy gives a clearer mechanical picture:

- Real Power (*P*, Watts) = Forward tire traction (actual useful work driving the car down the track).
- Reactive Power (*Q*, VARs) = Drivetrain inertia & suspension bounce (necessary energy that doesn’t directly propel the car forward).
- Apparent Power (*S*, VA) = Total engine output capacity required to deliver both forward motion and overcome internal mechanical losses.

  [Refer a friend](https://joshthesparky.substack.com/leaderboard?&utm_source=post)

### 4. The Power Triangle, PF Correction, & 3-Phase Systems

Real power (*P*) and reactive power (*Q*) exist 90° apart and form a geometric Power Triangle:

- Base: Real Power (*P*)
- Opposite side: Reactive Power (*Q*)
- Hypotenuse: Apparent Power (*S*)

S = √(P² + Q²)  PF = cos(φ) = P / S

Industrial Power Factor Correction  
Inductive loads (motors, transformers) draw lagging reactive current, increasing line current, I²R losses, and utility penalties. Capacitor banks installed in parallel supply leading reactive current that cancels the lagging VARs, raising power factor toward unity and reducing total line current without reducing real power delivered to the load.

Start writing today. Use the button below to create a Substack of your own

[Start a Substack](https://substack.com/refer/joshthesparky?utm_source=substack&utm_context=post&utm_content=225737448&utm_campaign=writer_referral_button)

The Power of Three-Phase Systems  
Three-phase systems use three voltage waveforms shifted 120° apart. Advantages include:

1. Constant (non-pulsating) power delivery
2. Natural rotating magnetic field for induction motors
3. Higher conductor efficiency (neutral can often be reduced or eliminated in balanced systems)

Balanced three-phase power formulas:  
P = √3 × V\_L × I\_L × PF  
S = √3 × V\_L × I\_L

### 5. Unifying AC Theory with AC Ohm’s Law

Scalar resistance expands into two-dimensional Impedance (*Z*):

Z = R + jX  |Z| = √(R² + (X\_L − X\_C)²)

AC Ohm’s Law: *V = I × Z* and *I = V / Z*

Key relationships:

- *P = I²R = V I cos(φ)*
- *Q = I²X = V I sin(φ)*
- *S = I²Z = V I*
- *PF = R / Z = cos(φ)*

This elegant framework is the gift of Steinmetz (phasors), Fourier (wave decomposition), and Euler (the beautiful identity that unites circles, complex numbers, and oscillations).

[Get 60 day free trial](https://joshthesparky.substack.com/subscribe?coupon=27b8b89b&utm_content=225737448)

### 6. Sparky’s Community Review Challenges

Try these before peeking at the solutions:

1. Wave Geometry: 120 V RMS at 60 Hz → Find *V\_m* and *T*.
2. Phase Shift: Does an inductive motor load cause current to lead or lag? What corrects it?
3. Parallel Vector: 5 A resistive + 5 A inductive → Find *I\_t* and φ.
4. Power Triangle: 400 kW + 300 kVAR → Find *S* and PF.
5. AC Ohm’s Law: *R* = 12 Ω, *X\_L* = 16 Ω, 120 V → Find |*Z*| and *I*.

   [Give a gift subscription](https://joshthesparky.substack.com/subscribe?&gift=true)

Answer Key

1. *V\_m* ≈ 170 V, *T* ≈ 16.67 ms
2. Current lags; capacitors correct it
3. *I\_t* ≈ 7.07 A at 45° lagging
4. *S* = 500 kVA, PF = 0.80 lagging
5. |*Z*| = 20 Ω, *I* = 6 A

Keep asking questions, keep digging into the “why” behind the wires, and stay sparky!

— Josh The Sparky / www.JoshTheSparky.com  
@joshthesparky X, Bluesky, Substack, Mastodon.  
 @joshthesparky4 on Tiktok, Youtube, Instagram, Threads.

![](../images/95c15d0541492e1d.png)

Get more from Josh The Sparky in the Substack app

Available for iOS and Android

[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=author-post-insert&utm_source=joshthesparky)
