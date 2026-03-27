# Design System Strategy: Fog & Rust

## 1. Overview & Creative North Star
The Creative North Star for this system is **"The Haunted Archive."** 

This is not a "clean" interface; it is a digital manifestation of a decaying psychological landscape. We are moving away from the "app-like" cleanliness of modern RPGs toward something that feels like a redacted military document or a blood-stained ledger found in an abandoned hospital.

To break the "template" look, we utilize **Intentional Asymmetry**. UI elements should not always sit perfectly centered; a 0.5rem (Token 2.5) offset in a container or a slightly misaligned header creates a "glitch in the psyche" effect. We combine the elegance of high-end editorial layouts with the tactile grit of industrial decay.

---

## 2. Colors
Our palette is rooted in the "Decadent Elegance" of rot. We use a high-contrast relationship between Abyssal neutrals and visceral accents.

*   **Primary Background (`surface`):** #131313. Use this for the deepest layers of the world.
*   **Surface Containers:** Use `surface_container_lowest` (#0E0E0E) to `surface_container_highest` (#353534) to create a sense of claustrophobia or relief.
*   **The Tension Accent (`primary_container`):** #8B0000 (Dried Blood Red). This is your heartbeat. Use it sparingly for critical failures, low health, or high-stress narrative beats.
*   **The Moss Accent (`secondary`):** #B7CCB9. Represents the stagnant "Fog." Use for navigation or secondary data that feels ancient but readable.

### The "No-Line" Rule
Prohibit 1px solid borders for sectioning. Modern UI uses lines to organize; we use **Atmospheric Transitions**. To separate a sidebar from a main feed, transition from `surface` to `surface_container_low`. If a boundary is required, use a 10% opacity `outline_variant` to create a "ghost border" that feels like a fading memory rather than a hard edge.

### Signature Textures
Apply a subtle noise grain (3-5% opacity) over all surfaces. For CTAs, use a linear gradient from `primary_container` (#8B0000) to `primary` (#FFB4A8) at a 45-degree angle to simulate a "pulsing" or "bleeding" effect under the glass.

---

## 3. Typography
We pair the intellectual elegance of a serif with the cold, mechanical precision of a sans-serif.

*   **Display & Headlines (Newsreader/Crimson Text):** These are the "Voices." Large-scale, high-contrast serif typefaces suggest a history that is being unraveled. Use `display-lg` (3.5rem) for location names and `headline-md` (1.75rem) for character names.
*   **Body & Data (Inter/Roboto Mono):** This is the "Evidence." Use `body-md` (0.875rem) for inventory descriptions and dialogue. The tight tracking and mechanical nature of Inter provides a "technical precision" that contrasts the haunting headlines.
*   **Labels (Inter, 0.6875rem):** All labels should be uppercase with 0.1rem letter spacing to mimic stamped metal or industrial serial numbers.

---

## 4. Elevation & Depth
In this system, depth is not achieved through light, but through **Tonal Layering**.

*   **The Layering Principle:** Stack `surface_container_lowest` (the "pit") on top of `surface_container` (the "ground"). This creates a "sunken" effect rather than a "floating" one, emphasizing the oppressive nature of the world.
*   **Ambient Shadows:** Traditional drop shadows are banned. If an element must float (like a modal), use a shadow with a 40px blur at 8% opacity using the `on_surface` color. It should look like a smudge of soot on the screen, not a light-source shadow.
*   **Glassmorphism:** For overlays (Pause menus, Map layers), use `surface_container_low` at 70% opacity with a `backdrop-filter: blur(12px)`. This simulates looking through the thick, rhythmic fog of the game world.

---

## 5. Components

### Buttons (Tactile Triggers)
*   **Primary:** Background of `primary_container`. 1px border of `outline` (#AA8984) at 40% opacity. 
*   **Interaction:** On hover, apply a "Flicker" animation (opacity shifts between 0.8 and 1.0) and a noise-texture overlay.
*   **Shape:** 0px border radius. Hard, sharp, and dangerous.

### Cards (The File System)
*   **Structure:** No dividers. Use `surface_container_high` for the card body. 
*   **Edges:** Use an `inner-shadow` (1px, #000000) to make the content look recessed into the screen.
*   **Irregular Borders:** Use a `clip-path` to subtly shave off a single corner (2-4px) to make the card look like a torn piece of paper or a chipped metal plate.

### Input Fields (The Terminal)
*   **Style:** Underline only. Use `outline_variant` at 30% opacity. 
*   **Focus State:** The underline shifts to `secondary` (Moss Green) with a subtle outer glow (4px blur).
*   **Caret:** Use a block-style cursor that blinks at a slow, mechanical rhythm (800ms).

### Lists & Navigation
*   **Spacing:** Use Token 8 (1.75rem) between list items. Do not use lines.
*   **Selection:** Instead of a background change, a selected item should trigger a `secondary` color shift in the text and a 2px vertical "rust bar" on the far left.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Negative Space:** Use Token 16 (3.5rem) and 24 (5.5rem) to create feelings of isolation and loneliness in the layout.
*   **Use Mono for Numbers:** All stats (Health, Ammo, Time) must be in a monospaced font to maintain "Technical Precision."
*   **Subtle Animation:** Use "stutter" easing functions (stepped-end) rather than smooth "ease-in-out" to mimic analog equipment.

### Don’t:
*   **No Rounded Corners:** `0px` is the law. Anything rounded breaks the "Rust" and "Industrial" aesthetic.
*   **No Pure Whites:** Never use #FFFFFF. The brightest possible element should be `on_surface` (#E5E2E1), a tarnished, bone-colored white.
*   **No Centered Body Text:** Keep body text left-aligned to maintain the "Editorial/Documentary" feel. Center-alignment feels too much like a modern marketing site.