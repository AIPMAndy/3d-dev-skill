# Three.js Best Practices Guide

A comprehensive guide to optimizing Three.js applications for performance, maintainability, and scalability.

## Performance Optimization

### Geometry Optimization

Reuse geometries instead of creating new ones for identical meshes:

```javascript
// Bad: Creating geometry for each mesh
const meshes = [];
for (let i = 0; i < 1000; i++) {
  const geometry = new THREE.BoxGeometry(1, 1, 1);
  const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
  const mesh = new THREE.Mesh(geometry, material);
  meshes.push(mesh);
}

// Good: Reuse geometry
const geometry = new THREE.BoxGeometry(1, 1, 1);
const meshes = [];
for (let i = 0; i < 1000; i++) {
  const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
  const mesh = new THREE.Mesh(geometry, material);
  meshes.push(mesh);
}
```

Use BufferGeometry for better performance:

```javascript
// Good: BufferGeometry with indexed vertices
const geometry = new THREE.BufferGeometry();
const vertices = new Float32Array([
  -1, -1, 0,
   1, -1, 0,
   1,  1, 0,
  -1,  1, 0
]);
const indices = new Uint16Array([0, 1, 2, 0, 2, 3]);

geometry.setAttribute('position', new THREE.BufferAttribute(vertices, 3));
geometry.setIndex(new THREE.BufferAttribute(indices, 1));
```

Optimize vertex count and use LOD (Level of Detail):

```javascript
// Good: LOD implementation
const lod = new THREE.LOD();
const highPoly = new THREE.Mesh(complexGeometry, material);
const lowPoly = new THREE.Mesh(simplifiedGeometry, material);

lod.addLevel(highPoly, 0);
lod.addLevel(lowPoly, 100);
scene.add(lod);
```

### Material Optimization

Reuse materials across multiple meshes:

```javascript
// Bad: Creating material for each mesh
const meshes = [];
for (let i = 0; i < 1000; i++) {
  const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
  const mesh = new THREE.Mesh(geometry, material);
  meshes.push(mesh);
}

// Good: Reuse material
const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
const meshes = [];
for (let i = 0; i < 1000; i++) {
  const mesh = new THREE.Mesh(geometry, material);
  meshes.push(mesh);
}
```

Use InstancedMesh for rendering many identical objects:

```javascript
// Good: InstancedMesh for 10,000 cubes
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
const count = 10000;
const instancedMesh = new THREE.InstancedMesh(geometry, material, count);

const dummy = new THREE.Object3D();
for (let i = 0; i < count; i++) {
  dummy.position.set(
    Math.random() * 100 - 50,
    Math.random() * 100 - 50,
    Math.random() * 100 - 50
  );
  dummy.updateMatrix();
  instancedMesh.setMatrixAt(i, dummy.matrix);
}
instancedMesh.instanceMatrix.needsUpdate = true;
scene.add(instancedMesh);
```

Choose appropriate material types:

```javascript
// Performance ranking (fastest to slowest):
// 1. MeshBasicMaterial - no lighting
// 2. MeshLambertMaterial - simple lighting
// 3. MeshPhongMaterial - better lighting
// 4. MeshStandardMaterial - physically based
// 5. MeshPhysicalMaterial - most features

// Use MeshBasicMaterial for UI elements
const uiMaterial = new THREE.MeshBasicMaterial({ color: 0xff0000 });

// Use MeshStandardMaterial for realistic scenes
const sceneMaterial = new THREE.MeshStandardMaterial({
  color: 0xff0000,
  metalness: 0.5,
  roughness: 0.5
});
```

### Rendering Optimization

Enable frustum culling (enabled by default):

```javascript
// Good: Frustum culling is automatic
// Only objects within camera view are rendered
camera.updateMatrixWorld();
renderer.render(scene, camera);
```

Use occlusion culling for complex scenes:

```javascript
// Good: Manual occlusion culling
const occlusionQuery = renderer.extensions.get('OES_query_object_EXT');
if (occlusionQuery) {
  // Implement occlusion queries for advanced culling
}
```

Optimize shadow rendering:

