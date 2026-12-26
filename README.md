# Quickstart

Get **GL Inspector** running in your Three.js project in 3 steps.

## Step 1: Import and Attach

Pass your `renderer`, `scene`, and `camera` to `createSceneInspector`:

```js
import * as THREE from "three";
import { createSceneInspector } from "gl-inspector";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(
  45,
  window.innerWidth / window.innerHeight,
  0.1,
  100,
);
camera.position.set(0, 2, 6);

const inspector = createSceneInspector({
  renderer,
  scene,
  camera,
});

function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
```
