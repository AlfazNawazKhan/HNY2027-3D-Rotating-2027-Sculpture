# 🏆 3D Gold "2027" New Year Sculpture

An interactive 3D greeting card featuring chunky metallic gold numerals that users can drag to rotate, surrounded by falling confetti. Built with Three.js using PBR materials and procedural HDR environment mapping — no external assets required beyond the font.

## ✨ Features

- **PBR Gold Material**: `MeshPhysicalMaterial` with metalness, clearcoat, and high env map intensity for photorealistic gold reflections
- **Procedural HDR Environment**: Uses Three.js `RoomEnvironment` to generate studio-quality reflections without loading external `.hdr` files
- **Extruded 3D Text**: Chunky beveled geometry loaded dynamically via `FontLoader`
- **Interactive Orbit Controls**: Drag to rotate with damping; auto-rotation pauses on interaction and resumes after 3s idle
- **Confetti Particle System**: 600 GPU-friendly points with gravity, sine-wave sway, and multi-color palette
- **Responsive**: Handles resize, pixel ratio capping, and touch input
- **Zero Build Tools**: ES module imports via CDN import map — just open the HTML file

## 🚀 Quick Start

```bash
# Serve locally (required for ES modules)
npx serve .
python3 -m http.server 8000

# Then open http://localhost:8000