```javascript
// Bad: Expensive shadow setup
const light = new THREE.DirectionalLight(0xffffff, 1);
light.shadow.mapSize.width = 4096;
light.shadow.mapSize.height = 4096;
light.shadow.camera.far = 10000;
scene.add(light);

// Good: Balanced shadow setup
const light = new THREE.DirectionalLight(0xffffff, 1);
light.shadow.mapSize.width = 1024;
light.shadow.mapSize.height = 1024;
light.shadow.camera.far = 100;
light.shadow.bias = -0.0001;
scene.add(light);
```

Use appropriate render target sizes:

```javascript
// Good: Responsive render target
const width = window.innerWidth;
const height = window.innerHeight;
const renderTarget = new THREE.WebGLRenderTarget(width, height, {
  format: THREE.RGBAFormat,
  type: THREE.UnsignedByteType
});
```

### Texture Optimization

Use compressed textures:

```javascript
// Good: Load compressed texture
const loader = new THREE.KTXLoader();
const texture = await loader.loadAsync('texture.ktx');
const material = new THREE.MeshStandardMaterial({ map: texture });
```

Optimize texture size and format:

```javascript
// Good: Appropriately sized textures
const textureLoader = new THREE.TextureLoader();
const texture = await textureLoader.loadAsync('texture.jpg');

// Set appropriate filtering
texture.minFilter = THREE.LinearFilter;
texture.magFilter = THREE.LinearFilter;

// Disable mipmaps if not needed
texture.generateMipmaps = false;

// Set appropriate wrapping
texture.wrapS = THREE.ClampToEdgeWrapping;
texture.wrapT = THREE.ClampToEdgeWrapping;
```

Use texture atlasing:

```javascript
// Good: Texture atlas reduces draw calls
const atlasTexture = new THREE.TextureLoader().load('atlas.png');
const geometry = new THREE.PlaneGeometry(1, 1);

// UV coordinates point to specific region in atlas
const uvAttribute = geometry.getAttribute('uv');
// Modify UVs to point to atlas region
```

### Animation Optimization

Use requestAnimationFrame:

```javascript
// Good: Efficient animation loop
function animate() {
  requestAnimationFrame(animate);
  
  // Update scene
  mesh.rotation.x += 0.01;
  mesh.rotation.y += 0.01;
  
  renderer.render(scene, camera);
}
animate();
```

Cache frequently accessed values:

```javascript
// Bad: Recalculating in loop
function animate() {
  requestAnimationFrame(animate);
  
  for (let i = 0; i < meshes.length; i++) {
    meshes[i].rotation.x = Math.sin(Date.now() * 0.001) * Math.PI;
  }
  
  renderer.render(scene, camera);
}

// Good: Cache calculations
let time = 0;
function animate(deltaTime) {
  requestAnimationFrame(animate);
  time += deltaTime;
  
  const rotation = Math.sin(time * 0.001) * Math.PI;
  for (let i = 0; i < meshes.length; i++) {
    meshes[i].rotation.x = rotation;
  }
  
  renderer.render(scene, camera);
}
```

Use THREE.Clock for delta time:

```javascript
// Good: Consistent animation timing
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  const deltaTime = clock.getDelta();
  
  mesh.position.x += speed * deltaTime;
  
  renderer.render(scene, camera);
}
animate();
```

## Mobile Optimization

### Device Detection

Detect mobile devices and adjust quality:

```javascript
// Good: Mobile detection and quality adjustment
const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);

let renderScale = 1;
let shadowMapSize = 1024;
let maxLights = 4;

if (isMobile) {
  renderScale = 0.75;
  shadowMapSize = 512;
  maxLights = 2;
}

const renderer = new THREE.WebGLRenderer({ antialias: !isMobile });
renderer.setPixelRatio(window.devicePixelRatio * renderScale);
renderer.setSize(window.innerWidth, window.innerHeight);
```

### Performance Scaling

Implement quality levels:

