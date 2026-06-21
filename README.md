# Retro Snake Mobile

A modern, mobile-responsive take on the classic Retro Snake game. This project features high-performance HTML5 Canvas rendering, a sleek neon aesthetic, smooth animations, and optimized dual-input mechanics for both mobile touch displays and desktop browsers.

Built as part of the specialized web development curriculum at [Panaversity](https://www.panaversity.org).

---

## 🚀 Features

* **Mobile-First Design:** Features a dedicated, ergonomic touch D-pad layout crafted for effortless thumb control on mobile devices.
* **Fluid Responsive Layout:** Dynamic `canvas` aspect-ratio scaling maintains grid proportions and layout structure across all screen sizes.
* **Dual-Input Mechanics:** Fully supports cross-platform gameplay:
    * **Mobile:** Touch-bound virtual D-pad controls with input defaults prevention for zero screen-drift.
    * **Desktop:** Traditional `Arrow Keys` or classic `WASD` layouts.
* **Sleek Cyberpunk Visuals:** Uses a dark, battery-saving backdrop with glow effects on food targets and dynamic color shifts for the snake's head and tail.
* **Directional Input Buffer:** Prevents instant self-collision by validating upcoming turns against the current real-time structural path.

---

## 🕹️ How to Play

### Objectives
1. Steer the snake toward the **red glowing targets** to eat them and grow.
2. Every item consumed adds **+10 points** to your total score.
3. The snake wraps safely through screen boundaries to emerge on the opposing edge.
4. **Game Over** triggers immediately if the snake's head collides with any part of its own trailing body.

### Controls

| Action | Desktop Key | Mobile Control |
| :--- | :--- | :--- |
| **Start / Restart** | `Enter` / Click Button | Tap "Start Game" Button |
| **Move Up** | `ArrowUp` / `W` | Virtual Up Arrow |
| **Move Down**| `ArrowDown` / `S` | Virtual Down Arrow |
| **Move Left**| `ArrowLeft` / `A` | Virtual Left Arrow |
| **Move Right**| `ArrowRight` / `D` | Virtual Right Arrow |

---

## 🛠️ Technology Stack

* **HTML5:** Structure and Semantic Document Layout.
* **CSS3:** Native variable management (`--primary-color`), CSS Grid layouts, and responsive media adjustments.
* **JavaScript (ES6+):** Complete procedural engine handling `setInterval` game loops, relative coordinate mechanics, object-based element caching, and cross-platform event listeners.

---

## 📦 Getting Started

Because this game relies on vanilla client-side web languages, it requires no compiling or dependencies.

1. Clone or download the project file (`snake.html`).
2. Run the game by double-clicking the file to launch it inside any browser:
   ```bash
   # Open directly via terminal if preferred
   open snake.html