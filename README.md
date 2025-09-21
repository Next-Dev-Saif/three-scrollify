# 🎬 three-scrollify

> _Declarative scroll-triggered animations for Three.js — like CSS for 3D._

```js
import { createScrollSheet } from 'three-scrollify';

createScrollSheet(meshes, {
  "section-1": {
    box1: {
      position: (m) => [0, 0, -3],
      rotation: (m) => [0, Math.PI/4, 0],
      customStyle: (m) => m.material.color.set("dodgerblue")
    }
  }
}, 0.4);