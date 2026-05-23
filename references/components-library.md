# Three.js Components Library

A comprehensive reference of reusable Three.js components with ready-to-use code snippets for common 3D elements and patterns.

## Cameras

### Perspective Camera

```javascript
import * as THREE from 'three';

const camera = new THREE.PerspectiveCamera(
  75,                                   // field of view
  window.innerWidth / window.innerHeight, // aspect ratio
  0.1,                                  // near clipping plane
  1000                                  // far clipping plane
);

camera.position.set(0, 5, 10);
camera.lookAt(0, 0, 0);
```

### Orthographic Camera

```javascript
import * as THREE from 'three';

const width = window.innerWidth;
const height = window.innerHeight;

const camera = new THREE.OrthographicCamera(
  width / -2,   // left
  width / 2,    // right
  height / 2,   // top
  height / -2,  // bottom
  0.1,          // near
  1000          // far
);

camera.position.z = 10;
```

## Lights

### Ambient Light

```javascript
import * as THREE from 'three';

const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambientLight);
```

### Directional Light

```javascript
import * as THREE from 'three';

const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
directionalLight.position.set(5, 10, 7);
directionalLight.target.position.set(0, 0, 0);
scene.add(directionalLight);
scene.add(directionalLight.target);
```

### Point Light

```javascript
import * as THREE from 'three';

const pointLight = new THREE.PointLight(0xff0000, 1, 100);
pointLight.position.set(5, 5, 5);
scene.add(pointLight);
```

### Spot Light

```javascript
import * as THREE from 'three';

const spotLight = new THREE.SpotLight(0xffffff, 1);
spotLight.position.set(10, 10, 5);
spotLight.target.position.set(0, 0, 0);
spotLight.angle = Math.PI / 6;
spotLight.penumbra = 0.1;
spotLight.decay = 2;
scene.add(spotLight);
scene.add(spotLight.target);
```

### Hemisphere Light

```javascript
import * as THREE from 'three';

const hemisphereLight = new THREE.HemisphereLight(
  0x87ceeb,  // sky color (blue)
  0x8b7355,  // ground color (brown)
  0.6        // intensity
);
scene.add(hemisphereLight);
```

## Geometries

### Box Geometry

```javascript
import * as THREE from 'three';

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
```

### Sphere Geometry

```javascript
import * as THREE from 'three';

const geometry = new THREE.SphereGeometry(1, 32, 32);
const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
```

### Cylinder Geometry

```javascript
import * as THREE from 'three';

const geometry = new THREE.CylinderGeometry(1, 1, 2, 32);
const material = new THREE.MeshStandardMaterial({ color: 0x0000ff });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
```

### Plane Geometry

```javascript
import * as THREE from 'three';

const geometry = new THREE.PlaneGeometry(10, 10);
const material = new THREE.MeshStandardMaterial({ color: 0xcccccc });
const mesh = new THREE.Mesh(geometry, material);
mesh.rotation.x = -Math.PI / 2;
scene.add(mesh);
```

### Custom Geometry

```javascript
import * as THREE from 'three';

const geometry = new THREE.BufferGeometry();

const vertices = new Float32Array([
  -1.0, -1.0,  1.0,
   1.0, -1.0,  1.0,
   1.0,  1.0,  1.0,
  -1.0,  1.0,  1.0,
]);

geometry.setAttribute('position', new THREE.BufferAttribute(vertices, 3));

const indices = new Uint16Array([
  0, 1, 2,
  0, 2, 3,
]);

geometry.setIndex(new THREE.BufferAttribute(indices, 1));
geometry.computeVertexNormals();

const material = new THREE.MeshStandardMaterial({ color: 0xffff00 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
```

## Materials

### Basic Material

```javascript
import * as THREE from 'three';

const material = new THREE.MeshBasicMaterial({
  color: 0xff0000,
  wireframe: false,
  transparent: true,
  opacity: 0.8,
});
```

### Standard Material

```javascript
import * as THREE from 'three';

const material = new THREE.MeshStandardMaterial({
  color: 0x00ff00,
  metalness: 0.5,
  roughness: 0.5,
  emissive: 0x000000,
});
```

### Physical Material

```javascript
import * as THREE from 'three';

const material = new THREE.MeshPhysicalMaterial({
  color: 0x0000ff,
  metalness: 0.8,
  roughness: 0.2,
  clearcoat: 1.0,
  clearcoatRoughness: 0.1,
  ior: 1.5,
});
```

### Textured Material