```javascript
// Good: Quality level system
const qualityLevels = {
  low: {
    shadowMapSize: 512,
    maxLights: 1,
    antialias: false,
    pixelRatio: 1
  },
  medium: {
    shadowMapSize: 1024,
    maxLights: 2,
    antialias: true,
    pixelRatio: 1
  },
  high: {
    shadowMapSize: 2048,
    maxLights: 4,
    antialias: true,
    pixelRatio: window.devicePixelRatio
  }
};

function setQualityLevel(level) {
  const config = qualityLevels[level];
  renderer.setPixelRatio(config.pixelRatio);
  // Apply other settings...
}
```

### Touch Input Handling

Implement touch controls efficiently:

```javascript
// Good: Efficient touch handling
let touchStartX = 0;
let touchStartY = 0;

document.addEventListener('touchstart', (e) => {
  touchStartX = e.touches[0].clientX;
  touchStartY = e.touches[0].clientY;
}, { passive: true });

document.addEventListener('touchmove', (e) => {
  const deltaX = e.touches[0].clientX - touchStartX;
  const deltaY = e.touches[0].clientY - touchStartY;
  
  camera.rotation.y += deltaX * 0.01;
  camera.rotation.x += deltaY * 0.01;
}, { passive: true });
```

## Memory Management

### Proper Disposal

Dispose of geometries and materials:

```javascript
// Good: Proper cleanup
function removeObject(mesh) {
  scene.remove(mesh);
  
  if (mesh.geometry) {
    mesh.geometry.dispose();
  }
  
  if (mesh.material) {
    if (Array.isArray(mesh.material)) {
      mesh.material.forEach(m => m.dispose());
    } else {
      mesh.material.dispose();
    }
  }
}
```

Dispose of textures:

```javascript
// Good: Texture cleanup
function removeTexture(texture) {
  if (texture) {
    texture.dispose();
  }
}

// When changing scenes
function clearScene() {
  scene.traverse((child) => {
    if (child.geometry) child.geometry.dispose();
    if (child.material) {
      if (Array.isArray(child.material)) {
        child.material.forEach(m => m.dispose());
      } else {
        child.material.dispose();
      }
    }
    if (child.texture) child.texture.dispose();
  });
  
  scene.clear();
}
```

### Texture Memory Management

Monitor and limit texture memory:

```javascript
// Good: Texture memory tracking
class TextureManager {
  constructor(maxMemoryMB = 256) {
    this.maxMemory = maxMemoryMB * 1024 * 1024;
    this.currentMemory = 0;
    this.textures = [];
  }
  
  addTexture(texture) {
    const size = texture.image.width * texture.image.height * 4;
    if (this.currentMemory + size > this.maxMemory) {
      this.evictOldest();
    }
    this.currentMemory += size;
    this.textures.push({ texture, size, timestamp: Date.now() });
  }
  
  evictOldest() {
    if (this.textures.length > 0) {
      const oldest = this.textures.shift();
      oldest.texture.dispose();
      this.currentMemory -= oldest.size;
    }
  }
}
```

### Object Pooling

Reuse objects instead of creating/destroying:

```javascript
// Good: Object pooling for particles
class ParticlePool {
  constructor(size) {
    this.pool = [];
    this.active = [];
    
    for (let i = 0; i < size; i++) {
      const particle = new THREE.Mesh(
        new THREE.SphereGeometry(0.1, 8, 8),
        new THREE.MeshBasicMaterial({ color: 0xff0000 })
      );
      particle.active = false;
      this.pool.push(particle);
    }
  }
  
  get() {
    if (this.pool.length > 0) {
      const particle = this.pool.pop();
      particle.active = true;
      this.active.push(particle);
      return particle;
    }
    return null;
  }
  
  release(particle) {
    particle.active = false;
    this.active.splice(this.active.indexOf(particle), 1);
    this.pool.push(particle);
  }
}
```

## Responsive Design

### Window Resize Handling

Handle window resizing efficiently:

```javascript
// Good: Debounced resize handler
let resizeTimeout;

window.addEventListener('resize', () => {
  clearTimeout(resizeTimeout);
  resizeTimeout = setTimeout(() => {
    const width = window.innerWidth;
    const height = window.innerHeight;
    
    camera.aspect = width / height;
    camera.updateProjectionMatrix();
    
    renderer.setSize(width, height);
  }, 250);
});
```

