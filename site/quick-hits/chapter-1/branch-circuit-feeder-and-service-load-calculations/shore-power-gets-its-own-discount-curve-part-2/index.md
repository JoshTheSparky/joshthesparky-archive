# Josh The Sparky - Shore Power Gets Its Own Discount Curve part 2

Source: https://www.joshthesparky.com/quick-hits/chapter-1/branch-circuit-feeder-and-service-load-calculations/shore-power-gets-its-own-discount-curve-part-2  
Saved: December 31, 2026

---

# Quick Hits

# ⚡ NEC Article 120 — Load Calcs Won't Kill You

## ⛵ Episode 43 — Marinas: Shore Power Gets Its Own Discount Curve

Article: 120 — Load Calculations  
Part: Part VII — Marinas, Boatyards, Floating Buildings & Docking Facilities  
Section: 120.120  
Format: Quick Hit

### 🎯 What You'll Learn

Marinas, boatyards, floating buildings, and docking facilities have a special load-calculation rule for shore-power receptacles.

Section 120.120 provides a dedicated demand-factor table for receptacles supplying power to boats.

The more shore-power receptacles a facility has, the lower the percentage of the calculated receptacle load that must be included.

## 📖 The Quick Hit

### ⛵ 120.120 — Shore Power Receptacles

General lighting and other loads at marinas, boatyards, floating buildings, and docking facilities continue to be calculated using the applicable Part III methods.

But receptacles that provide shore power to boats get their own special treatment.

Instead of simply adding the full calculated load of every shore-power receptacle, Table 120.120 provides demand factors based on the number of receptacles.

### ⚠️ Important Neutral-Load Rule

There's an important limitation:

If Table 120.120 is used, you cannot also apply the neutral-load reduction permitted by 120.61(B).

In other words:

Table 120.120 demand factor

⬇️

Don't stack 120.61(B) neutral reduction on top of it.

That's an important detail to catch when working through the calculation.

## 📊 Table 120.120 — Shore Power Demand Factors

The table follows the familiar diversity pattern we've seen throughout Article 120.

### 🔌 1–4 Receptacles

➡️ 100%

The first tier receives no demand reduction.

### 🔌 9–14 Receptacles

➡️ 80%

The percentage drops as the number of shore-power receptacles increases.

### 🔌 15–30 Receptacles

➡️ 70%

This is the range that applies to the example in today's review question.

### 🔌 41–50 Receptacles

➡️ 50%

At this point, only half of the calculated receptacle load is included.

### 🔌 71 or More Receptacles

➡️ 30%

The demand factor reaches a much lower percentage for larger facilities.

## 📉 Why Does the Demand Factor Drop?

The idea is diversity.

A marina might have dozens of slips, but that doesn't necessarily mean every boat will simultaneously be connected and drawing its maximum calculated shore-power load.

So as the number of receptacles increases:

More receptacles

⬇️

More diversity

⬇️

Lower percentage of calculated load

This same basic concept appears repeatedly throughout Article 120.

## 📝 The Three Important Notes

Table 120.120 also includes several details that can change what gets counted.

### 1️⃣ Multiple Shore-Power Receptacles at One Slip

If a single slip has two shore-power receptacles with different voltage or ampere ratings:

➡️ Only the receptacle with the greater kW demand is included.

You don't simply add both receptacles together.

The larger kW demand controls.

### 2️⃣ Individual kWh Submeters

If the shore-power pedestal at each slip has an individual kWh submeter:

➡️ Multiply the final demand amperes by 0.9.

So after determining the applicable demand, the submeter provision provides another adjustment.

### 3️⃣ Boat Hoist + Shore Power

What happens when the same circuit supplies both:

⚓ A boat hoist

AND

🔌 Shore power?

Only the load with the greater kW demand is included.

Again, the Code isn't telling you to simply stack both loads together for this particular calculation.

## 🧮 Quick Example

Suppose a marina has:

20 shore-power receptacles

Looking at Table 120.120:

20 falls within the:

15–30 receptacle range

That gives us:

➡️ 70% demand factor

So if the calculated shore-power receptacle load before the demand factor were:

100 kVA

the table would result in:

100 kVA × 70% = 70 kVA

The key is identifying the correct receptacle-count range before applying the percentage.