```javascript
import * as THREE from 'three';

const textureLoader = new THREE.TextureLoader();
const colorTexture = textureLoader.load('path/to/texture.jpg');
const normalTexture = textureLoader.load('path/to/normal.jpg');

const material = new THREE.MeshStandardMaterial({
  map: colorTexture,
  normalMap: normalTexture,
  metalness: 0.3,
  roughness: 0.7,
});
```

## Controls

### Orbit Controls

```javascript
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.05;
controls.autoRotate = true;
controls.autoRotateSpeed = 5;

function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
}

animate();
```

### First-Person Controls

```javascript
import * as THREE from 'three';

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const keys = {};

window.addEventListener('keydown', (e) => {
  keys[e.key.toLowerCase()] = true;
});

window.addEventListener('keyup', (e) => {
  keys[e.key.toLowerCase()] = false;
});

function updateCamera() {
  const speed = 0.1;
  const direction = new THREE.Vector3();

  if (keys['w']) direction.z -= speed;
  if (keys['s']) direction.z += speed;
  if (keys['a']) direction.x -= speed;
  if (keys['d']) direction.x += speed;

  camera.position.add(direction);
}

function animate() {
  requestAnimationFrame(animate);
  updateCamera();
  renderer.render(scene, camera);
}

animate();
```

## Loaders

### GLTF Loader

```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const loader = new GLTFLoader();

loader.load('path/to/model.glb', (gltf) => {
  const model = gltf.scene;
  scene.add(model);

  // Access animations
  const mixer = new THREE.AnimationMixer(model);
  const action = mixer.clipAction(gltf.animations[0]);
  action.play();
}, undefined, (error) => {
  console.error('Error loading model:', error);
});
```

### Texture Loader

```javascript
import * as THREE from 'three';

const textureLoader = new THREE.TextureLoader();

textureLoader.load(
  'path/to/texture.jpg',
  (texture) => {
    const material = new THREE.MeshStandardMaterial({ map: texture });
    const geometry = new THREE.BoxGeometry(1, 1, 1);
    const mesh = new THREE.Mesh(geometry, material);
    scene.add(mesh);
  },
  undefined,
  (error) => {
    console.error('Error loading texture:', error);
  }
);
```

### OBJ Loader

```javascript
import * as THREE from 'three';
import { OBJLoader } from 'three/examples/jsm/loaders/OBJLoader.js';

const loader = new OBJLoader();

loader.load('path/to/model.obj', (object) => {
  scene.add(object);
}, undefined, (error) => {
  console.error('Error loading OBJ:', error);
});
```

## Animations

### Rotation Animation

```javascript
import * as THREE from 'three';

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

function animate() {
  requestAnimationFrame(animate);
  
  mesh.rotation.x += 0.01;
  mesh.rotation.y += 0.01;
  
  renderer.render(scene, camera);
}

animate();
```

### Clock-Based Animation

```javascript
import * as THREE from 'three';

const clock = new THREE.Clock();
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

function animate() {
  requestAnimationFrame(animate);
  
  const elapsed = clock.getElapsedTime();
  mesh.position.y = Math.sin(elapsed) * 2;
  mesh.rotation.x = elapsed * 0.5;
  
  renderer.render(scene, camera);
}

animate();
```

### Animation Mixer

```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
const clock = new THREE.Clock();
let mixer;

loader.load('path/to/model.glb', (gltf) => {
  const model = gltf.scene;
  scene.add(model);

  mixer = new THREE.AnimationMixer(model);
  
  gltf.animations.forEach((clip) => {
    mixer.clipAction(clip).play();
  });
});

function animate() {
  requestAnimationFrame(animate);
  
  const delta = clock.getDelta();
  if (mixer) mixer.update(delta);
  
  renderer.render(scene, camera);
}

animate();
```

## Post-Processing

### Basic Post-Processing Setup

```javascript
import * as THREE from 'three';
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';

const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const composer = new EffectComposer(renderer);
const renderPass = new RenderPass(scene, camera);
composer.addPass(renderPass);

function animate() {
  requestAnimationFrame(animate);
  composer.render();
}

animate();
```

### Bloom Effect

```javascript
import * as THREE from 'three';
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';

const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const composer = new EffectComposer(renderer);
const renderPass = new RenderPass(scene, camera);
composer.addPass(renderPass);

const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  1.5,  // strength
  0.4,  // radius
  0.85  // threshold
);
composer.addPass(bloomPass);

function animate() {
  requestAnimationFrame(animate);
  composer.render();
}

animate();
```

## Particles

### Basic Particle System

