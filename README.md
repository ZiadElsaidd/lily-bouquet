# Lily Bouquet — Mobile Web Version

A standalone HTML Canvas animation designed for mobile browsers. No Python, server, build step, or external libraries are required.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub, for example `lily-bouquet`.
2. Upload `index.html` to the repository root (and optionally this README).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub to publish the site. The URL will be:
   `https://YOUR-USERNAME.github.io/lily-bouquet/`

## Controls

- Tap: pause / resume.
- Double tap: restart.

This is a browser-native recreation of the Python/Pygame animation, not a byte-for-byte port. The original Python renderer uses NumPy and Pygame for a dense 3D ASCII-shaded scene; those APIs do not run directly on GitHub Pages. The web version recreates the bouquet, lilies, roses, leaves, wrapping, particles, and butterfly in Canvas.
