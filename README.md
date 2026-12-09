# HomeHive 360 virtual tour (API demo)

Live demo for HCI Assignment 2, Group 04. It is the coded part of the HomeHive high-fidelity prototype: the "Open the live 3D tour" button on the Figma tour popup (D12 and M12) opens this page.

## What it shows

- **Visual technique: WebGL**, through three.js r128. Each room is a 360-degree photo loaded as a texture onto the inside of a sphere. Drag, use the arrow keys or scroll to look around.
- **Audio technique: Web Speech API** (`speechSynthesis`). Turn on the audio guide to hear a short description of each room.
- An "Under the hood" panel with live WebGL and speech status, and a log of each API call.

## Files

- `index.html`: the page (HTML, CSS and JavaScript)
- `pano/`: the four 360-degree photos
- `vendor/three.min.js`: three.js r128 (MIT licence)

## Credits

360-degree photos: Poly Haven (https://polyhaven.com), CC0 licence. They are sample interiors, not photos of the listed property.
three.js: https://threejs.org, MIT licence.