## 🧠 Exam Takeaway

When you see 120.120, think:

⛵ Marinas / boatyards / floating buildings / docking facilities

🔌 Shore-power receptacles

📊 Table 120.120

📉 More receptacles = lower demand factor

⚠️ Don't also apply 120.61(B) neutral reduction

And remember these special notes:

Multiple receptacles at one slip → use the greater kW demand

Individual kWh submeter → final demand amps × 0.9

Boat hoist + shore power → use the greater kW demand

## 🎯 Test Yourself

Per Table 120.120, what demand factor applies to a marina with 20 shore-power receptacles?

A) 100%

B) 90%

C) 70%

D) 60%

### ✅ Answer

C) 70%

20 shore-power receptacles falls within the 15–30 receptacle range of Table 120.120.

Therefore:

➡️ 70% demand factor

## 📚 Keep Exploring

Continue the Article 120 Quick Hits:  
🌐 [www.JoshTheSparky.com/quick-hits](../../../index.md)

Test yourself with Brain Busters:  
🧠 [www.JoshTheSparky.com/brain-busters](../../../../brain-busters/index.md)

Answer the Question of the Week:  
❓ [www.JoshTheSparky.com/question-of-the-week](../../../../question-of-the-week/index.md)

Read Sparky's Journal:  
📓 [www.JoshTheSparky.com/sparkys-journal](../../../../sparkys-journal/index.md)

Catch the latest Sparky Weekly:  
📰 [www.JoshTheSparky.com/sparky-weekly](../../../../sparky-weekly/index.md)

