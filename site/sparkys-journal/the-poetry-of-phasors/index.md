# Josh The Sparky - The Poetry of Phasors

Source: https://www.joshthesparky.com/sparkys-journal/the-poetry-of-phasors  
Saved: December 31, 2026

---

# [Sparky's Journal](../../index.md)

📅 November 20th, 2026.

Sparky’s Journal  
The Poetry of Phasors (AC Theory)

When you first step onto a jobsite or open an electrical engineering textbook, Alternating Current (AC) theory can feel like a wall of terrifying math. You see complex numbers, imaginary operators like j, square roots, and trigonometric functions, and it is easy to wonder why simple DC rules like V = I × R suddenly do not seem to apply.

This Substack is reader-supported. To receive new posts and support my work, consider becoming a free or paid subscriber.

The moment everything changes is when you stop looking at the equations as dry calculations and start seeing them as a language. When you zoom in step by step, you realize that AC math is not broken—it is standard right-triangle geometry describing invisible forces in motion. Centuries ago, brilliant minds like Charles Steinmetz, Joseph Fourier, and Leonhard Euler realized that rotating magnetic fields and oscillating currents could be represented as simple vectors on a circle.

In this complete masterclass guide, we are going to trace that exact journey from the ground up: from spinning clock hands to 90° phase shifts, parallel vector currents where 5 A + 5 A = 7.07 A, the Racecar Power Analogy, power factor correction, three-phase systems, and AC Ohm’s Law.

Thanks for reading! This post is public so feel free to share it.

Share'

  

### 1. Waveforms, Frequency, & The Clock Analogy

To understand Alternating Current, we must first contrast it with Direct Current (DC). Direct current flows continuously in one constant direction with steady polarity, much like water flowing through a garden hose from a battery. In contrast, Alternating Current continuously varies in magnitude and periodically reverses its direction of flow over time.

How AC Electricity is Created  
AC electricity is generated through mechanical rotation or electronic inversion:

- The Alternator: Mechanical generators in power plants and automobiles rotate a magnetic field past stationary wire coils. As the positive and negative magnetic poles sweep past the conductors, they induce an alternating voltage that pushes electrons forward and then pulls them back.
- The Inverter: Modern solid-state inverters take steady DC power from solar panels or battery banks and electronically switch current direction back and forth at precise high speeds to create an AC waveform.

The dynamic rhythm of alternating electricity is governed by three fundamental timing metrics:

- Cycle: One complete sequence starting from zero, rising to a positive peak, falling through zero to a negative peak, and returning to zero.
- Frequency (f): The number of complete cycles occurring per second, measured in Hertz (Hz). Standard power grids run at 50 Hz or 60 Hz.
- Period (T): The time duration in seconds required for a single cycle to evolve (T = 1 / f).

The Clock Analogy: How Circular Motion Becomes a Sine Wave  
Instead of struggling with abstract wave formulas right away, picture a simple clock face. Imagine a clock hand—a rotating vector known in electrical engineering as a phasor—spinning counter-clockwise around the center at a steady angular velocity (ω).

If you track only the vertical height of the clock hand’s tip and project that height onto a wall as time moves forward, the tip traces out a perfect, smooth sine wave:

- 12:00 (Top, 90°): The clock hand reaches its maximum vertical height → Positive Peak Voltage (V\_m).
- 3:00 (Right, 0° / 360°): The hand is completely horizontal → Zero-Crossing as the wave heads downward.
- 6:00 (Bottom, 270°): The hand reaches its lowest vertical point → Negative Peak Voltage.
- 9:00 (Left, 180°): The hand is level again → Zero-Crossing as the wave climbs back up.

Translating this geometry directly into electrical properties reveals the anatomy of the wave:

- Phase Angle (φ) = The exact position or angle on the clock face in degrees or radians.
- Frequency (f) = How fast the clock hand spins per second (e.g., 60 rotations per second = 60 Hz).
- Amplitude (V\_m) = The physical length of the rotating clock hand.

Instantaneous Voltage vs. Effective RMS Value  
Because the clock hand is in constant motion, the voltage at any exact instant in time t is calculated using the instantaneous voltage equation:

v(t) = V\_m × sin(ωt + φ)

Because an AC voltage is constantly rising and falling between positive and negative peaks, standard handheld multimeters display the Root Mean Square (RMS) or effective value. The RMS value represents the exact equivalent DC voltage or current that delivers the same thermal heating power to a resistive load:

