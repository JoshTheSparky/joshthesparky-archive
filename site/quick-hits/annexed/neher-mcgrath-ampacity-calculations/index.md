# Josh The Sparky - Neher–McGrath Ampacity Calculations

Source: https://www.joshthesparky.com/quick-hits/annexed/neher-mcgrath-ampacity-calculations  
Saved: December 31, 2026

---

# Neher–McGrath Ampacity Calculations: The Engineer's Guide to Complex Cable Runs

Welcome back to Sparky's Journal! If you’ve ever run into massive underground duct bank installations, high-density conduit runs, or complex industrial feeds, you know that standard ampacity tables like Table 310.16 don't always give you the full story. Today, we're taking a deep dive into Informative Annex B in the National Electrical Code (NEC)—the engineer's secret tool for ampacity calculations, engineering supervision, and optimizing cable performance under real-world soil and thermal conditions.

## 1. What is Informative Annex B?

In standard daily field work, electricians rely heavily on Table 310.16 to size conductors. However, Informative Annex B provides application information and detailed tables for calculating conductor ampacities under engineering supervision per Section 310.14(A)(1) and Section 310.14(B).

The calculations in Annex B are rooted in the famous Neher–McGrath conductor ampacity formula, originally published in the 1957 AIEE Paper 57-660 by J. H. Neher and M. H. McGrath. This mathematical framework models how heat moves out of a conductor through insulation, conduit, concrete envelopes, and surrounding soil.

## 2. Key Variables & Calculation Breakdown

Annex B goes beyond simple wire gauge and insulation ratings by factoring in environmental physics and thermal heat transfer.

### Understanding Thermal Resistivity (rho)

Thermal resistivity (rho) is the reciprocal of thermal conductivity. It measures how easily heat transfers through a substance via conduction.

### Standard Values by Material

- Concrete: rho = 55
- Damp soil (coastal areas, high water table): rho = 60
- Average soil (90% of USA): rho = 90
- Very dry soil (rocky or sandy): rho = 120
- PVC conduit: rho = 650

Field Note: Soil with a rho higher than 90 traps heat and reduces conductor ampacity below standard table ratings.

- Load Diversity & Load Factor: While standard tables assume a 100% continuous load factor, Annex B allows adjustments if the verified load factor is under 100%, allowing higher ampacities due to thermal rest periods.
- Burial Depth Derating: Standard underground tables assume a maximum burial depth (such as 30 inches to the top duct). If duct banks are buried deeper, an ampacity derating factor of 6% per additional foot (300 mm) of depth applies across all runs.

  - Obstruction Exception: If a run dips deeper solely to clear underground obstructions, no derating is required as long as the deeper portion represents less than 25% of the total run length.
  - Example: Six parallel runs of 500 kcmil Type XHHW copper in a duct bank (Detail 3, $\rho = 90$) rated at 1,638 A at 30 inches deep drops to 1,294 A if buried 6 feet deep.
- Duct Spacing vs. Earth Conditions: Spacing ducts farther apart increases heat dissipation, but two 30-inch deep side-by-side ducts must be spaced nearly 5 feet apart before they behave as independent single ducts. Decreasing depth, lowering soil thermal resistivity, or reducing load factor has a far greater impact on increasing ampacity than horizontal spacing.
- Circuit Transitions: If a circuit transitions between two different ampacity zones, you can apply the higher ampacity beyond the transition point for a distance up to 3 meters (10 ft) or 10% of the circuit length (whichever is less).

## 3. Practical Use Cases

When should an engineering team pull out Annex B instead of sticking to standard NEC tables?

1. Large Underground Duct Banks: Power distribution runs for hospitals, data centers, and manufacturing plants routed through multi-duct concrete envelopes.
2. High Conductor Density in Raceways: Conductor bundles with 10 to 85 current-carrying conductors where load diversity (e.g., 50%) can be mathematically verified using Table B.2(11) and its associated formulas.
3. Favorable Soil Conditions: Installations in coastal or high-water-table areas where earth thermal conductivity is significantly better than average.
4. Medium-Voltage Substation Feeds: High-voltage cable runs where shield circulating currents and shield resistance create additional thermal losses that must be factored into total cable heating.

