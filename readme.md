# SONIC RUSH | Velocity Unleashed

![Sonic Rush Banner](banner.png)

⚡ **Velocity Unleashed** — break the sound barrier and master pure speed.

> Designed for players who crave adrenaline, precision, and style. Every second counts. Every move matters.

## 🎮 About The Game

**SONIC RUSH: Velocity Unleashed** is a fast-paced action platformer inspired by pure momentum and reflex-driven gameplay.

## 🚀 Features

- **Immersive Landing Page**: Features a video background and glassmorphism UI.
- **Interactive Audio**: Background music with fade-in effects and UI hover/click sounds.
- **Responsive Design**: Optimized for various screen sizes.

## 🛠️ Tech Stack

- HTML5, CSS3, JavaScript

## 💻 Code Snippet

Here is a snippet of the audio fade-in logic used for the background music:

```javascript
document.body.addEventListener("click", () => {
  bgMusic.volume = 0;
  bgMusic.play().catch(() => {});

  let v = 0;
  const fade = setInterval(() => {
    if (v >= 0.4) {
      clearInterval(fade);
    } else {
      v += 0.02;
      bgMusic.volume = v;
    }
  }, 100);
}, { once: true });
```

## 👏 Credits

- **Created by**: Isuru Arunalu 🚀
- **Original Tutorial**: [JSLegendDev](https://youtube.com/@jslegenddev)
- **Font**: [Orbitron](https://fonts.google.com/specimen/Orbitron)