### Aspect Ratio Management

Maintain correct aspect ratio:

```javascript
// Good: Aspect ratio handling
function onWindowResize() {
  const width = window.innerWidth;
  const height = window.innerHeight;
  const aspect = width / height;
  
  camera.aspect = aspect;
  camera.updateProjectionMatrix();
  
  renderer.setSize(width, height);
  
  // Update render target if using post-processing
  if (renderTarget) {
    renderTarget.setSize(width, height);
  }
}

window.addEventListener('resize', onWindowResize);
```

### Fullscreen Support

Implement fullscreen functionality:

```javascript
// Good: Fullscreen implementation
function toggleFullscreen() {
  if (!document.fullscreenElement) {
    renderer.domElement.requestFullscreen().catch(err => {
      console.error(`Error attempting to enable fullscreen: ${err.message}`);
    });
  } else {
    document.exitFullscreen();
  }
}

document.addEventListener('fullscreenchange', () => {
  const width = window.innerWidth;
  const height = window.innerHeight;
  
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  renderer.setSize(width, height);
});
```

## Common Patterns

### Scene Setup

Standard scene initialization:

```javascript
// Good: Complete scene setup
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x000000);
scene.fog = new THREE.Fog(0x000000, 100, 1000);

const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  1000
);
camera.position.z = 5;

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(window.devicePixelRatio);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);
```

### Lighting Setup

Efficient lighting configuration:

```javascript
// Good: Balanced lighting
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
directionalLight.position.set(10, 10, 10);
directionalLight.castShadow = true;
directionalLight.shadow.mapSize.width = 1024;
directionalLight.shadow.mapSize.height = 1024;
directionalLight.shadow.camera.far = 100;
scene.add(directionalLight);

const pointLight = new THREE.PointLight(0xff0000, 1, 100);
pointLight.position.set(0, 5, 0);
scene.add(pointLight);
```

### Camera Controls

Implement smooth camera controls:

```javascript
// Good: Smooth camera movement
class CameraController {
  constructor(camera) {
    this.camera = camera;
    this.targetPosition = camera.position.clone();
    this.speed = 0.1;
  }
  
  moveTo(x, y, z) {
    this.targetPosition.set(x, y, z);
  }
  
  update() {
    this.camera.position.lerp(this.targetPosition, this.speed);
  }
}
```

## Debugging Tips

### Performance Monitoring

Monitor frame rate and performance:

```javascript
// Good: FPS counter
class FPSMonitor {
  constructor() {
    this.frames = 0;
    this.lastTime = performance.now();
    this.fps = 0;
  }
  
  update() {
    this.frames++;
    const currentTime = performance.now();
    
    if (currentTime >= this.lastTime + 1000) {
      this.fps = this.frames;
      this.frames = 0;
      this.lastTime = currentTime;
      console.log(`FPS: ${this.fps}`);
    }
  }
}

const fpsMonitor = new FPSMonitor();

function animate() {
  requestAnimationFrame(animate);
  fpsMonitor.update();
  renderer.render(scene, camera);
}
```

### WebGL Information

Check WebGL capabilities:

```javascript
// Good: WebGL capability detection
const canvas = document.createElement('canvas');
const gl = canvas.getContext('webgl2') || canvas.getContext('webgl');
const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');

if (debugInfo) {
  console.log('Vendor:', gl.getParameter(debugInfo.UNMASKED_VENDOR_WEBGL));
  console.log('Renderer:', gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL));
}

console.log('Max Texture Size:', gl.getParameter(gl.MAX_TEXTURE_SIZE));
console.log('Max Renderbuffer Size:', gl.getParameter(gl.MAX_RENDERBUFFER_SIZE));
```

### Visual Debugging

Use helpers for debugging:

```javascript
// Good: Debug helpers
const gridHelper = new THREE.GridHelper(100, 10);
scene.add(gridHelper);

const axesHelper = new THREE.AxesHelper(5);
scene.add(axesHelper);

const boundingBoxHelper = new THREE.BoxHelper(mesh, 0x00ff00);
scene.add(boundingBoxHelper);

// Wireframe mode
const wireframeHelper = new THREE.WireframeGeometry(geometry);
const line = new THREE.LineSegments(wireframeHelper, new THREE.LineBasicMaterial({ color: 0xff0000 }));
scene.add(line);
```