View Sources & References:  
📚 [www.JoshTheSparky.com/Sources](http://www.joshthesparky.com/Sources)

## 🔎 NEC References

Primary: Article 120, 120.120

Related: Table 120.120 — Shore-Power Receptacle Demand Factors

Related: 120.61(B) — Neutral Load Reduction

## ⚡ Series Progress

Article 120 — Load Calcs Won't Kill You

⛵ Part VII — Marinas, Boatyards, Floating Buildings & Docking Facilities

Episode 41: Hospital Receptacles Get Their Own Discount Table  
Episode 42: Patient Care Circuits Get Their Own Rule Too  
Episode 43: Marinas: Shore Power Gets Its Own Discount Curve

### ➡️ Next Up

Episode 44 — RV Parks: Every Site Gets a Starting Number

We're heading into Part VIII next, where RV parks get their own baseline load and demand-factor rules.

### ⚡ Quick Hit Summary

120.120 = Shore-power receptacles

Table 120.120 = Demand factor based on receptacle count

20 receptacles = 70%

And don't double-dip with 120.61(B).

[BACK TO Branch-Circuit Feeder and Service Load Calculations](../index.md)

[BACK TO QUICK HITS HOME](../../../index.md)

JoshTheSparky is an independent educational resource and is not affiliated with or endorsed by the National Fire Protection Association (NFPA). The National Electrical Code® (NEC®) is a registered trademark of the NFPA. Always consult the current official NEC and your local Authority Having Jurisdiction (AHJ) for enforceable code requirements.

[[ HOME ]](../../../../home/index.md)

[[ ABOUT ]](../../../../home/about/index.md)

[[ RESUME ]](../../../../home/about/resume/index.md)

[[ F.A.Q. ]](../../../../home/about/faq/index.md)

[[ START HERE ]](../../../../sparkytube/index.md)

[[ SPARKY-TUBE ]](../../../../sparkytube/index.md)

[[ SPARKY-TV ]](../../../../sparkytv/index.md)

[[ SPARKY-FM ]](../../../../sparkyfm/index.md)

[[ LIVE ]](../../../../live/index.md)

[[ FEED ]](http://www.joshthesparky.com/feed)

[[ LEARN ]](../../../../sparkytube/index.md)

[[ SOURCES ]](../../../../learn/sources/index.md)

[[ Fitness ]](../../../../learn/fitness/index.md)

[[ Productivity ]](../../../../learn/productivity/index.md)

[[ Tutorials ]](../../../../learn/tutorials/index.md)

[[ Mind Courses ]](../../../../learn/mind-courses/index.md)

[[ Essays ]](../../../../learn/essays/index.md)

[[ Educational Webinars ]](../../../../learn/educational-webinars/index.md)

[[ The Electrician Knowledge Iceberg ]](../../../../learn/the-electrician-knowledge-iceberg/index.md)

[[ Sparky Tunes ]](../../../../community/sparky-tunes/index.md)

[[ Quick Hits ]](../../../index.md)

[[ Chapter 1 ]](../../index.md) 

[[ Chapter 2 ]](../../../chapter-2/index.md) 

[[ Chapter 3 ]](../../../chapter-3/index.md)

[[ Chapter 4 ]](../../../chapter-4/index.md)

[[ Chapter 5 ]](../../../chapter-5/index.md)

[[ Chapter 6 ]](../../../chapter-6/index.md)

[[ Chapter 7 ]](../../../chapter-7/index.md)

[[ Chapter 8 ]](../../../chapter-8/index.md)

[[ Chapter 9](../../../chapter-9/index.md) ]

[[ ANNEXED ]](../../../annexed/index.md)

[[ Brain Busters ]](../../../../brain-busters/index.md) 

[[ Sparky Find It ]](../../../../sparky-find-it/index.md)

[[ Newsletter ]](../../../../newsletter/index.md)

[[ QUESTION OF THE WEEK ]](../../../../question-of-the-week/index.md) 

[[ Sparky Weekly ]](../../../../sparky-weekly/index.md)

[[ Sparky's Journal ]](../../../../sparkys-journal/index.md)

[[ Sparkys Reviews ]](../../../../sparkys-reviews/index.md)

[[ Community ]](../../../../community/index.md)

[[ Supported AI ]](../../../../learn/supported-ai/index.md)

[[ Sparkys Trade News ]](../../../../community/sparkys-trade-news/index.md)

[[ Network ]](../../../../network/index.md)

[[ Sitemap ]](../../../../sitemap/index.md)

[[ Search ]](../../../../search/index.md)

[[ Investment Learning ]](../../../../learn/investment-learning/index.md)

[[ Bible Study ]](../../../../learn/bible-study/index.md)

[[ TIMELINE](http://www.joshthesparky.com/timeline) ]

[[ Shop ]](../../../../shop/index.md)

[[ App ]](../../../../app/index.md)

[[ Jingle Jam ]](../../../../jingle-jam/index.md)

[[ Sparkys Trade News ]](../../../../community/sparkys-trade-news/index.md)

[[ Investing ]](../../../../investing/index.md)

[[ Support ]](../../../../support/index.md)

[[ SparkyRacingTV ]](../../../../sparkyracingtv/index.md)

[[ iRacing ]](../../../../iracing/index.md)

[[ Subscribe ]](../../../../subscribe/index.md)

[[ Contact ]](../../../../contact/index.md)

[[ Policies Index ]](../../../../policies-index/index.md)

[[ Sparky Gaming ]](../../../../community/sparky-gaming/index.md)

[[ Sparky Sports Bar ]](../../../../community/sparky-sports-bar/index.md)

[[ Featured Sparkys ]](../../../../community/featured-sparkys/index.md)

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

2026 - [JoshTheSparky.com](../../../../index.md) | [Business@JoshTheSparky.com](mailto:Business@JoshTheSparky.com)   
Phone Available (4 AM-10 PM) | +1 ( 508-499-8110 )[Proud User of FastTrax System and Electrical Code Academy](https://fasttraxsystem.com)

[Terms of Service](https://www.joshthesparky.com/policies-index/terms-of-service)  | [Privacy Policy](https://www.joshthesparky.com/policies-index/privacy-policy)  | [Network Policy](https://www.joshthesparky.com/policies-index/network-partners-and-advertising-policy) | [Contact](../../../../contact/index.md)

[Youtube.com/@JoshTheSparky4](http://youtube.com/@JoshTheSparky4)[Instagram.com/JoshTheSparky4](http://instagram.com/JoshTheSparky4)[TikTok.com/@JoshTheSparky4](http://tiktok.com/@JoshTheSparky4)[LinkedIn.com/in/JoshTheSparky](http://linkedin.com/JoshTheSparky)[FaceBook.com/JoshTheSparky](http://facebook.com/JoshTheSparky)[X.com/JoshTheSparky](http://x.com/JoshTheSparky)