```javascript
import * as THREE from 'three';

const particleCount = 1000;
const geometry = new THREE.BufferGeometry();

const positions = new Float32Array(particleCount * 3);
const velocities = new Float32Array(particleCount * 3);

for (let i = 0; i < particleCount * 3; i += 3) {
  positions[i] = (Math.random() - 0.5) * 100;
  positions[i + 1] = (Math.random() - 0.5) * 100;
  positions[i + 2] = (Math.random() - 0.5) * 100;

  velocities[i] = (Math.random() - 0.5) * 0.5;
  velocities[i + 1] = (Math.random() - 0.5) * 0.5;
  velocities[i + 2] = (Math.random() - 0.5) * 0.5;
}

geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

const material = new THREE.PointsMaterial({
  color: 0xffffff,
  size: 0.5,
  sizeAttenuation: true,
});

const particles = new THREE.Points(geometry, material);
scene.add(particles);

function animate() {
  requestAnimationFrame(animate);

  const positions = particles.geometry.attributes.position.array;
  
  for (let i = 0; i < positions.length; i += 3) {
    positions[i] += velocities[i];
    positions[i + 1] += velocities[i + 1];
    positions[i + 2] += velocities[i + 2];
  }

  particles.geometry.attributes.position.needsUpdate = true;
  renderer.render(scene, camera);
}

animate();
```

## Raycasting

### Basic Raycasting

```javascript
import * as THREE from 'three';

const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();

window.addEventListener('mousemove', (event) => {
  mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
});

window.addEventListener('click', () => {
  raycaster.setFromCamera(mouse, camera);
  
  const intersects = raycaster.intersectObjects(scene.children);
  
  if (intersects.length > 0) {
    const object = intersects[0].object;
    object.material.color.set(0xff0000);
  }
});

function animate() {
  requestAnimationFrame(animate);
  
  raycaster.setFromCamera(mouse, camera);
  const intersects = raycaster.intersectObjects(scene.children);
  
  scene.children.forEach((child) => {
    if (child.isMesh) {
      child.material.emissive.setHex(0x000000);
    }
  });
  
  intersects.forEach((intersect) => {
    if (intersect.object.isMesh) {
      intersect.object.material.emissive.setHex(0x444444);
    }
  });
  
  renderer.render(scene, camera);
}

animate();
```

## Shadows

### Shadow Setup

```javascript
import * as THREE from 'three';

const renderer = new THREE.WebGLRenderer();
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowShadowMap;
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(5, 10, 7);
light.castShadow = true;
light.shadow.mapSize.width = 2048;
light.shadow.mapSize.height = 2048;
light.shadow.camera.left = -50;
light.shadow.camera.right = 50;
light.shadow.camera.top = 50;
light.shadow.camera.bottom = -50;
scene.add(light);

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
const mesh = new THREE.Mesh(geometry, material);
mesh.castShadow = true;
mesh.receiveShadow = true;
scene.add(mesh);

const planeGeometry = new THREE.PlaneGeometry(100, 100);
const planeMaterial = new THREE.MeshStandardMaterial({ color: 0xcccccc });
const plane = new THREE.Mesh(planeGeometry, planeMaterial);
plane.rotation.x = -Math.PI / 2;
plane.receiveShadow = true;
scene.add(plane);
```

## Fog

### Linear Fog

```javascript
import * as THREE from 'three';

const scene = new THREE.Scene();
scene.fog = new THREE.Fog(
  0xcccccc,  // color
  0.1,       // near distance
  100        // far distance
);
```

### Exponential Fog

```javascript
import * as THREE from 'three';

const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2(
  0xcccccc,  // color
  0.01       // density
);
```

## Helpers

### Grid Helper

```javascript
import * as THREE from 'three';

const gridHelper = new THREE.GridHelper(100, 10);
scene.add(gridHelper);
```

### Axes Helper

```javascript
import * as THREE from 'three';

const axesHelper = new THREE.AxesHelper(5);
scene.add(axesHelper);
```

### Light Helper

```javascript
import * as THREE from 'three';

const light = new THREE.DirectionalLight(0xffffff, 1);
scene.add(light);

const lightHelper = new THREE.DirectionalLightHelper(light, 5);
scene.add(lightHelper);
```

### Camera Helper

```javascript
import * as THREE from 'three';

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const cameraHelper = new THREE.CameraHelper(camera);
scene.add(cameraHelper);
```

---

## Usage Tips

- Import only what you need from Three.js to keep bundle size minimal
- Reuse geometries and materials across multiple meshes when possible
- Use `BufferGeometry` for custom geometries with many vertices
- Enable shadows selectively on objects that need them for performance
- Use `clock.getDelta()` for frame-rate independent animations
- Dispose of geometries and materials when removing objects: `geometry.dispose()` and `material.dispose()`
- Test performance with Chrome DevTools Performance tab
- Use helpers during development, remove them in production
