# Week 2 Task: Responsive Web Design — Roast & Crumb Cafe

## 1. Project Overview
This project is a responsive website for **Roast & Crumb**, a local specialty coffee roastery and bakery. Built from scratch with semantic HTML5 and CSS3, the page adapts smoothly across smartphones, tablets, and desktop screens while keeping product cards and menu prices legible at every width.

---

## 2. Responsive Techniques Implemented

* **Viewport Configuration:** Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">` so mobile browsers scale content accurately without zooming out.
* **Mobile-First Workflow:** Base CSS rules target small screens (`< 768px`) first using single-column layouts. Media queries progressively enhance the grid structure for tablets and desktops.
* **CSS Grid & Flexbox:**
  * **CSS Grid** controls the Hero section, Signature Roasts product cards, and the two-column Cafe Menu split.
  * **Flexbox** handles the navigation bar, card title/price alignment (`.card-top`), and menu item price alignment (`.menu-list li`).
* **Fluid Media & Relative Sizing:** Images use `max-width: 100%` and `object-fit: cover` to prevent overflow and aspect-ratio distortion. Spacing and typography rely on `rem` and `%` units.

---

## 3. Breakpoint Strategy

| Screen Width | Device Category | Structural & Visual Changes |
| :--- | :--- | :--- |
| **< 768px (Default)** | Mobile Phones | Stacked navbar (brand centered above links). Hero, Signature Roasts, and Cafe Menu render in 1 column (`1fr`). Hero heading is `2rem`. |
| **>= 768px** | Tablets | Navbar switches to a horizontal row (`space-between`). Signature Roasts and Cafe Menu expand to 2 columns (`repeat(2, 1fr)`). Footer splits into left/right blocks. |
| **>= 1024px** | Desktops | Hero shifts to a 50/50 side-by-side layout. Signature Roasts expands to 3 columns (`repeat(3, 1fr)`). Hero heading scales to `2.85rem`. |

---

## 4. Testing & Validation
Tested across multiple viewports using **Chrome DevTools Device Mode**:
* **Mobile (375px - iPhone SE):** Checked that menu item descriptions wrap cleanly without colliding with right-aligned prices.
* **Tablet (768px - iPad Mini):** Verified balanced 2-column grid spacing for coffee cards and menu categories.
* **Desktop (1366px):** Verified centered container alignment (`max-width: 1100px`) and image proportions.

---

## 5. Challenges & Solutions

* **Challenge 1: Menu Prices Wrapping onto New Lines on Narrow Screens**
  * *Issue:* On `360px` screens, long dish descriptions pushed prices onto a separate line or squeezed them.
  * *Solution:* Applied `display: flex; justify-content: space-between; gap: 1rem;` on each list item and added `white-space: nowrap` to `.item-price` so prices remain cleanly aligned on the right.
* **Challenge 2: Uneven Product Image Heights**
  * *Issue:* Different source image dimensions caused uneven card heights in the 3-column desktop grid.
  * *Solution:* Set `height: 210px; width: 100%; object-fit: cover;` on `.bean-card img` so every card maintains uniform height across all screen sizes.