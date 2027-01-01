# Josh The Sparky - sparkys weekly report week 37 november 29th

Source: https://www.joshthesparky.com/sparky-weekly/sparkys-weekly-report-week-37-november-29th  
Saved: December 31, 2026

---

## [SPARKY WEEKLY](../../sparkys-journal/index.md)

# Sparky Weekly #37

By www.JoshTheSparky.com | Sparkys Journal | [November 29th, 2026]

[Josh The Sparky](https://substack.com/@joshthesparky)

Nov 30

Sparky Weekly #37  
Final day of November 2026 edition

Happy Monday, crew! ⚡ Last day of the month is here — finish strong, do great work, and get ready to close the year right. Whether you’re on the tools, in the books at Bay Path, or grinding through modules, this report covers trade/investing news, my study progress (300 questions hit, 5 classes left), the latest Deep NEC Web Browsing dive, expanded journal notes, NEMA updates, Table 310.16 ampacity context, and all the social links from the week. Everything links back to [www.joshthesparky.com](../../index.md) and the network.

This Substack is reader-supported. To receive new posts and support my work, consider becoming a free or paid subscriber.

  

### Trade & Investing News

Data centers and battery energy storage systems (BESS) remain the biggest drivers. BloombergNEF raised its U.S. energy storage forecast 30% through 2036, tied heavily to hyperscaler and data-center demand. On-site and co-located storage is scaling quickly; C&I BESS is showing strong year-over-year growth for the same reason. Utility-scale deployments also remain robust. Construction starts outlooks have been revised higher specifically because of data-center strength. Electricians surveyed in the latest IDEAL State of the Electrical Trade research stay optimistic overall, with the large majority expecting workloads to keep rising over the next five years — driven by data centers, grid modernization, and electrification. Material costs continue to rank as a top pain point for many shops.

Other notes: TE Connectivity completed its acquisition of ABB’s ENTRELEC terminal block business. NECA Code Questions of the Day recently covered SWD/HID breakers for daily fluorescent switching, GFCI requirements for 50 A range receptacles in dwellings, generator neutral-to-frame bonding on non-separately derived systems, and available-fault-current marking after a utility transformer swap. Paul Abernathy / Electrical Code Academy announced a strategic 2027 shift of primary focus toward the NiteNerds permanent architectural and landscape lighting platform while retaining the education foundation.

Bottom line: the infrastructure and storage work is real. Shops comfortable with higher power densities, BESS interconnects, conduit fill, box sizing, and the related voltage-drop math are positioned well.

[Share](https://joshthesparky.substack.com/p/sparky-weekly-37?utm_source=substack&utm_medium=email&utm_content=share&action=share&token=eyJ1c2VyX2lkIjo0NzUyMzE5NTMsInBvc3RfaWQiOjIyNjM2Nzc2MCwiaWF0IjoxNzk2Mzg2ODAzLCJleHAiOjE3OTg5Nzg4MDMsImlzcyI6InB1Yi04MjM2NDQ1Iiwic3ViIjoicG9zdC1yZWFjdGlvbiJ9.HpWXNjeac2bvo8CHSY1Uesx7y5GgoIRAVyRbYmKUNec)

  

### Study Progress

Hit the 300-question mark. Five classes remaining at Bay Path. Current focus is pull boxes, junction boxes, conduit bodies, conduit fill, conductor deflection/sizing, and the related Chapter 3 / Chapter 9 tables and calculations. The Deep NEC Web Browsing series and the NEC question simulator on the site are built around exactly this material so the practice stays practical and code-current.

[Leave a comment](https://joshthesparky.substack.com/p/sparky-weekly-37/comments)

  

### Deep NEC Web Browsing – Episode 13 (Pull & Junction Box Sizing / Deflection of Conductors)

Full episode is live (video + audio + notes). We walked 2026 NEC 314.28 on NFPA Link, plus related sections in 312 and manufacturer data on FS/FD boxes.

Key takeaways from the session:

- 314.28 applies to pull or junction boxes and conduit bodies used with raceways or cables containing insulated conductors 4 AWG and larger.
- Straight pulls (314.28(A)(1)): minimum length of the box or conduit body shall not be less than 8 times the metric designator (trade size) of the largest raceway. Example: three parallel 2-inch RMC runs require a minimum 16-inch dimension in the pull direction (and enough wall length on the entry side for the conduits, locknuts, and bushings). Longer is often better for handling conductors cleanly.
- Angle or U pulls / splices (314.28(A)(2)): distance from each raceway entry to the opposite wall shall not be less than 6 times the trade size of the largest raceway in that row, plus the sum of the diameters of the other raceway entries in the same row on the same wall. Calculate each row separately; the largest required dimension governs. Distance between raceway entries enclosing the same conductor must also be at least 6 times the larger trade size. Illustrations on NFPA Link make the addition of the “other” raceways very clear.
- Smaller listed boxes or conduit bodies (314.28(A)(3)) are permitted under specific conditions when the conductor combinations are less than maximum Chapter 9 Table 1 fill and the product is marked accordingly (including radius requirements from Chapter 9 Table 2 for certain conduit bodies).
- Covers, permanent barriers (each section treated as a separate box), and power distribution blocks (permitted in pull/junction boxes over 100 in³ with listing, installation instructions, wire-bending space per 312.9, no exposed live parts, and through-conductors arranged so terminals stay accessible).
- FS vs FD device boxes: FS = fitting/shallow (standard depth for typical flush switches/receptacles); FD = fitting/deep (extra depth when the device exceeds roughly 1⅝ in or when more wiring space is needed). Heavy-duty cast boxes commonly used in conduit systems for devices, pulls, or splices; suitable for wet locations with gasketed covers. Manufacturer data (Eaton/Crouse-Hinds, etc.) and spec sheets are essential.
- Tied into 312.9 deflection of conductors (wire-bending space at terminals in cabinets, cutout boxes, and meter socket enclosures). Table 312.9(A) for conductors that do not enter or leave opposite the terminal; Table 312.9(B) when they do. “Wall opposite their terminal” means the enclosure wall facing the lug — not a building wall. Removable or lay-in terminals can allow reduced space under the notes. Auxiliary gutters (Article 366) often come into play when extra bending or wiring space is needed.

TradeHog and the community tools were used live for quick recaps and clarification. The full episode, sources, and related Quick Hits live on the site and YouTube.

  

### Table 310.16 Ampacity Context (and 310.15 Correction/Adjustment)

Table 310.16 remains the core ampacity table for insulated conductors (0–2000 V) with not more than three current-carrying conductors in raceway, cable, or earth at 30 °C ambient. Values are unchanged for the common sizes between 2023 and 2026; the 2026 edition added 16 AWG copper and 14 AWG copper-clad aluminum entries to support the reduced minimum conductor sizes in 310.5. Always start with the table, then apply ambient correction under 310.15(B) and adjustment factors under 310.15(C) for more than three current-carrying conductors. Final ampacity is still limited by the termination temperature rating (110.14(C)) and small-conductor rules in 240.4(D). NM cable is limited to the 60 °C column in most cases. Keep the 75 °C column in mind for the majority of terminations, and use the 90 °C column only for derating headroom when the insulation permits it.

  

### NEMA Standards Snapshot

Recent NEMA Standards Action activity continues across wiring devices (WD 6 dimensional specs), enclosures (ANSI/NEMA EN 10250, the successor to NEMA 250), motors (Premium 4 efficiency levels and Design BE inrush updates that also appear in the 2026 NEC), utility cables, switchgear, and “Make It American” product specifications. Enclosure Type ratings (1, 3R, 4X, 12, etc.) remain the practical language for specifying environmental protection. Data-center and high-density power applications keep driving related guidance on grounding/bonding and transformer selection. Stay current via the NEMA site and the Standards Action bulletins.

  

### Latest Sparky’s Journal Entries (expanded)

- What Happens to Underground Electrical During a Major Flood? (Nov 29 | #Code) — Practical look at water intrusion, corrosion, insulation failure, and recovery considerations for underground systems.  
  [joshthesparky.com/sparkys-journal/what-happens-to-underground-electrical-during-a-major-flood](../../sparkys-journal/what-happens-to-underground-electrical-during-a-major-flood/index.md)
- The Importance of Jingle Jam and Special Effect (Nov 28 | #Trade) — Why the adaptive-gaming mission matters and how the marathon supports it.  
  [joshthesparky.com/sparkys-journal/the-importance-of-jingle-jam-and-special-effect](../../sparkys-journal/the-importance-of-jingle-jam-and-special-effect/index.md)
- Learning Electrical Pioneers: Granville Woods (Nov 27 | #History)  
  [joshthesparky.com/sparkys-journal/learning-electrical-pioneers-granville-woods](../../sparkys-journal/learning-electrical-pioneers-granville-woods/index.md)
- Circuit Breaker Trip Curves Explained | A, B, C, D Comparison (Nov 26 | #Code)  
  [joshthesparky.com/sparkys-journal/circuit-breaker-trip-curves-explained-a-b-c-d-comparison](../../sparkys-journal/circuit-breaker-trip-curves-explained-a-b-c-d-comparison/index.md)
- The Forgotten Man in Electricity (Nov 25 | #History)  
  [joshthesparky.com/sparkys-journal/the-forgotten-man-in-electricity](../../sparkys-journal/the-forgotten-man-in-electricity/index.md)
- Where the 2026 NEC Came From (Nov 24 | #Code)  
  [joshthesparky.com/sparkys-journal/where-the-2026-nec-came-from](../../sparkys-journal/where-the-2026-nec-came-from/index.md)
- Knowing Your Code Book Isn’t Optional (Nov 23 | #Code)  
  [joshthesparky.com/sparkys-journal/knowing-your-code-book-isnt-optional](../../sparkys-journal/knowing-your-code-book-isnt-optional/index.md)
- Informative Annexes in the NEC (Nov 21 | #Code)  
  [joshthesparky.com/sparkys-journal/informative-annexes-in-the-nec](../../sparkys-journal/informative-annexes-in-the-nec/index.md)
- The Poetry of Phasors (Nov 20 | #Code)  
  [joshthesparky.com/sparkys-journal/the-poetry-of-phasors](../../sparkys-journal/the-poetry-of-phasors/index.md)

Related still-useful pieces:  
[joshthesparky.com/sparkys-journal/how-to-document-electrical-apprentice-hours](../../sparkys-journal/how-to-document-electrical-apprentice-hours/index.md)[joshthesparky.com/sparkys-journal/codes-compliance-and-the-bigger-system-in-place](../../sparkys-journal/codes-compliance-and-the-bigger-system-in-place/index.md)[joshthesparky.com/sparkys-journal/how-the-nec-really-gets-built-its-not-what-most-people-think](../../sparkys-journal/how-the-nec-really-gets-built-its-not-what-most-people-think/index.md)

  

### Jingle Jam 2026 × SpecialEffect

We’re raising money for SpecialEffect during Yogscast Jingle Jam 2026. SpecialEffect transforms the lives of people with physical disabilities through custom gaming setups, eye-gaze tech, and adaptive controllers.

JTS Network / SparkyTube TV is running a full marathon of archived + new content December 1–14. Catch the live broadcast and schedule at:  
[joshthesparky.com/sparkytube/live](https://www.joshthesparky.com/sparkytube/live)

Support the cause and grab the Jingle Jam Games Collection via Tiltify when it drops. Come hang during the streams.

  

### This Week’s Social Links (organized)

YouTube  
[youtube.com/watch](https://www.youtube.com/watch?v=ZJih1zp9DLc) (Episode 13 – Pull Box Sizing & Conductor Deflection)  
[youtube.com/shorts/1R\_-ixrdoIA](https://www.youtube.com/shorts/1R_-ixrdoIA)[youtube.com/shorts/zxRhRYu3u9k](https://www.youtube.com/shorts/zxRhRYu3u9k)[youtube.com/shorts/mLhTBcWN1rs](https://www.youtube.com/shorts/mLhTBcWN1rs)[youtube.com/shorts/XyXf46z6JHg](https://www.youtube.com/shorts/XyXf46z6JHg)[youtube.com/shorts/vF5SI1k2nk8](https://www.youtube.com/shorts/vF5SI1k2nk8)[youtube.com/shorts/mxIq23ni1f4](https://www.youtube.com/shorts/mxIq23ni1f4)[youtube.com/shorts/YSodiqeSDE4](https://www.youtube.com/shorts/YSodiqeSDE4)[youtube.com/shorts/9xEBl0UrLTY](https://www.youtube.com/shorts/9xEBl0UrLTY)[youtube.com/shorts/qonpuCHSIiw](https://www.youtube.com/shorts/qonpuCHSIiw)[youtube.com/shorts/zH9257zISxI](https://www.youtube.com/shorts/zH9257zISxI)[youtube.com/shorts/jeWsDgDNnJk](https://www.youtube.com/shorts/jeWsDgDNnJk)[youtube.com/shorts/l04YvXtcAr0](https://www.youtube.com/shorts/l04YvXtcAr0)[youtube.com/shorts/ppH0VwdHhM0](https://www.youtube.com/shorts/ppH0VwdHhM0)[youtube.com/shorts/glxxdGnQTCU](https://www.youtube.com/shorts/glxxdGnQTCU)[youtube.com/shorts/5nctIpJVv-0](https://www.youtube.com/shorts/5nctIpJVv-0)[youtube.com/shorts/kD2zAFwbS1E](https://www.youtube.com/shorts/kD2zAFwbS1E)[youtube.com/shorts/rnM2Cubo-HM](https://www.youtube.com/shorts/rnM2Cubo-HM)[youtube.com/shorts/rzfGMPs6DZM](https://www.youtube.com/shorts/rzfGMPs6DZM)[youtube.com/shorts/KpOq9ajngCE](https://www.youtube.com/shorts/KpOq9ajngCE)[youtube.com/shorts/B1CGPjzG3r0](https://www.youtube.com/shorts/B1CGPjzG3r0)[youtube.com/shorts/70kFr1eLucI](https://www.youtube.com/shorts/70kFr1eLucI)[youtube.com/shorts/vuql2J2NpJM](https://www.youtube.com/shorts/vuql2J2NpJM)[youtube.com/shorts/ApiYu9OO2F4](https://www.youtube.com/shorts/ApiYu9OO2F4)[youtube.com/shorts/e9wIXUUrw0k](https://www.youtube.com/shorts/e9wIXUUrw0k)[youtube.com/shorts/xc2klWNiTx4](https://www.youtube.com/shorts/xc2klWNiTx4)[youtube.com/shorts/cY9tZuZzFtg](https://www.youtube.com/shorts/cY9tZuZzFtg)[youtube.com/shorts/OyiwUCPUwXo](https://www.youtube.com/shorts/OyiwUCPUwXo)

Instagram (@joshthesparky4)  
[instagram.com/joshthesparky4/p/DgDSsUGBoTZ](https://www.instagram.com/joshthesparky4/p/DgDSsUGBoTZ/)[instagram.com/joshthesparky4/p/DgD73ZiQq3r](https://www.instagram.com/joshthesparky4/p/DgD73ZiQq3r/)[instagram.com/joshthesparky4/p/DgFORF0K\_dl](https://www.instagram.com/joshthesparky4/p/DgFORF0K_dl/)[instagram.com/joshthesparky4/p/DgFORF-CKQQ](https://www.instagram.com/joshthesparky4/p/DgFORF-CKQQ/)[instagram.com/joshthesparky4/p/DgF3dj1BVIr](https://www.instagram.com/joshthesparky4/p/DgF3dj1BVIr/)[instagram.com/joshthesparky4/p/DgGgp\_2BKLC](https://www.instagram.com/joshthesparky4/p/DgGgp_2BKLC/)[instagram.com/joshthesparky4/p/DgHzD6FhIhJ](https://www.instagram.com/joshthesparky4/p/DgHzD6FhIhJ/)[instagram.com/joshthesparky4/p/DgIcQSjBpXy](https://www.instagram.com/joshthesparky4/p/DgIcQSjBpXy/)[instagram.com/joshthesparky4/p/DgJFdEbhMIn](https://www.instagram.com/joshthesparky4/p/DgJFdEbhMIn/)[instagram.com/joshthesparky4/p/DgKX2sVtjOn](https://www.instagram.com/joshthesparky4/p/DgKX2sVtjOn/)[instagram.com/joshthesparky4/p/DgLBC82lsf0](https://www.instagram.com/joshthesparky4/p/DgLBC82lsf0/)[instagram.com/joshthesparky4/p/DgLqP6tN\_Kt](https://www.instagram.com/joshthesparky4/p/DgLqP6tN_Kt/)[instagram.com/joshthesparky4/p/DgM8qCzChNF](https://www.instagram.com/joshthesparky4/p/DgM8qCzChNF/)[instagram.com/joshthesparky4/p/DgNl2akypi9](https://www.instagram.com/joshthesparky4/p/DgNl2akypi9/)[instagram.com/joshthesparky4/p/DgOPCmNBdT7](https://www.instagram.com/joshthesparky4/p/DgOPCmNBdT7/)[instagram.com/joshthesparky4/p/DgPhcqOoGvn](https://www.instagram.com/joshthesparky4/p/DgPhcqOoGvn/)[instagram.com/joshthesparky4/p/DgQKplpN7YK](https://www.instagram.com/joshthesparky4/p/DgQKplpN7YK/)[instagram.com/joshthesparky4/p/DgQz1rkFX-h](https://www.instagram.com/joshthesparky4/p/DgQz1rkFX-h/)[instagram.com/joshthesparky4/p/DgSGPvNisYu](https://www.instagram.com/joshthesparky4/p/DgSGPvNisYu/)[instagram.com/joshthesparky4/p/DgSvbi\_Rlyf](https://www.instagram.com/joshthesparky4/p/DgSvbi_Rlyf/)[instagram.com/joshthesparky4/p/DgUrC50tc51](https://www.instagram.com/joshthesparky4/p/DgUrC50tc51/)[instagram.com/joshthesparky4/p/DgVURSSuotA](https://www.instagram.com/joshthesparky4/p/DgVURSSuotA/)[instagram.com/joshthesparky4/p/DgV9bWXJdQc](https://www.instagram.com/joshthesparky4/p/DgV9bWXJdQc/)[instagram.com/joshthesparky4/p/DgXP0llHRvn](https://www.instagram.com/joshthesparky4/p/DgXP0llHRvn/)

TikTok (@joshthesparky4)  
[tiktok.com/@joshthesparky4/video/7707446913435503886](https://www.tiktok.com/@joshthesparky4/video/7707446913435503886)[tiktok.com/@joshthesparky4/video/7707458061211929870](https://www.tiktok.com/@joshthesparky4/video/7707458061211929870)[tiktok.com/@joshthesparky4/video/7707429116269579533](https://www.tiktok.com/@joshthesparky4/video/7707429116269579533)[tiktok.com/@joshthesparky4/video/7707773216218959118](https://www.tiktok.com/@joshthesparky4/video/7707773216218959118)[tiktok.com/@joshthesparky4/video/7707440604170521870](https://www.tiktok.com/@joshthesparky4/video/7707440604170521870)[tiktok.com/@joshthesparky4/video/7707448832849710349](https://www.tiktok.com/@joshthesparky4/video/7707448832849710349)[tiktok.com/@joshthesparky4/video/7707459298359512333](https://www.tiktok.com/@joshthesparky4/video/7707459298359512333)[tiktok.com/@joshthesparky4/video/7707773789567716621](https://www.tiktok.com/@joshthesparky4/video/7707773789567716621)[tiktok.com/@joshthesparky4/video/7707441987250670861](https://www.tiktok.com/@joshthesparky4/video/7707441987250670861)[tiktok.com/@joshthesparky4/video/7707450184493468942](https://www.tiktok.com/@joshthesparky4/video/7707450184493468942)[tiktok.com/@joshthesparky4/video/7707774909274918158](https://www.tiktok.com/@joshthesparky4/video/7707774909274918158)[tiktok.com/@joshthesparky4/video/7707443954219846926](https://www.tiktok.com/@joshthesparky4/video/7707443954219846926)[tiktok.com/@joshthesparky4/video/7707775716112207117](https://www.tiktok.com/@joshthesparky4/video/7707775716112207117)[tiktok.com/@joshthesparky4/video/7707765874748345613](https://www.tiktok.com/@joshthesparky4/video/7707765874748345613)[tiktok.com/@joshthesparky4/video/7707767694677822734](https://www.tiktok.com/@joshthesparky4/video/7707767694677822734)[tiktok.com/@joshthesparky4/video/7707776793922505997](https://www.tiktok.com/@joshthesparky4/video/7707776793922505997)[tiktok.com/@joshthesparky4/video/7709599382433205517](https://www.tiktok.com/@joshthesparky4/video/7709599382433205517)[tiktok.com/@joshthesparky4/video/7709603248377793805](https://www.tiktok.com/@joshthesparky4/video/7709603248377793805)[tiktok.com/@joshthesparky4/video/7709603463361056013](https://www.tiktok.com/@joshthesparky4/video/7709603463361056013)[tiktok.com/@joshthesparky4/video/7709605661155347726](https://www.tiktok.com/@joshthesparky4/video/7709605661155347726)[tiktok.com/@joshthesparky4/video/7712768212907199757](https://www.tiktok.com/@joshthesparky4/video/7712768212907199757)[tiktok.com/@joshthesparky4/video/7709601241663360287](https://www.tiktok.com/@joshthesparky4/video/7709601241663360287)[tiktok.com/@joshthesparky4/video/7709604052652379406](https://www.tiktok.com/@joshthesparky4/video/7709604052652379406)[tiktok.com/@joshthesparky4/video/7709606063623965983](https://www.tiktok.com/@joshthesparky4/video/7709606063623965983)[tiktok.com/@joshthesparky4/video/7709602179090255118](https://www.tiktok.com/@joshthesparky4/video/7709602179090255118)[tiktok.com/@joshthesparky4/video/7709604540466711821](https://www.tiktok.com/@joshthesparky4/video/7709604540466711821)[tiktok.com/@joshthesparky4/video/7709606455904603405](https://www.tiktok.com/@joshthesparky4/video/7709606455904603405)[tiktok.com/@joshthesparky4/video/7710030365351546126](https://www.tiktok.com/@joshthesparky4/video/7710030365351546126)[tiktok.com/@joshthesparky4/video/7712152663923707149](https://www.tiktok.com/@joshthesparky4/video/7712152663923707149)[tiktok.com/@joshthesparky4/video/7712145993558396174](https://www.tiktok.com/@joshthesparky4/video/7712145993558396174)[tiktok.com/@joshthesparky4/video/7710032772529802509](https://www.tiktok.com/@joshthesparky4/video/7710032772529802509)

  

### Quick Network Notes

Site reorganization is live at [joshthesparky.com](../../index.md) — mini-game, web player, knowledge hub, and sources database are up. Flag any broken links. Membership promo (early access + supporter study group) is still running if you want to help cover hosting and future educator prep; everything eventually releases free.

That’s the #37 wrap. Hit the books or the job hard, support SpecialEffect through the Jingle Jam marathon starting December 1, and I’ll see you on the live stream or in the next report.

Stay sharp, stay safe, and keep the current flowing the right way.  
— Josh The Sparky

Start writing today. Use the button below to create a Substack of your own

[Start a Substack](https://substack.com/refer/joshthesparky?utm_source=substack&utm_context=post&utm_content=226367760&utm_campaign=writer_referral_button)

[Refer a friend](https://joshthesparky.substack.com/leaderboard?&referrer_token=7uxvbl&utm_source=post)

[joshthesparky.com](../../index.md)[joshthesparky.com/sparkytube/live](https://www.joshthesparky.com/sparkytube/live)— Josh the Sparky  
 @JoshTheSparky4 (YouTube, TikTok, Instagram)  
 @JoshTheSparky (X / Mastodon / Substack / Bluesky)  
 [www.joshthesparky.com](../../index.md) | [www.joshthesparky.net](http://www.joshthesparky.net/)

[Join Josh The Sparky’s subscriber chat](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

[Available in the Substack app and on web](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

[Join Josh The Sparky’s subscriber chat](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

[Available in the Substack app and on web](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed)

  

[View More  
[](https://open.substack.com/pub/joshthesparky/chat?utm_source=chat_embed) [Journal Entries](../../sparkys-journal/index.md) ]  
[ [Weekly Report](../index.md) ]  
[ [Newsletter](../../newsletter/index.md) ]  
[ [Quick Hit Directory ]](../../quick-hits/index.md) [ [Brain Buster Quizzes](../../brain-busters/index.md) ]

Get more from Josh The Sparky in the Substack app

Available for iOS and Android

[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=author-post-insert&utm_source=joshthesparky)

Get more from Josh The Sparky in the Substack app

Available for iOS and Android

[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=author-post-insert&utm_source=joshthesparky)

## EXPLORE FURTHER

- ### [Sparky's Journal Articles](../../sparkys-journal/index.md)

— Dive into NEC code breakdowns, trade notes, and field guides.

- ### [Sparky's Weekly Reports](../index.md)

— Catch up on weekly study updates, progress tracking, and trade insights.

- ### [Monthly Newsletter Archive](../../newsletter/index.md)

— Read current and past monthly issues straight from the source.

- ### [The Electrician's Knowledge Iceberg](https://www.google.com/search?q=https://www.joshthesparky.com/electricians-knowledge-icerberg)

— Explore the deeper layers of electrical theory and trade lore.

- ### [Question of the Week](https://www.fasttraxsystem.com/portal)

— Test your code knowledge with weekly practice challenges.

- ### [JoshTheSparky Portal](../../index.md)

— Head back to the main hub for all free courses, tools, and updates.

Looking for Something else ? Check the JoshTheSparky Search Index [www.joshthesparky.com/search](../../search/index.md)

## Substack & Newsletter Hub

- [JoshTheSparky Substack Homepage](https://www.google.com/search?q=https://joshthesparky.substack.com) — Read, subscribe, and catch early-release issues right in your inbox.
- [Sparky Monthly Newsletter Archive](../../newsletter/index.md) — Browse all published monthly editions directly on the site.
- [October 2026 Issue (#3)](https://www.google.com/search?q=https://www.joshthesparky.com/newsletter/sparky-monthly-newsletter-issue-3%3Fr%3D7uxvbl%26utm_campaign%3Dpost%26utm_medium%3Dweb%26showWelcomeOnShare%3Dtrue) — Read the October edition covering NEC Annexes and trade updates.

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

[[ Sparky Weekly ]](../index.md)

[[ Sparky's Journal ]](../../sparkys-journal/index.md)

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
