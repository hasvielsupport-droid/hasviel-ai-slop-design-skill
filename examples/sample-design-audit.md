# Sample Design Audit (Fictional Example)

> **Fictional example.** "Northwind Pantry", its pages, values, and findings below are invented to demonstrate the output format of this skill. They are not measurements of any real website.

## Design quality audit — Northwind Pantry landing page (fictional)

**Overall impression:** The page is friendly and complete, but every section uses the same centred layout, the same purple-to-blue gradient, and the same pill-shaped cards, so nothing stands out and the main action is easy to miss. Most fixes are token-level changes; no redesign is needed.

### Critical

- **Primary action is indistinguishable** — hero, pricing, and footer each show a filled gradient button of identical size, so the eye cannot tell which action matters. Fix: keep one filled primary button in the hero ("See this week's menu"); make pricing and footer actions outlined secondary buttons.
- **Muted text fails contrast on tinted cards** — feature descriptions render light grey text on a pale lavender card, visibly washed out. Fix: darken the description colour until it reaches at least 4.5:1 against the card background, and re-check the same pairing in the footer.

### Important

- **Spacing has no scale** — section padding alternates between values that follow no pattern, and card gaps differ per row. Fix: adopt an 8-point scale (8, 16, 24, 32, 48, 64) and snap existing values to the nearest step.
- **Generic headline** — "Elevate your culinary journey with seamless solutions" could describe any food product. Fix: name the offer, for example "Weekly meal kits from local farms, delivered Thursdays".
- **Emoji used as feature icons** — delivery, freshness, and pricing features use emoji that render at different sizes and styles per platform. Fix: replace with one line-icon set at a consistent size and stroke.
- **Gradient and radius overuse** — every card, badge, and image uses the same gradient border and maximum corner radius, flattening hierarchy. Fix: reserve the gradient for the hero and primary button; use one radius token for cards and a smaller one for badges.

### Polish

- **Paragraphs run full width on desktop** — the story section stretches past a comfortable reading length. Fix: cap paragraph width near 65 characters.
- **Inline styles repeat the same values** — the same card padding and heading size are typed inline in nine places. Fix: promote both to shared classes so future tweaks happen once.
- **Bold is decorative** — random words are bolded in body copy without changing meaning. Fix: keep bold for prices, dates, and the one phrase each paragraph exists to deliver.

### What already works

- Photography is consistent in light and cropping, and gives the page a real identity worth keeping.
- The pricing table itself is clear: plan names, prices, and inclusions align cleanly.
- Mobile stacking order is sensible; the primary action stays reachable without scrolling past the full page.

---

Produced with the format defined in [`../SKILL.md`](../SKILL.md). Again, this example is fictional.
