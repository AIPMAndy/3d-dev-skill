# Three.js Troubleshooting Guide

A comprehensive guide to diagnosing and fixing common Three.js issues. Use this guide to quickly identify problems and find practical solutions.

## WebGL Issues

### WebGL Not Supported

**Symptoms:**
- Browser console shows "WebGL is not supported"
- Scene doesn't render at all
- Error: "WebGL context could not be created"

**Solutions:**

Check WebGL support before initializing:

```javascript
function isWebGLSupported() {
  try {
    const canvas = document.createElement('canvas');
    return !!(
      window.WebGLRenderingContext &&
      (canvas.getContext('webgl') || canvas.getContext('experimental-webgl'))
    );
  } catch (e) {
    return false;
  }
}

if (!isWebGLSupported()) {
  document.body.innerHTML = '<p>WebGL is not supported on this device.</p>';
} else {
  initScene();
}
```

**Workarounds:**
- Use Canvas renderer as fallback (lower quality but works everywhere)
- Provide a static image or 2D alternative
- Suggest users update their browser or graphics drivers
- Check if WebGL is disabled in browser settings

### WebGL Context Lost

**Symptoms:**
- Scene renders initially, then goes black
- Error: "WebGL context lost"
- Happens after a few seconds or minutes
- More common on mobile devices

**Solutions:**

Listen for context loss and restore:

```javascript
const canvas = document.querySelector('canvas');

canvas.addEventListener('webglcontextlost', (event) => {
  event.preventDefault();
  console.log('WebGL context lost');
  // Stop animation loop
  cancelAnimationFrame(animationId);
}, false);

canvas.addEventListener('webglcontextrestored', () => {
  console.log('WebGL context restored');
  // Reinitialize renderer and scene
  renderer = new THREE.WebGLRenderer({ canvas });
  // Restart animation loop
  animate();
}, false);
```

**Prevention:**
- Avoid creating too many textures or geometries
- Release resources when not needed
- Monitor memory usage on mobile devices
- Use power-efficient rendering settings

---

## Loading Issues

### Textures Not Loading

**Symptoms:**
- Objects appear white or with default material
- Console shows 404 errors for texture files
- Textures load but appear blurry or distorted

**Solutions:**

Verify texture paths and use TextureLoader with error handling:

```javascript
const textureLoader = new THREE.TextureLoader();

textureLoader.load(
  '/textures/wood.jpg',
  (texture) => {
    // Success
    const material = new THREE.MeshStandardMaterial({ map: texture });
    mesh.material = material;
  },
  (progress) => {
    console.log(`Loading: ${(progress.loaded / progress.total * 100).toFixed(0)}%`);
  },
  (error) => {
    console.error('Texture loading failed:', error);
    // Use fallback color
    mesh.material = new THREE.MeshStandardMaterial({ color: 0x888888 });
  }
);
```

**Common causes:**
- Incorrect file paths (use absolute paths or relative from HTML)
- CORS issues (see CORS section below)
- File doesn't exist or is misspelled
- Texture format not supported (use PNG, JPG, or WebP)

### CORS Errors

**Symptoms:**
- Console shows "Cross-Origin Request Blocked"
- Textures or models fail to load
- Error: "Tainted canvas"

**Solutions:**

Set crossOrigin attribute on TextureLoader:

```javascript
const textureLoader = new THREE.TextureLoader();
textureLoader.crossOrigin = 'anonymous';

textureLoader.load('/textures/image.jpg', (texture) => {
  // Use texture
});
```

For GLTFLoader:

```javascript
const gltfLoader = new GLTFLoader();
gltfLoader.load(
  '/models/model.glb',
  (gltf) => {
    scene.add(gltf.scene);
  },
  undefined,
  (error) => {
    console.error('CORS or loading error:', error);
  }
);
```

**Server configuration:**
- Add CORS headers: `Access-Control-Allow-Origin: *`
- Or specify allowed origins: `Access-Control-Allow-Origin: https://yourdomain.com`
- Ensure assets are served from same domain or CORS-enabled CDN

### GLTF/GLB Models Not Loading

**Symptoms:**
- Model doesn't appear in scene
- Console shows parsing errors
- Model loads but appears broken or incomplete

**Solutions:**

Use GLTFLoader with proper error handling:

```javascript
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const loader = new GLTFLoader();

loader.load(
  '/models/character.glb',
  (gltf) => {
    const model = gltf.scene;
    model.scale.set(1, 1, 1);
    scene.add(model);
    
    // Access animations if present
    if (gltf.animations.length > 0) {
      const mixer = new THREE.AnimationMixer(model);
      const action = mixer.clipAction(gltf.animations[0]);
      action.play();
    }
  },
  (progress) => {
    const percent = (progress.loaded / progress.total * 100).toFixed(0);
    console.log(`Loading: ${percent}%`);
  },
  (error) => {
    console.error('Model loading error:', error);
  }
);
```

**Debugging:**
- Validate GLB file with online validators
- Check file size (very large files may timeout)
- Ensure model is in correct format (GLB vs GLTF)
- Verify all referenced textures are included or accessible

---

## Rendering Issues

### Black Screen

**Symptoms:**
- Scene renders but appears completely black
- No errors in console
- Camera might be inside geometry

**Solutions:**

Check camera position and scene setup:

```javascript
// Ensure camera is positioned correctly
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
camera.position.z = 5;

// Add lighting
const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(5, 5, 5);
scene.add(light);

// Add ambient light for better visibility
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambientLight);

// Verify geometry is visible
console.log('Camera position:', camera.position);
console.log('Scene children:', scene.children);
```

**Common causes:**
- Camera inside or behind geometry
- No lighting in scene
- Material color is black (0x000000)
- Geometry has no faces or is degenerate
- Far plane too close to camera

### Objects Not Visible

**Symptoms:**
- Objects added to scene but don't appear
- Only some objects visible
- Objects visible from certain angles only

**Solutions:**

Verify object properties and camera frustum:

```javascript
// Check if object is in camera view
function isObjectVisible(object, camera) {
  const frustum = new THREE.Frustum();
  frustum.setFromProjectionMatrix(
    new THREE.Matrix4().multiplyMatrices(
      camera.projectionMatrix,
      camera.matrixWorldInverse
    )
  );
  return frustum.containsPoint(object.position);
}

// Ensure object is added to scene
scene.add(mesh);

// Check object properties
console.log('Position:', mesh.position);
console.log('Visible:', mesh.visible);
console.log('Material:', mesh.material);
console.log('Geometry vertices:', mesh.geometry.attributes.position.count);

// Verify camera near/far planes
console.log('Camera near:', camera.near);
console.log('Camera far:', camera.far);
```

**Fixes:**
- Adjust camera near/far planes: `camera.far = 10000; camera.updateProjectionMatrix();`
- Check object visibility: `mesh.visible = true;`
- Verify material is not transparent with opacity 0
- Ensure geometry has vertices and faces

### Z-Fighting

**Symptoms:**
- Flickering or shimmering on overlapping surfaces
- Surfaces appear to flicker between visible and hidden
- Common on coplanar geometry

**Solutions:**

Separate overlapping geometry or adjust depth:

```javascript
// Solution 1: Separate geometry slightly
mesh1.position.z = 0;
mesh2.position.z = 0.001; // Small offset

// Solution 2: Use polygon offset
const material = new THREE.MeshStandardMaterial();
material.polygonOffset = true;
material.polygonOffsetFactor = 1;
material.polygonOffsetUnits = 1;

// Solution 3: Adjust camera near/far ratio
camera.near = 0.1;
camera.far = 10000;
camera.updateProjectionMatrix();

// Solution 4: Use depth test
renderer.context.enable(renderer.context.POLYGON_OFFSET_FILL);
```

**Prevention:**
- Avoid coplanar geometry when possible
- Use slightly different Z positions
- Increase camera near/far ratio carefully
- Use polygon offset for decals or overlays

---

## Performance Issues

### Low Frame Rate (FPS)

**Symptoms:**
- Animation is choppy or stuttering
- FPS counter shows < 30 FPS
- Performance degrades over time

**Solutions:**

Monitor and optimize performance:

```javascript
// FPS counter
let frameCount = 0;
let lastTime = performance.now();

function updateFPS() {
  frameCount++;
  const currentTime = performance.now();
  
  if (currentTime - lastTime >= 1000) {
    console.log(`FPS: ${frameCount}`);
    frameCount = 0;
    lastTime = currentTime;
  }
}

// Optimize rendering
function optimize() {
  // Reduce draw calls
  renderer.setPixelRatio(window.devicePixelRatio * 0.75);
  
  // Use LOD (Level of Detail)
  const lod = new THREE.LOD();
  lod.addLevel(highPolyMesh, 0);
  lod.addLevel(lowPolyMesh, 100);
  scene.add(lod);
  
  // Frustum culling (enabled by default)
  renderer.sortObjects = true;
  
  // Disable shadows if not needed
  renderer.shadowMap.enabled = false;
  
  // Use simpler materials
  const material = new THREE.MeshBasicMaterial(); // Instead of MeshStandardMaterial
}

function animate() {
  requestAnimationFrame(animate);
  updateFPS();
  renderer.render(scene, camera);
}
```

**Optimization techniques:**
- Reduce polygon count (use decimation tools)
- Use texture atlasing to reduce draw calls
- Implement frustum culling for large scenes
- Use instancing for repeated objects
- Disable unnecessary features (shadows, post-processing)
- Profile with Chrome DevTools Performance tab

### Memory Leaks

**Symptoms:**
- Memory usage increases over time
- Browser becomes slower
- Eventually crashes or becomes unresponsive

**Solutions:**

Properly dispose of resources:

```javascript
// Dispose geometry and material
function removeObject(mesh) {
  if (mesh.geometry) mesh.geometry.dispose();
  if (mesh.material) {
    if (Array.isArray(mesh.material)) {
      mesh.material.forEach(m => m.dispose());
    } else {
      mesh.material.dispose();
    }
  }
  scene.remove(mesh);
}

// Dispose textures
function disposeTexture(texture) {
  texture.dispose();
}

// Clean up on page unload
window.addEventListener('beforeunload', () => {
  scene.traverse((child) => {
    if (child.geometry) child.geometry.dispose();
    if (child.material) child.material.dispose();
  });
  renderer.dispose();
});

// Use WeakMap for object tracking
const objectMap = new WeakMap();
objectMap.set(mesh, { data: 'value' });
// Automatically cleaned up when mesh is garbage collected
```

**Prevention:**
- Always dispose of geometries and materials
- Remove objects from scene before disposing
- Clear event listeners
- Use Chrome DevTools Memory profiler to detect leaks

---

## Animation Issues

### Jerky Animation

**Symptoms:**
- Animation stutters or jumps
- Movement is not smooth
- Frame rate is inconsistent

**Solutions:**

Use delta time for frame-rate independent animation:

```javascript
let lastTime = performance.now();

function animate() {
  requestAnimationFrame(animate);
  
  const currentTime = performance.now();
  const deltaTime = (currentTime - lastTime) / 1000; // Convert to seconds
  lastTime = currentTime;
  
  // Update position based on delta time
  mesh.position.x += velocity.x * deltaTime;
  mesh.position.y += velocity.y * deltaTime;
  
  // Rotate at constant speed
  mesh.rotation.z += Math.PI * deltaTime; // 1 rotation per 2 seconds
  
  renderer.render(scene, camera);
}
```

**Other fixes:**
- Use AnimationMixer for skeletal animations
- Ensure requestAnimationFrame is called every frame
- Check for blocking operations in animation loop
- Use performance profiling to find bottlenecks

### Animation Speed Inconsistent

**Symptoms:**
- Animation plays at different speeds
- Speed varies based on frame rate
- Animation is too fast or too slow

**Solutions:**

Always use delta time and consistent timing:

```javascript
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  
  const deltaTime = clock.getDelta(); // Time since last frame
  
  // Update animation mixer
  if (mixer) {
    mixer.update(deltaTime);
  }
  
  // Manual animation with consistent speed
  const speed = 2; // Units per second
  mesh.position.x += speed * deltaTime;
  
  renderer.render(scene, camera);
}
```

**Debugging:**
- Log deltaTime values to verify consistency
- Check if animation is frame-rate dependent
- Verify clock is not being reset unexpectedly
- Use AnimationMixer for complex animations

---

## Control Issues

### OrbitControls Not Working

**Symptoms:**
- Mouse doesn't rotate camera
- Zoom doesn't work
- Pan doesn't work
- No errors in console

**Solutions:**

Properly initialize and configure OrbitControls:

```javascript
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
camera.position.set(0, 0, 5);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Initialize controls
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.05;
controls.autoRotate = false;

// Update controls in animation loop
function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
}

// Handle window resize
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

**Common issues:**
- Controls not updated in animation loop
- Renderer domElement not passed to controls
- Camera not positioned correctly
- Event listeners not attached to correct element

### Control Conflicts

**Symptoms:**
- Multiple control systems interfere with each other
- Unexpected camera movement
- Controls become unresponsive

**Solutions:**

Manage multiple controls carefully:

```javascript
class ControlManager {
  constructor(camera, renderer) {
    this.camera = camera;
    this.renderer = renderer;
    this.activeControl = null;
    this.controls = {};
  }
  
  addControl(name, controlClass, options = {}) {
    this.controls[name] = new controlClass(this.camera, this.renderer.domElement, options);
    return this.controls[name];
  }
  
  setActive(name) {
    // Disable all controls
    Object.values(this.controls).forEach(control => {
      if (control.enabled !== undefined) control.enabled = false;
    });
    
    // Enable selected control
    if (this.controls[name]) {
      this.controls[name].enabled = true;
      this.activeControl = this.controls[name];
    }
  }
  
  update() {
    if (this.activeControl && this.activeControl.update) {
      this.activeControl.update();
    }
  }
}

// Usage
const controlManager = new ControlManager(camera, renderer);
controlManager.addControl('orbit', OrbitControls);
controlManager.addControl('first-person', FirstPersonControls);
controlManager.setActive('orbit');
```

---

## Shadow Issues

### Shadows Not Appearing

**Symptoms:**
- Objects don't cast shadows
- Shadows don't appear on surfaces
- Scene looks flat

**Solutions:**

Enable shadows and configure properly:

```javascript
// Enable shadow rendering
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowShadowMap; // Better quality

// Configure light to cast shadows
const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(5, 10, 5);
light.castShadow = true;

// Configure shadow camera
light.shadow.camera.left = -10;
light.shadow.camera.right = 10;
light.shadow.camera.top = 10;
light.shadow.camera.bottom = -10;
light.shadow.camera.near = 0.1;
light.shadow.camera.far = 100;
light.shadow.mapSize.width = 2048;
light.shadow.mapSize.height = 2048;

scene.add(light);

// Configure objects to cast and receive shadows
mesh.castShadow = true;
mesh.receiveShadow = true;

// Configure ground to receive shadows
ground.receiveShadow = true;
ground.castShadow = false;
```

**Debugging:**
- Verify `renderer.shadowMap.enabled = true`
- Check light has `castShadow = true`
- Verify objects have `castShadow = true`
- Ensure receiving surface has `receiveShadow = true`
- Check shadow camera bounds include all objects

### Poor Shadow Quality

**Symptoms:**
- Shadows are pixelated or blocky
- Shadow edges are jagged
- Shadows have banding artifacts

**Solutions:**

Improve shadow quality:

```javascript
// Increase shadow map resolution
light.shadow.mapSize.width = 4096;
light.shadow.mapSize.height = 4096;

// Use better shadow algorithm
renderer.shadowMap.type = THREE.PCFShadowShadowMap; // Default
// Or try:
renderer.shadowMap.type = THREE.PCFShadowShadowMap; // Soft shadows
renderer.shadowMap.type = THREE.VSMShadowMap; // Variance shadow map

// Adjust shadow camera to fit scene better
light.shadow.camera.left = -20;
light.shadow.camera.right = 20;
light.shadow.camera.top = 20;
light.shadow.camera.bottom = -20;

// Use shadow bias to prevent shadow acne
light.shadow.bias = -0.0001;
light.shadow.normalBias = 0.02;

// Use post-processing for better shadows
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';
```

**Trade-offs:**
- Higher resolution = better quality but slower
- PCFShadowShadowMap = good balance
- VSMShadowMap = softer but can have artifacts
- Adjust bias carefully to avoid shadow acne or peter-panning

---

## Mobile Issues

### Performance on Mobile

**Symptoms:**
- Very low FPS on mobile devices
- App crashes or becomes unresponsive
- Battery drains quickly

**Solutions:**

Optimize for mobile:

```javascript
// Detect mobile device
const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);