- V\_rms = V\_m / √2 ≈ 0.707 × V\_m
- V\_m = √2 × V\_rms ≈ 1.414 × V\_rms

For a standard residential wall outlet rated at 120 V (RMS) and 60 Hz, the actual sine wave reaches a peak voltage of V\_m ≈ 170 V, and each single cycle completes in a period of T ≈ 16.67 ms.

Leave a comment

  

### 2. Phasors, Phase Shifts, & The 5 A + 5 A = 7.07 A Paradox

A phasor (phase vector) represents an oscillating sinusoidal signal as a complex number (A ∠ θ) with magnitude A and phase angle θ. By shifting analysis from the time domain to the frequency domain, phasors eliminate the need for multi-page calculus differential equations, replacing them with linear vector algebra.

Circuit Component Behaviors & Phase Shifts

- Pure Resistance (R): Resistors convert electrical energy directly into heat without storing it. Voltage and current rise and fall in complete synchronization—they are in phase (φ = 0°).
- Inductive Reactance (X\_L): Inductors store energy in magnetic fields. Self-induction creates a counter-EMF that opposes rapid changes in current. This causes current to lag behind voltage by 90°.
- Capacitive Reactance (X\_C): Capacitors store energy in electrostatic fields. Current flows immediately onto the plates to build up charge before voltage can develop. This causes current to lead voltage by 90°.

Parallel AC Vector Addition: Resolving 5 A + 5 A = 7.07 A  
In DC parallel circuits, branch currents simply add together (5 A + 5 A = 10 A). However, in AC parallel circuits containing both resistive and reactive elements, simple arithmetic fails because the branch currents reach their peak values at different times.

Consider a 100 V (RMS) AC power supply connected across two parallel branches:

- Branch 1 (Resistive): A 20 Ω resistor draws I\_R = 5 A in phase with voltage (0°).
- Branch 2 (Inductive): A 20 Ω inductive reactance draws I\_L = 5 A lagging voltage by 90°.

Because these two 5 A currents are separated by a 90° phase shift, they form the adjacent and opposite legs of a right triangle in the complex plane. Total line current (I\_t) is the hypotenuse:

I\_t = √(I\_R² + I\_L²) = √(25 + 25) = √50 ≈ 7.07 A

The total line current lags the applied source voltage by exactly 45°.

Message Josh The Sparky

  

### 3. Demystifying AC Power & The Racecar Analogy

In DC circuits, power is simply voltage times current (P = V × I). In AC circuits, because phase shifts push current and voltage out of step, total power splits into three distinct components.

Real (True) Power  
Symbol & Units: P in Watts (W) or kW  
Meaning: Actual power converted into useful work (heat, light, motion).  
Formula: P = V × I × cos(φ) = I²R

Reactive Power  
Symbol & Units: Q in VAR or kVAR  
Meaning: Non-working energy oscillating back and forth between the source and reactive fields (inductors and capacitors).  
Formula: Q = V × I × sin(φ) = I²X

Apparent Power  
Symbol & Units: S in VA or kVA  
Meaning: Total power supplied by the grid to the circuit.  
Formula: S = V × I = I²Z

Power Factor  
Symbol & Units: PF (dimensionless, 0 to 1)  
Meaning: Efficiency ratio of real working power to total apparent power.  
Formula: PF = P / S = cos(φ)

The Racecar Power Analogy 🏎️  
While old textbooks often use the beer mug analogy, the Racecar Analogy gives a clearer mechanical picture:

- Real Power (P, Watts) = Forward tire traction (actual useful work driving the car down the track).
- Reactive Power (Q, VARs) = Drivetrain inertia & suspension bounce (necessary energy that doesn’t directly propel the car forward).
- Apparent Power (S, VA) = Total engine output capacity required to deliver both forward motion and overcome internal mechanical losses.  
  Refer a friend

  

### 4. The Power Triangle, PF Correction, & 3-Phase Systems

Real power (P) and reactive power (Q) exist 90° apart and form a geometric Power Triangle:

- Base: Real Power (P)
- Opposite side: Reactive Power (Q)
- Hypotenuse: Apparent Power (S)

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
S = √3 × V\_L × I\_L'

  

### 5. Unifying AC Theory with AC Ohm’s Law

Scalar resistance expands into two-dimensional Impedance (Z):

Z = R + jX  |Z| = √(R² + (X\_L − X\_C)²)

AC Ohm’s Law: V = I × Z and I = V / Z

Key relationships:

- P = I²R = V I cos(φ)
- Q = I²X = V I sin(φ)
- S = I²Z = V I
- PF = R / Z = cos(φ)

This elegant framework is the gift of Steinmetz (phasors), Fourier (wave decomposition), and Euler (the beautiful identity that unites circles, complex numbers, and oscillations).

[Get 60 day free trial](https://joshthesparky.substack.com/subscribe?coupon=27b8b89b&utm_content=225737448)

  

### 6. Sparky’s Community Review Challenges

Try these before peeking at the solutions:

1. Wave Geometry: 120 V RMS at 60 Hz → Find V\_m and T.
2. Phase Shift: Does an inductive motor load cause current to lead or lag? What corrects it?
3. Parallel Vector: 5 A resistive + 5 A inductive → Find I\_t and φ.
4. Power Triangle: 400 kW + 300 kVAR → Find S and PF.
5. AC Ohm’s Law: R = 12 Ω, X\_L = 16 Ω, 120 V → Find |Z| and I.  
   Give a gift subscription

Answer Key

1. V\_m ≈ 170 V, T ≈ 16.67 ms
2. Current lags; capacitors correct it
3. I\_t ≈ 7.07 A at 45° lagging
4. S = 500 kVA, PF = 0.80 lagging
5. |Z| = 20 Ω, I = 6 A

Keep asking questions, keep digging into the “why” behind the wires, and stay sparky!

[Join Josh The Sparky’s subscriber chat](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

[Available in the Substack app and on web](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

[Join chat](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

— Josh The Sparky / www.JoshTheSparky.com  
@joshthesparky X, Bluesky, Substack, Mastodon.  
 @joshthesparky4 on Tiktok, Youtube, Instagram, Threads.

Get more from Josh The Sparky in the Substack app

Available for iOS and Android

[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=author-post-insert&utm_source=joshthesparky)

View More  
[ [Journal Entries](../index.md) ]  
[ [Weekly Report](../../sparky-weekly/index.md) ]  
[ [Newsletter](../../newsletter/index.md) ]  
[ [Quick Hit Directory ]](../../quick-hits/index.md)[ [Brain Buster Quizzes](../../brain-busters/index.md) ]

JoshTheSparky is an independent educational resource and is not affiliated with or endorsed by the National Fire Protection Association (NFPA). The National Electrical Code® (NEC®) is a registered trademark of the NFPA. Always consult the current official NEC and your local Authority Having Jurisdiction (AHJ) for enforceable code requirements.

[[ HOME ]](../../home/index.md)

[[ ABOUT ]](../../home/about/index.md)

[[ RESUME ]](../../home/about/resume/index.md)

[[ F.A.Q. ]](../../home/about/faq/index.md)

[[ START HERE ]](../../sparkytube/index.md)

[[ SPARKY-TUBE ]](../../sparkytube/index.md)

[[ SPARKY-TV ]](../../sparkytv/index.md)

[[ SPARKY-FM ]](../../sparkyfm/index.md)

[[ LIVE ]](../../live/index.md)

[[ FEED ]](http://www.joshthesparky.com/feed)

[[ LEARN ]](../../sparkytube/index.md)

[[ SOURCES ]](../../learn/sources/index.md)

[[ Fitness ]](../../learn/fitness/index.md)

[[ Productivity ]](../../learn/productivity/index.md)

[[ Tutorials ]](../../learn/tutorials/index.md)

[[ Mind Courses ]](../../learn/mind-courses/index.md)

[[ Essays ]](../../learn/essays/index.md)

[[ Educational Webinars ]](../../learn/educational-webinars/index.md)

[[ The Electrician Knowledge Iceberg ]](../../learn/the-electrician-knowledge-iceberg/index.md)

[[ Sparky Tunes ]](../../community/sparky-tunes/index.md)

[[ Quick Hits ]](../../quick-hits/index.md)

[[ Chapter 1 ]](../../quick-hits/chapter-1/index.md) 

[[ Chapter 2 ]](../../quick-hits/chapter-2/index.md) 

[[ Chapter 3 ]](../../quick-hits/chapter-3/index.md)

[[ Chapter 4 ]](../../quick-hits/chapter-4/index.md)

[[ Chapter 5 ]](../../quick-hits/chapter-5/index.md)

[[ Chapter 6 ]](../../quick-hits/chapter-6/index.md)

[[ Chapter 7 ]](../../quick-hits/chapter-7/index.md)

[[ Chapter 8 ]](../../quick-hits/chapter-8/index.md)

[[ Chapter 9](../../quick-hits/chapter-9/index.md) ]

[[ ANNEXED ]](../../quick-hits/annexed/index.md)

[[ Brain Busters ]](../../brain-busters/index.md) 

[[ Sparky Find It ]](../../sparky-find-it/index.md)

[[ Newsletter ]](../../newsletter/index.md)

[[ QUESTION OF THE WEEK ]](../../question-of-the-week/index.md) 

[[ Sparky Weekly ]](../../sparky-weekly/index.md)

[[ Sparky's Journal ]](../index.md)

[[ Sparkys Reviews ]](../../sparkys-reviews/index.md)

[[ Community ]](../../community/index.md)

[[ Supported AI ]](../../learn/supported-ai/index.md)

[[ Sparkys Trade News ]](../../community/sparkys-trade-news/index.md)

[[ Network ]](../../network/index.md)

[[ Sitemap ]](../../sitemap/index.md)

[[ Search ]](../../search/index.md)

[[ Investment Learning ]](../../learn/investment-learning/index.md)

[[ Bible Study ]](../../learn/bible-study/index.md)

[[ TIMELINE](http://www.joshthesparky.com/timeline) ]

[[ Shop ]](../../shop/index.md)

[[ App ]](../../app/index.md)

[[ Jingle Jam ]](../../jingle-jam/index.md)

[[ Sparkys Trade News ]](../../community/sparkys-trade-news/index.md)

[[ Investing ]](../../investing/index.md)

[[ Support ]](../../support/index.md)

[[ SparkyRacingTV ]](../../sparkyracingtv/index.md)

[[ iRacing ]](../../iracing/index.md)

[[ Subscribe ]](../../subscribe/index.md)

[[ Contact ]](../../contact/index.md)

[[ Policies Index ]](../../policies-index/index.md)

[[ Sparky Gaming ]](../../community/sparky-gaming/index.md)

[[ Sparky Sports Bar ]](../../community/sparky-sports-bar/index.md)

[[ Featured Sparkys ]](../../community/featured-sparkys/index.md)

Direct Routing & Professional Contact InfoTo make sure your message gets to the right place immediately, use our dedicated routing system:

- ⚡ Trade & Code Questions: ask@joshthesparky.com — For National Electrical Code inquiries, calculation questions, and study discussions.
- 🛠️ Content & Feature Nominations: request@joshthesparky.com — For topic suggestions, article ideas, or tool features.
- 💼 Business & Partnerships: business@joshthesparky.com — For trade sponsorships, professional collaborations, and platform inquiries.
- 📞 Direct Phone Availability: +1 (508) 499-8110 (Available every day from 4:00 AM to 10:00 PM ET).

[FAST TRAX](http://necchat.com)[®](https://www.fasttraxsystem.com/aff/107) [COMMUNITY](http://necchat.com).

[NiteNerds™](http://nitenerds.com/blog)

[Proud User of Fast Trax](https://fasttraxsystem.com/aff/107/)[®](https://www.fasttraxsystem.com/aff/107) [System.](https://fasttraxsystem.com/aff/107/)

[FAST TRAX](http://fasttraxtube.com)[®](https://www.fasttraxsystem.com/aff/107) [TUBE](http://fasttraxtube.com).

[TRADEHOG™  AI.](http://tradehog.net)

2026 - [JoshTheSparky.com](../../index.md) | [Business@JoshTheSparky.com](mailto:Business@JoshTheSparky.com)   
Phone Available (4 AM-10 PM) | +1 ( 508-499-8110 )[Proud User of FastTrax System and Electrical Code Academy](https://fasttraxsystem.com)

[Terms of Service](https://www.joshthesparky.com/policies-index/terms-of-service)  | [Privacy Policy](https://www.joshthesparky.com/policies-index/privacy-policy)  | [Network Policy](https://www.joshthesparky.com/policies-index/network-partners-and-advertising-policy) | [Contact](../../contact/index.md)

[Youtube.com/@JoshTheSparky4](http://youtube.com/@JoshTheSparky4)[Instagram.com/JoshTheSparky4](http://instagram.com/JoshTheSparky4)[TikTok.com/@JoshTheSparky4](http://tiktok.com/@JoshTheSparky4)[LinkedIn.com/in/JoshTheSparky](http://linkedin.com/JoshTheSparky)[FaceBook.com/JoshTheSparky](http://facebook.com/JoshTheSparky)[X.com/JoshTheSparky](http://x.com/JoshTheSparky)