## Security Considerations

### Input Validation

Validate user input:

```javascript
// Good: Input validation
function parseUserInput(input) {
  if (typeof input !== 'string') {
    throw new Error('Input must be a string');
  }
  
  if (input.length > 1000) {
    throw new Error('Input too long');
  }
  
  // Sanitize input
  const sanitized = input.replace(/[<>]/g, '');
  return sanitized;
}
```

### Resource Limits

Enforce resource limits:

```javascript
// Good: Resource limiting
class ResourceLimiter {
  constructor(maxMeshes = 10000, maxTextures = 100) {
    this.maxMeshes = maxMeshes;
    this.maxTextures = maxTextures;
    this.meshCount = 0;
    this.textureCount = 0;
  }
  
  canAddMesh() {
    return this.meshCount < this.maxMeshes;
  }
  
  canAddTexture() {
    return this.textureCount < this.maxTextures;
  }
  
  addMesh() {
    if (!this.canAddMesh()) {
      throw new Error('Mesh limit exceeded');
    }
    this.meshCount++;
  }
  
  addTexture() {
    if (!this.canAddTexture()) {
      throw new Error('Texture limit exceeded');
    }
    this.textureCount++;
  }
}
```

### Safe External Data Loading

Load external data safely:

```javascript
// Good: Safe data loading
async function loadModelSafely(url) {
  try {
    // Validate URL
    const urlObj = new URL(url);
    if (!['https:', 'http:'].includes(urlObj.protocol)) {
      throw new Error('Invalid protocol');
    }
    
    // Load with timeout
    const controller = new AbortController();
    const timeout = setTimeout(() => controller.abort(), 30000);
    
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeout);
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Failed to load model:', error);
    return null;
  }
}
```

## Summary and Checklist

### Performance Checklist

- [ ] Reuse geometries and materials
- [ ] Use InstancedMesh for many identical objects
- [ ] Optimize shadow rendering
- [ ] Use appropriate texture sizes and formats
- [ ] Implement LOD for complex models
- [ ] Cache frequently accessed values
- [ ] Use requestAnimationFrame for animations
- [ ] Monitor frame rate and performance
- [ ] Dispose of unused resources
- [ ] Implement object pooling for dynamic objects

### Mobile Optimization Checklist

- [ ] Detect mobile devices
- [ ] Reduce render scale on mobile
- [ ] Limit shadow map size
- [ ] Reduce number of lights
- [ ] Implement touch controls
- [ ] Test on actual devices
- [ ] Monitor memory usage
- [ ] Optimize texture sizes
- [ ] Use appropriate quality levels
- [ ] Handle device orientation changes

### Memory Management Checklist

- [ ] Dispose geometries when removing meshes
- [ ] Dispose materials when removing meshes
- [ ] Dispose textures when no longer needed
- [ ] Implement texture memory limits
- [ ] Use object pooling for frequently created objects
- [ ] Monitor memory usage
- [ ] Clear scenes properly
- [ ] Avoid memory leaks in event listeners
- [ ] Profile memory usage regularly
- [ ] Test with memory profiler

### Responsive Design Checklist

- [ ] Handle window resize events
- [ ] Update camera aspect ratio
- [ ] Update renderer size
- [ ] Debounce resize handlers
- [ ] Support fullscreen mode
- [ ] Test on multiple screen sizes
- [ ] Handle device pixel ratio
- [ ] Maintain aspect ratio
- [ ] Test on mobile devices
- [ ] Verify performance on different devices

### General Best Practices

- [ ] Use WebGL extensions when available
- [ ] Implement error handling
- [ ] Validate user input
- [ ] Enforce resource limits
- [ ] Use appropriate lighting
- [ ] Optimize draw calls
- [ ] Profile regularly
- [ ] Test on target devices
- [ ] Document code
- [ ] Keep dependencies updated