## 4. Pros and Cons

### Pros

- Optimized Conductor Sizing: Can justify higher ampacities under specific conditions (low load factor or low soil $\rho$), saving substantial money on copper or aluminum parallel runs.
- Accurate Thermal Modeling: Accurately reflects real-world physics for complex underground duct layouts rather than relying on one-size-fits-all conservative assumptions.
- Flexibility for Minor Depth Changes: Gives clear parameters so you don't unnecessarily derate runs that temporarily dip below standard burial depths to clear obstacles.

### Cons (The Big Gotchas!)

- Requires Engineering Supervision: Annex B calculations cannot simply be chosen by an installer on the fly; they require formal engineering review under Section 310.14(A)(1) and (B).
- The Section 110.14(C) Hard Limit: This is the biggest trap in the field. Even if a Neher–McGrath calculation yields a higher conductor ampacity, equipment terminal limits in Section 110.14(C) still apply. For equipment 1000V and under, terminal ampacity connections must remain based on Table 310.16 limits.
- Soil Testing Requirements: To safely take advantage of lower $\rho$ values, precise soil thermal resistivity measurements (per IEEE STD 442) are required. If soil dries out ($\rho \to 120$), unverified higher ampacities can cause thermal overload.

## 5. Sparky's Field Notes & Pro Tips

- Always Check Terminal Temperature Ratings First: Don't size a cable up based on Annex B tables only to find out your breaker lug is only rated for 75°C under Table 310.16 limits.
- Watch the Obstruction Rule: When trenching underground, keeping track of how much of the run is deepened to clear water or gas lines can save you from an unexpected 6% per-foot ampacity penalty.
- Remember IEEE Standards: Annex B references IEEE STD 835 (Power Cable Ampacity Tables) and IEEE STD 442 (Soil Thermal Resistivity Measurements) for deep-dive engineering backing.

← [View Chapter 9 Home](../../chapter-9/index.md)

← [Back To ANNNEXED Home](../index.md)

← [Back To Quick Hits Home](../../index.md)

⚠️ Educational NoticeQuick Hits are educational explanations based on my understanding of the NEC. Always verify requirements in the current adopted NEC, applicable local amendments, manufacturer instructions, and with the AHJ.

JoshTheSparky is an independent educational resource and is not affiliated with or endorsed by the National Fire Protection Association (NFPA). The National Electrical Code® (NEC®) is a registered trademark of the NFPA. Always consult the current official NEC and your local Authority Having Jurisdiction (AHJ) for enforceable code requirements.

[[ HOME ]](../../../home/index.md)

[[ ABOUT ]](../../../home/about/index.md)

[[ RESUME ]](../../../home/about/resume/index.md)

[[ F.A.Q. ]](../../../home/about/faq/index.md)

[[ START HERE ]](../../../sparkytube/index.md)

[[ SPARKY-TUBE ]](../../../sparkytube/index.md)

[[ SPARKY-TV ]](../../../sparkytv/index.md)

[[ SPARKY-FM ]](../../../sparkyfm/index.md)

[[ LIVE ]](../../../live/index.md)