if (isMobile) {
  // Reduce quality
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
  
  // Disable expensive features
  renderer.shadowMap.enabled = false;
  renderer.antialias = false;
  
  // Use simpler materials
  const material = new THREE.MeshPhongMaterial(); // Instead of MeshStandardMaterial
  
  // Reduce geometry complexity
  const geometry = new THREE.BoxGeometry(1, 1, 1, 4, 4, 4); // Fewer segments
  
  // Disable post-processing
  // composer.enabled = false;
}

// Adaptive quality based on FPS
let fps = 60;
function adaptQuality() {
  if (fps < 30) {
    renderer.setPixelRatio(Math.max(window.devicePixelRatio * 0.5, 1));
  } else if (fps > 50) {
    renderer.setPixelRatio(window.devicePixelRatio);
  }
}
```

### Touch Controls on Mobile

**Symptoms:**
- Touch doesn't work
- Pinch zoom doesn't work
- Controls feel unresponsive

**Solutions:**

Implement touch controls:

```javascript
class TouchControls {
  constructor(camera, domElement) {
    this.camera = camera;
    this.domElement = domElement;
    this.touches = {};
    
    domElement.addEventListener('touchstart', this.onTouchStart.bind(this));
    domElement.addEventListener('touchmove', this.onTouchMove.bind(this));
    domElement.addEventListener('touchend', this.onTouchEnd.bind(this));
  }
  
  onTouchStart(event) {
    for (let touch of event.touches) {
      this.touches[touch.identifier] = {
        x: touch.clientX,
        y: touch.clientY
      };
    }
  }
  
  onTouchMove(event) {
    if (event.touches.length === 1) {
      // Single finger: rotate
      const touch = event.touches[0];
      const prev = this.touches[touch.identifier];
      const deltaX = touch.clientX - prev.x;
      const deltaY = touch.clientY - prev.y;
      
      this.camera.rotation.y += deltaX * 0.01;
      this.camera.rotation.x += deltaY * 0.01;
      
      prev.x = touch.clientX;
      prev.y = touch.clientY;
    } else if (event.touches.length === 2) {
      // Two fingers: pinch zoom
      const touch1 = event.touches[0];
      const touch2 = event.touches[1];
      const distance = Math.hypot(
        touch2.clientX - touch1.clientX,
        touch2.clientY - touch1.clientY
      );
      
      if (this.lastDistance) {
        const delta = distance - this.lastDistance;
        this.camera.position.z -= delta * 0.01;
      }
      this.lastDistance = distance;
    }
  }
  
  onTouchEnd(event) {
    for (let touch of event.changedTouches) {
      delete this.touches[touch.identifier];
    }
    this.lastDistance = null;
  }
}

// Usage
const touchControls = new TouchControls(camera, renderer.domElement);
```

---

## Build Issues

### Module Not Found

**Symptoms:**
- Build fails with "Cannot find module"
- Error: "Module not found: Can't resolve 'three'"
- Import statements fail

**Solutions:**

Ensure dependencies are installed:

```bash
# Install Three.js
npm install three

# Or with bun
bun install three

# Verify installation
npm list three
```

Check import paths:

```javascript
// Correct
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

// Incorrect
import * as THREE from './three'; // Wrong path
import GLTFLoader from 'three/GLTFLoader'; // Wrong path
```

### Bundle Size Too Large

**Symptoms:**
- Build output is very large (> 1MB)
- Page loads slowly
- Network tab shows large JS files

**Solutions:**

Optimize bundle:

```javascript
// Use tree-shaking: only import what you need
import { Scene, Camera, Renderer } from 'three';

// Instead of
import * as THREE from 'three';

// Use dynamic imports for loaders
const GLTFLoader = await import('three/examples/jsm/loaders/GLTFLoader.js');

// Configure webpack/bundler for optimization
// webpack.config.js
module.exports = {
  mode: 'production',
  optimization: {
    minimize: true,
    usedExports: true,
    sideEffects: false
  }
};
```

**Techniques:**
- Use production build of Three.js
- Remove unused loaders and controls
- Use code splitting for large scenes
- Compress textures and models
- Use CDN for Three.js instead of bundling

---

## Debugging Tools

### Browser DevTools

**Console:**
- Check for errors and warnings
- Log scene state: `console.log(scene.children)`
- Monitor performance: `console.time()` and `console.timeEnd()`

**Performance Tab:**
- Record frame-by-frame performance
- Identify bottlenecks
- Check GPU usage

**Memory Tab:**
- Take heap snapshots
- Detect memory leaks
- Monitor texture memory

### Three.js Debugging

```javascript
// Enable debug mode
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x222222);

