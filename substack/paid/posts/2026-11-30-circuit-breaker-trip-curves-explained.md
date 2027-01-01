# Circuit Breaker Trip Curves Explained | A, B, C, D Comparison

*By www.JoshTheSparky.com | Sparkys Journal | [November 30th, 2026] #electrical*

Published: 2026-11-30 14:03 UTC  
Source: https://joshthesparky.substack.com/p/circuit-breaker-trip-curves-explained  
Type: newsletter  
Audience: subscribers (limited on Substack)
Cover image: ![](../images/e9a495e50af45058.png)

---
Today I went deeper on breaker trip curves. After looking at B, C, and D, I explored the inverse-time idea that sits under almost every thermal-magnetic breaker, checked into A-curve devices, and clarified how GFCIs fit (or don’t fit) into the picture.

---

### What Is a Trip Curve?

A trip curve (also called a time-current curve or TCC) is a graph that shows how long a circuit breaker takes to trip at different levels of overcurrent.

- The horizontal axis shows current, usually as a multiple of the breaker’s rated current (In).
- The vertical axis shows time, from hours down to milliseconds (often on a logarithmic scale).

The curve has two main regions:

1. Thermal (overload) region — the upper, sloping part. This is the inverse-time portion. A small overload takes longer to trip; a larger overload trips faster.
2. Magnetic (instantaneous) region — the lower, nearly vertical part. Once current reaches the breaker’s instantaneous threshold, it trips in a fraction of a second with almost no intentional delay.

The letter on the breaker (A, B, C, D, Z, etc.) mainly defines the magnetic/instantaneous trip range. The thermal behavior is similar across most of these curves.

In short: the amp rating tells you how much current the breaker can carry continuously. The trip curve tells you how quickly it will open when the current goes significantly higher.

[Get 60 day free trial](https://joshthesparky.substack.com/subscribe?)

---

### Inverse-Time Curves — The Foundation

Most common circuit breakers are inverse-time devices.

The National Electrical Code defines inverse time as a purposely introduced delay in the tripping action that decreases as the magnitude of the current increases. In plain language:

- A modest overload (say 1.3–1.5 × rated current) may take minutes or even up to an hour to trip.
- A heavier overload trips in seconds.
- A true short-circuit current trips in a fraction of a second (milliseconds).

This behavior comes from the two main elements inside a typical thermal-magnetic breaker:

1. Thermal (bimetal) element — responds to heat. Higher current = faster heating = shorter trip time. This is the classic inverse-time region on the upper part of a time-current curve.
2. Magnetic (solenoid) element — responds to the magnetic field of high current. Once the current exceeds the instantaneous threshold, it trips with essentially no intentional delay.

The thermal portion is what people mean when they say “inverse time.” The magnetic portion is the near-vertical “instantaneous” band that the curve letter (A/B/C/D/Z etc.) defines.

This Substack is reader-supported. To receive new posts and support my work, consider becoming a free or paid subscriber.

---

### Adding the A Curve

While B, C, and D dominate everyday conversation, A-curve breakers exist for highly sensitive applications.

- A Curve — roughly 2–3 × In  
  Instantaneous magnetic trip band is very low.  
  Example: A 20 A A-curve breaker would typically enter the instantaneous region somewhere around 40–60 A.

A-curve (and the closely related Z-curve, also often listed at 2–3 × In) is intended for:

- Sensitive electronic and semiconductor equipment
- Circuits where even modest fault currents need rapid clearing
- Longer cable runs where available fault current may be limited and you still need fast magnetic response

They are far less common in general residential or commercial work than B/C/D because most everyday loads produce enough inrush to risk nuisance tripping on an A-curve device.

Start writing today. Use the button below to create a Substack of your own

[Start a Substack](https://substack.com/refer/joshthesparky?utm_source=substack&utm_context=post&utm_content=226333544&utm_campaign=writer_referral_button)

[Refer a friend](https://joshthesparky.substack.com/leaderboard?&utm_source=post)

---

### Quick Comparison (Approximate Instantaneous Ranges)

![](../images/13a7c8b7192b3a87.png)

(Exact bands can vary slightly by manufacturer and standard; always check the published time-current curve.)

[Share](https://joshthesparky.substack.com/p/circuit-breaker-trip-curves-explained?utm_source=substack&utm_medium=email&utm_content=share&action=share)

---

### GFCI Context — Different Job Entirely

A common point of confusion is mixing up trip curves with ground-fault protection.

- Trip curve (A/B/C/D etc.) = overcurrent protection (overload + short-circuit). It looks at the magnitude of current flowing through the breaker.
- GFCI (Ground-Fault Circuit Interrupter) = residual-current / imbalance protection. It compares current leaving on the hot to current returning on the neutral. If they differ by more than a few milliamps (typically 4–6 mA for Class A personnel protection under UL 943), it trips — even if the actual current is far below the breaker’s amp rating.

A standard breaker with a B, C, or D curve will not protect a person from shock on a ground fault. The current through the person is often only tens of milliamps — nowhere near enough to heat the bimetal or operate the magnetic trip.

GFCI breakers (or combination AFCI/GFCI devices) still contain a normal thermal-magnetic trip unit that follows a trip curve, plus the separate ground-fault sensing circuit. The curve letter still matters for inrush and short-circuit performance; the GFCI function is an independent layer of protection.

[Leave a comment](https://joshthesparky.substack.com/p/circuit-breaker-trip-curves-explained/comments)

---

### What I Took Away Today

- Inverse-time behavior is the thermal “brain” that lets breakers ignore short, harmless overloads while still protecting conductors from sustained overload.
- The curve letter mainly sets the magnetic instantaneous threshold.
- A-curve is the most sensitive end of the spectrum — useful when you need fast response at lower fault currents, but easy to nuisance-trip.
- GFCI is not a trip-curve feature; it is a completely different sensing method that protects people from ground faults that would never open a normal breaker.

The amp rating still tells me the continuous current the circuit is designed around. The trip curve tells me how the breaker behaves when current climbs well above that rating. And if people protection is required, I still need the GFCI function on top of whatever curve I choose.

Understanding all three pieces — inverse-time thermal response, magnetic curve letter, and residual-current GFCI — gives a much clearer picture of what a modern protective device is actually doing.

[Get 60 day free trial](https://joshthesparky.substack.com/subscribe?)

— Josh the Sparky  
 @JoshTheSparky4 (YouTube, TikTok, Instagram)  
 @JoshTheSparky (X / Mastodon / Substack / Bluesky)  
 [www.joshthesparky.com](http://www.joshthesparky.com/) | [www.joshthesparky.net](http://www.joshthesparky.net/)

![](../images/307b05f83d60b5cb.png)

Get more from Josh The Sparky in the Substack app

Available for iOS and Android

[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=author-post-insert&utm_source=joshthesparky)