[[ FEED ]](http://www.joshthesparky.com/feed)

[[ LEARN ]](../../../sparkytube/index.md)

[[ SOURCES ]](../../../learn/sources/index.md)

[[ Fitness ]](../../../learn/fitness/index.md)

[[ Productivity ]](../../../learn/productivity/index.md)

[[ Tutorials ]](../../../learn/tutorials/index.md)

[[ Mind Courses ]](../../../learn/mind-courses/index.md)

[[ Essays ]](../../../learn/essays/index.md)

[[ Educational Webinars ]](../../../learn/educational-webinars/index.md)

[[ The Electrician Knowledge Iceberg ]](../../../learn/the-electrician-knowledge-iceberg/index.md)

[[ Sparky Tunes ]](../../../community/sparky-tunes/index.md)

[[ Quick Hits ]](../../index.md)

[[ Chapter 1 ]](../../chapter-1/index.md) 

[[ Chapter 2 ]](../../chapter-2/index.md) 

[[ Chapter 3 ]](../../chapter-3/index.md)

[[ Chapter 4 ]](../../chapter-4/index.md)

[[ Chapter 5 ]](../../chapter-5/index.md)

[[ Chapter 6 ]](../../chapter-6/index.md)

[[ Chapter 7 ]](../../chapter-7/index.md)

[[ Chapter 8 ]](../../chapter-8/index.md)

[[ Chapter 9](../../chapter-9/index.md) ]

[[ ANNEXED ]](../index.md)

[[ Brain Busters ]](../../../brain-busters/index.md) 

[[ Sparky Find It ]](../../../sparky-find-it/index.md)

[[ Newsletter ]](../../../newsletter/index.md)

[[ QUESTION OF THE WEEK ]](../../../question-of-the-week/index.md) 

[[ Sparky Weekly ]](../../../sparky-weekly/index.md)

[[ Sparky's Journal ]](../../../sparkys-journal/index.md)

[[ Sparkys Reviews ]](../../../sparkys-reviews/index.md)

[[ Community ]](../../../community/index.md)

[[ Supported AI ]](../../../learn/supported-ai/index.md)

[[ Sparkys Trade News ]](../../../community/sparkys-trade-news/index.md)

[[ Network ]](../../../network/index.md)

[[ Sitemap ]](../../../sitemap/index.md)

[[ Search ]](../../../search/index.md)

[[ Investment Learning ]](../../../learn/investment-learning/index.md)

[[ Bible Study ]](../../../learn/bible-study/index.md)

[[ TIMELINE](http://www.joshthesparky.com/timeline) ]

[[ Shop ]](../../../shop/index.md)

[[ App ]](../../../app/index.md)

[[ Jingle Jam ]](../../../jingle-jam/index.md)

[[ Sparkys Trade News ]](../../../community/sparkys-trade-news/index.md)

[[ Investing ]](../../../investing/index.md)

[[ Support ]](../../../support/index.md)

[[ SparkyRacingTV ]](../../../sparkyracingtv/index.md)

[[ iRacing ]](../../../iracing/index.md)

[[ Subscribe ]](../../../subscribe/index.md)

[[ Contact ]](../../../contact/index.md)

[[ Policies Index ]](../../../policies-index/index.md)

[[ Sparky Gaming ]](../../../community/sparky-gaming/index.md)

[[ Sparky Sports Bar ]](../../../community/sparky-sports-bar/index.md)

[[ Featured Sparkys ]](../../../community/featured-sparkys/index.md)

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

2026 - [JoshTheSparky.com](../../../index.md) | [Business@JoshTheSparky.com](mailto:Business@JoshTheSparky.com)   
Phone Available (4 AM-10 PM) | +1 ( 508-499-8110 )[Proud User of FastTrax System and Electrical Code Academy](https://fasttraxsystem.com)

[Terms of Service](https://www.joshthesparky.com/policies-index/terms-of-service)  | [Privacy Policy](https://www.joshthesparky.com/policies-index/privacy-policy)  | [Network Policy](https://www.joshthesparky.com/policies-index/network-partners-and-advertising-policy) | [Contact](../../../contact/index.md)

[Youtube.com/@JoshTheSparky4](http://youtube.com/@JoshTheSparky4)[Instagram.com/JoshTheSparky4](http://instagram.com/JoshTheSparky4)[TikTok.com/@JoshTheSparky4](http://tiktok.com/@JoshTheSparky4)[LinkedIn.com/in/JoshTheSparky](http://linkedin.com/JoshTheSparky)[FaceBook.com/JoshTheSparky](http://facebook.com/JoshTheSparky)[X.com/JoshTheSparky](http://x.com/JoshTheSparky)
