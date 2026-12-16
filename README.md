# 🔮 Potion Workshop (İksir Atölyesi)

An interactive wizard apothecary web game built with **Matter.js** and **Howler.js**. Step into Granny Witch's magical shop, drag essence bottles from wooden shelves, tilt and pour them into the bubbling cauldron, brew over 20 unique potions (including secret off-book recipes!), bottle your creations, and serve whimsical customers.

🌐 **Live Demo:** [https://sewal11.github.io/potion.workshop/](https://sewal11.github.io/potion.workshop/)

---


## ✨ Key Features

- **Interactive Drag-and-Pour Mechanics:** Pick up essence bottles from the wooden shelves and hold them over the cauldron to tilt and pour colorful liquid streams with splash droplets.
- **Matter.js & Particle Engine:** Real-time canvas rendering for bubbling cauldron liquid, rising colored steam clouds, and liquid stream physics.
- **Howler.js & Web Audio Synthesis:** Dynamic pitch-shifted pouring sounds, magical boiling chimes, bottling pops, and success/failure fanfare.
- **Grimoire & 14+ Secret Off-Book Potions:** Brew 8 documented main recipes or experiment with 2–3 essence combinations to discover hidden off-book elixirs.
- **Customer Requests, Score & Reputation System:**
  - **Correct Potion:** Earns **+45 to +55 Score**, **+1 Reputation**, a golden light-beam celebration, and transforms the customer avatar.
  - **Wrong Potion:** Deducts **-25 Score** and **-1 Reputation** with a red warning flash. Reaching `0` Reputation closes the shop.
- **Bilingual Support (EN / TR):** Instant one-click toggle between English and Turkish across the entire UI, recipes, and dialogues.

---

## 🛠️ Technologies Used

- **HTML5 / CSS3** (Custom animations, responsive grid layout, SVG mascot & potion flasks)
- **JavaScript (ES6+)** (Pointer-based drag-and-drop state machine, recipe matching engine)
- **Matter.js (`v0.19.0`)** (Render loop & stage lifecycle)
- **Howler.js (`v2.2.4`) & Web Audio API** (Interactive sound effects)

---

## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/sewal11/potion.workshop.git](https://github.com/sewal11/potion.workshop.git)