// Visualize camera frustum
const helper = new THREE.CameraHelper(camera);
scene.add(helper);

// Visualize light shadows
const lightHelper = new THREE.DirectionalLightHelper(light);
scene.add(lightHelper);

// Visualize axes
const axesHelper = new THREE.AxesHelper(5);
scene.add(axesHelper);

// Visualize wireframe
const wireframe = new THREE.WireframeGeometry(geometry);
const line = new THREE.LineSegments(wireframe);
scene.add(line);

// Stats monitor
import Stats from 'three/examples/jsm/libs/stats.min.js';
const stats = new Stats();
document.body.appendChild(stats.dom);

function animate() {
  stats.update();
  renderer.render(scene, camera);
}
```

### Performance Profiling

```javascript
// Measure render time
const startTime = performance.now();
renderer.render(scene, camera);
const renderTime = performance.now() - startTime;
console.log(`Render time: ${renderTime.toFixed(2)}ms`);

// Count draw calls
console.log('Draw calls:', renderer.info.render.calls);
console.log('Triangles:', renderer.info.render.triangles);
console.log('Points:', renderer.info.render.points);

// Monitor memory
console.log('Geometries:', renderer.info.memory.geometries);
console.log('Textures:', renderer.info.memory.textures);
```

---

## Getting Help

### Resources

- **Official Documentation:** https://threejs.org/docs/
- **Examples:** https://threejs.org/examples/
- **GitHub Issues:** https://github.com/mrdoob/three.js/issues
- **Stack Overflow:** Tag `three.js`
- **Discord Community:** Three.js Discord server

### Reporting Issues

When reporting a problem:

1. Create a minimal reproduction (JSFiddle, CodePen, or local example)
2. Include Three.js version: `console.log(THREE.REVISION)`
3. Include browser and OS information
4. Describe expected vs actual behavior
5. Include error messages and console logs
6. Provide code snippets showing the issue

### Minimal Reproduction Template

```javascript
import * as THREE from 'three';

// Scene setup
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Add your problematic code here
const geometry = new THREE.BoxGeometry();
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

camera.position.z = 5;

function animate() {
  requestAnimationFrame(animate);
  mesh.rotation.x += 0.01;
  mesh.rotation.y += 0.01;
  renderer.render(scene, camera);
}

animate();
```

---

## Troubleshooting Checklist

Use this checklist when debugging Three.js issues:

### General
- [ ] Check browser console for errors
- [ ] Verify Three.js version compatibility
- [ ] Test in different browsers
- [ ] Check network tab for failed requests
- [ ] Verify WebGL is supported

### Rendering
- [ ] Camera is positioned correctly
- [ ] Scene has lighting
- [ ] Objects are added to scene
- [ ] Materials are not transparent/invisible
- [ ] Geometry has vertices and faces
- [ ] Camera near/far planes are appropriate

### Loading
- [ ] File paths are correct
- [ ] CORS is configured properly
- [ ] Files exist and are accessible
- [ ] File formats are supported
- [ ] Check network tab for 404 errors

### Performance
- [ ] Monitor FPS with stats
- [ ] Check memory usage
- [ ] Profile with DevTools
- [ ] Reduce polygon count
- [ ] Disable unnecessary features
- [ ] Use LOD for complex scenes

### Animation
- [ ] Use delta time for frame-rate independence
- [ ] Update animation mixer in loop
- [ ] Verify animation clips exist
- [ ] Check animation speed values

### Controls
- [ ] Controls updated in animation loop
- [ ] Event listeners attached
- [ ] Camera aspect ratio updated on resize
- [ ] No conflicting control systems

### Mobile
- [ ] Test on actual mobile device
- [ ] Reduce quality settings
- [ ] Disable expensive features
- [ ] Implement touch controls
- [ ] Monitor battery usage

---

## Summary

This troubleshooting guide covers the most common Three.js issues and their solutions. When encountering problems:

1. Identify the symptom category
2. Check the solutions provided
3. Use the debugging tools to investigate
4. Refer to the checklist for systematic debugging
5. Search official resources if needed

Remember to always check the browser console first, use proper error handling, and test thoroughly across different devices and browsers.
