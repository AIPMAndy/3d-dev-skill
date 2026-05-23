# Dragonir/3D Creative Patterns & Techniques

## Overview

[Dragonir/3D](https://github.com/dragonir/3d) is a popular Three.js-based 3D visualization library with 2.8k+ GitHub stars. It provides a collection of creative 3D effects, interactive patterns, and performance-optimized techniques for web-based 3D graphics. The repository showcases modern WebGL capabilities through practical, production-ready examples that balance visual appeal with performance.

Key strengths:
- Extensive collection of interactive 3D effects
- Well-documented code examples
- Performance-conscious implementations
- Modern Three.js patterns and best practices
- Real-world use cases (data visualization, product showcases, interactive experiences)

---

## Pattern 1: Mouse-Following Effect

Track mouse movement to control 3D object rotation and position in real-time.

```javascript
import * as THREE from 'three';

class MouseFollower {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.mouse = new THREE.Vector2();
    this.targetRotation = new THREE.Vector2();
    
    // Create a cube to follow mouse
    const geometry = new THREE.BoxGeometry(1, 1, 1);
    const material = new THREE.MeshPhongMaterial({ color: 0x00ff00 });
    this.mesh = new THREE.Mesh(geometry, material);
    this.scene.add(this.mesh);
    
    this.setupEventListeners();
    this.animate();
  }
  
  setupEventListeners() {
    document.addEventListener('mousemove', (e) => {
      this.mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
      this.mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
      this.targetRotation.x = this.mouse.y * Math.PI;
      this.targetRotation.y = this.mouse.x * Math.PI;
    });
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    // Smooth rotation interpolation
    this.mesh.rotation.x += (this.targetRotation.x - this.mesh.rotation.x) * 0.1;
    this.mesh.rotation.y += (this.targetRotation.y - this.mesh.rotation.y) * 0.1;
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Normalized mouse coordinates (-1 to 1)
- Smooth interpolation using lerp (linear interpolation)
- RequestAnimationFrame for smooth 60fps animation

---

## Pattern 2: Scroll-Based Animation

Trigger 3D animations based on scroll position for immersive storytelling.

```javascript
class ScrollAnimation {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.scrollProgress = 0;
    
    // Create animated objects
    this.objects = [];
    for (let i = 0; i < 5; i++) {
      const geometry = new THREE.SphereGeometry(0.5, 32, 32);
      const material = new THREE.MeshStandardMaterial({ 
        color: Math.random() * 0xffffff 
      });
      const mesh = new THREE.Mesh(geometry, material);
      mesh.position.x = (i - 2) * 2;
      this.scene.add(mesh);
      this.objects.push(mesh);
    }
    
    window.addEventListener('scroll', () => this.onScroll());
    this.animate();
  }
  
  onScroll() {
    const scrollHeight = document.documentElement.scrollHeight - window.innerHeight;
    this.scrollProgress = window.scrollY / scrollHeight;
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    this.objects.forEach((obj, i) => {
      obj.rotation.x += 0.01;
      obj.position.y = Math.sin(this.scrollProgress * Math.PI * 2 + i) * 2;
      obj.scale.set(
        1 + Math.sin(this.scrollProgress * Math.PI) * 0.5,
        1 + Math.sin(this.scrollProgress * Math.PI) * 0.5,
        1 + Math.sin(this.scrollProgress * Math.PI) * 0.5
      );
    });
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Scroll event normalization (0 to 1)
- Trigonometric functions for smooth wave animations
- Per-object offset calculations for staggered effects

---

## Pattern 3: Particle Wave Effect

Create dynamic particle systems that respond to audio or user input.

```javascript
class ParticleWave {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.particles = [];
    this.time = 0;
    
    this.createParticles();
    this.animate();
  }
  
  createParticles() {
    const particleCount = 1000;
    const geometry = new THREE.BufferGeometry();
    const positions = new Float32Array(particleCount * 3);
    
    for (let i = 0; i < particleCount; i++) {
      positions[i * 3] = (Math.random() - 0.5) * 20;
      positions[i * 3 + 1] = (Math.random() - 0.5) * 20;
      positions[i * 3 + 2] = (Math.random() - 0.5) * 20;
    }
    
    geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
    
    const material = new THREE.PointsMaterial({
      color: 0x00ffff,
      size: 0.1,
      sizeAttenuation: true
    });
    
    this.points = new THREE.Points(geometry, material);
    this.scene.add(this.points);
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    this.time += 0.01;
    const positions = this.points.geometry.attributes.position.array;
    
    for (let i = 0; i < positions.length; i += 3) {
      const x = positions[i];
      const y = positions[i + 1];
      const z = positions[i + 2];
      
      // Wave effect
      const wave = Math.sin(x * 0.5 + this.time) * 0.5;
      positions[i + 1] = y + wave;
    }
    
    this.points.geometry.attributes.position.needsUpdate = true;
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- BufferGeometry for efficient particle rendering
- Dynamic position updates with needsUpdate flag
- Wave propagation using sine functions

---

## Pattern 4: Glow Effect (Bloom)

Implement post-processing bloom effect for glowing materials.

```javascript
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';

class GlowEffect {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    
    this.setupComposer();
    this.createGlowingObjects();
    this.animate();
  }
  
  setupComposer() {
    this.composer = new EffectComposer(this.renderer);
    this.composer.addPass(new RenderPass(this.scene, this.camera));
    
    const bloomPass = new UnrealBloomPass(
      new THREE.Vector2(window.innerWidth, window.innerHeight),
      1.5,  // strength
      0.4,  // radius
      0.85  // threshold
    );
    this.composer.addPass(bloomPass);
  }
  
  createGlowingObjects() {
    for (let i = 0; i < 5; i++) {
      const geometry = new THREE.IcosahedronGeometry(0.5, 4);
      const material = new THREE.MeshBasicMaterial({
        color: new THREE.Color().setHSL(i / 5, 1, 0.5),
        toneMapped: false
      });
      
      const mesh = new THREE.Mesh(geometry, material);
      mesh.position.x = (i - 2) * 2;
      this.scene.add(mesh);
    }
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    this.composer.render();
  }
}
```

**Key techniques:**
- EffectComposer for post-processing pipeline
- UnrealBloomPass for realistic bloom
- toneMapped: false for HDR colors

---

## Pattern 5: Text 3D

Render 3D text with custom materials and effects.

```javascript
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js';
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js';

class Text3D {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    
    this.loadFont();
  }
  
  loadFont() {
    const fontLoader = new FontLoader();
    fontLoader.load('fonts/helvetiker_regular.typeface.json', (font) => {
      this.createText(font);
      this.animate();
    });
  }
  
  createText(font) {
    const geometry = new TextGeometry('3D TEXT', {
      font: font,
      size: 1,
      height: 0.2,
      curveSegments: 12,
      bevelEnabled: true,
      bevelThickness: 0.03,
      bevelSize: 0.02,
      bevelOffset: 0,
      bevelSegments: 5
    });
    
    geometry.center();
    
    const material = new THREE.MeshPhongMaterial({
      color: 0x00ff00,
      emissive: 0x00aa00,
      shininess: 100
    });
    
    this.textMesh = new THREE.Mesh(geometry, material);
    this.scene.add(this.textMesh);
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    if (this.textMesh) {
      this.textMesh.rotation.x += 0.005;
      this.textMesh.rotation.y += 0.01;
    }
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- TextGeometry for 3D text rendering
- Bevel parameters for depth and realism
- FontLoader for custom fonts

---

## Pattern 6: Environment Map Reflection

Apply realistic reflections using environment maps (IBL).

```javascript
class EnvironmentReflection {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    
    this.loadEnvironmentMap();
    this.createReflectiveObjects();
    this.animate();
  }
  
  loadEnvironmentMap() {
    const textureLoader = new THREE.TextureLoader();
    const envMap = textureLoader.load('textures/environment.hdr');
    envMap.mapping = THREE.EquirectangularReflectionMapping;
    envMap.encoding = THREE.sRGBEncoding;
    
    this.scene.background = envMap;
    this.scene.environment = envMap;
  }
  
  createReflectiveObjects() {
    const objects = [
      { geometry: new THREE.SphereGeometry(0.5, 64, 64), position: [-2, 0, 0] },
      { geometry: new THREE.BoxGeometry(1, 1, 1), position: [0, 0, 0] },
      { geometry: new THREE.TorusGeometry(0.5, 0.2, 16, 100), position: [2, 0, 0] }
    ];
    
    objects.forEach(obj => {
      const material = new THREE.MeshStandardMaterial({
        metalness: 0.9,
        roughness: 0.1,
        envMapIntensity: 1
      });
      
      const mesh = new THREE.Mesh(obj.geometry, material);
      mesh.position.set(...obj.position);
      this.scene.add(mesh);
    });
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- EquirectangularReflectionMapping for HDR environment maps
- MeshStandardMaterial with metalness/roughness
- Environment lighting (IBL - Image-Based Lighting)

---

## Pattern 7: Morphing Geometry

Smoothly transition between different geometries.

```javascript
class MorphingGeometry {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.morphProgress = 0;
    this.morphDirection = 1;
    
    this.createMorphingMesh();
    this.animate();
  }
  
  createMorphingMesh() {
    // Create two geometries
    const geometry1 = new THREE.IcosahedronGeometry(1, 4);
    const geometry2 = new THREE.OctahedronGeometry(1, 4);
    
    // Ensure same vertex count
    const positions1 = geometry1.attributes.position.array;
    const positions2 = geometry2.attributes.position.array;
    
    const geometry = new THREE.BufferGeometry();
    geometry.setAttribute('position', new THREE.BufferAttribute(positions1.slice(), 3));
    geometry.setAttribute('targetPosition', new THREE.BufferAttribute(positions2.slice(), 3));
    
    const material = new THREE.MeshPhongMaterial({
      color: 0xff00ff,
      wireframe: false
    });
    
    this.mesh = new THREE.Mesh(geometry, material);
    this.scene.add(this.mesh);
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    this.morphProgress += 0.01 * this.morphDirection;
    
    if (this.morphProgress >= 1 || this.morphProgress <= 0) {
      this.morphDirection *= -1;
    }
    
    const positions = this.mesh.geometry.attributes.position.array;
    const targetPositions = this.mesh.geometry.attributes.targetPosition.array;
    
    for (let i = 0; i < positions.length; i++) {
      positions[i] = positions[i] * (1 - this.morphProgress) + 
                     targetPositions[i] * this.morphProgress;
    }
    
    this.mesh.geometry.attributes.position.needsUpdate = true;
    this.mesh.rotation.x += 0.005;
    this.mesh.rotation.y += 0.01;
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Dual geometry attributes for morphing
- Linear interpolation between vertex positions
- Continuous animation loop with direction toggle

---

## Pattern 8: Click Ripple Effect

Create interactive ripple effects on click.

```javascript
class ClickRipple {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.ripples = [];
    
    this.createPlane();
    this.setupEventListeners();
    this.animate();
  }
  
  createPlane() {
    const geometry = new THREE.PlaneGeometry(10, 10, 128, 128);
    const material = new THREE.MeshPhongMaterial({
      color: 0x0088ff,
      wireframe: false
    });
    
    this.plane = new THREE.Mesh(geometry, material);
    this.scene.add(this.plane);
    this.originalPositions = geometry.attributes.position.array.slice();
  }
  
  setupEventListeners() {
    document.addEventListener('click', (e) => {
      const mouse = new THREE.Vector2(
        (e.clientX / window.innerWidth) * 2 - 1,
        -(e.clientY / window.innerHeight) * 2 + 1
      );
      
      this.ripples.push({
        position: mouse,
        radius: 0,
        maxRadius: 5,
        strength: 0.5
      });
    });
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    const positions = this.plane.geometry.attributes.position.array;
    positions.set(this.originalPositions);
    
    this.ripples = this.ripples.filter(ripple => {
      ripple.radius += 0.1;
      
      for (let i = 0; i < positions.length; i += 3) {
        const x = positions[i];
        const y = positions[i + 1];
        const dist = Math.sqrt(x * x + y * y);
        
        if (Math.abs(dist - ripple.radius) < 0.5) {
          const wave = Math.sin((dist - ripple.radius) * Math.PI) * ripple.strength;
          positions[i + 2] += wave;
        }
      }
      
      return ripple.radius < ripple.maxRadius;
    });
    
    this.plane.geometry.attributes.position.needsUpdate = true;
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Click event raycasting
- Distance-based wave propagation
- Dynamic ripple lifecycle management

---

## Pattern 9: Loading Progress

Visualize loading progress with animated 3D elements.

```javascript
class LoadingProgress {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.progress = 0;
    
    this.createProgressBar();
    this.animate();
  }
  
  createProgressBar() {
    // Background bar
    const bgGeometry = new THREE.BoxGeometry(4, 0.2, 0.1);
    const bgMaterial = new THREE.MeshBasicMaterial({ color: 0x333333 });
    const bgBar = new THREE.Mesh(bgGeometry, bgMaterial);
    this.scene.add(bgBar);
    
    // Progress bar
    const progressGeometry = new THREE.BoxGeometry(0.1, 0.2, 0.1);
    const progressMaterial = new THREE.MeshBasicMaterial({ color: 0x00ff00 });
    this.progressBar = new THREE.Mesh(progressGeometry, progressMaterial);
    this.progressBar.position.x = -1.95;
    this.scene.add(this.progressBar);
    
    // Percentage text (using canvas texture)
    this.createTextTexture();
  }
  
  createTextTexture() {
    const canvas = document.createElement('canvas');
    canvas.width = 256;
    canvas.height = 64;
    const ctx = canvas.getContext('2d');
    
    const texture = new THREE.CanvasTexture(canvas);
    const material = new THREE.MeshBasicMaterial({ map: texture });
    const geometry = new THREE.PlaneGeometry(2, 0.5);
    this.textMesh = new THREE.Mesh(geometry, material);
    this.textMesh.position.y = -1;
    this.scene.add(this.textMesh);
    
    this.canvas = canvas;
    this.ctx = ctx;
    this.texture = texture;
  }
  
  updateProgress(value) {
    this.progress = Math.min(value, 1);
    
    // Update bar width
    this.progressBar.scale.x = this.progress * 40;
    this.progressBar.position.x = -2 + this.progress * 2;
    
    // Update text
    this.ctx.fillStyle = '#ffffff';
    this.ctx.font = '48px Arial';
    this.ctx.fillText(`${Math.round(this.progress * 100)}%`, 80, 40);
    this.texture.needsUpdate = true;
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    // Simulate loading
    if (this.progress < 1) {
      this.updateProgress(this.progress + 0.005);
    }
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Canvas texture for dynamic text rendering
- Mesh scaling for progress visualization
- Texture needsUpdate flag for canvas changes

---

## Pattern 10: Performance Monitor

Display real-time performance metrics in 3D space.

```javascript
class PerformanceMonitor {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    this.metrics = {
      fps: 0,
      memory: 0,
      renderTime: 0
    };
    
    this.frameCount = 0;
    this.lastTime = performance.now();
    
    this.createMonitorDisplay();
    this.animate();
  }
  
  createMonitorDisplay() {
    const canvas = document.createElement('canvas');
    canvas.width = 512;
    canvas.height = 256;
    
    const texture = new THREE.CanvasTexture(canvas);
    const material = new THREE.MeshBasicMaterial({ map: texture });
    const geometry = new THREE.PlaneGeometry(4, 2);
    
    this.monitorMesh = new THREE.Mesh(geometry, material);
    this.monitorMesh.position.z = 5;
    this.scene.add(this.monitorMesh);
    
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.texture = texture;
  }
  
  updateMetrics() {
    const now = performance.now();
    const delta = now - this.lastTime;
    
    this.frameCount++;
    
    if (delta >= 1000) {
      this.metrics.fps = this.frameCount;
      this.frameCount = 0;
      this.lastTime = now;
    }
    
    if (performance.memory) {
      this.metrics.memory = (performance.memory.usedJSHeapSize / 1048576).toFixed(2);
    }
  }
  
  drawMetrics() {
    this.ctx.fillStyle = '#000000';
    this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);
    
    this.ctx.fillStyle = '#00ff00';
    this.ctx.font = '24px monospace';
    this.ctx.fillText(`FPS: ${this.metrics.fps}`, 20, 40);
    this.ctx.fillText(`Memory: ${this.metrics.memory} MB`, 20, 80);
    this.ctx.fillText(`Triangles: ${this.renderer.info.render.triangles}`, 20, 120);
    
    this.texture.needsUpdate = true;
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    this.updateMetrics();
    this.drawMetrics();
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Performance.now() for precise timing
- Renderer.info for GPU statistics
- Canvas texture updates for dynamic displays

---

## Pattern 11: Dynamic LOD (Level of Detail)

Optimize performance by switching geometry complexity based on distance.

```javascript
class DynamicLOD {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    
    this.createLODObjects();
    this.animate();
  }
  
  createLODObjects() {
    const positions = [
      { x: -5, y: 0, z: 0 },
      { x: 0, y: 0, z: 0 },
      { x: 5, y: 0, z: 0 }
    ];
    
    positions.forEach(pos => {
      const lod = new THREE.LOD();
      
      // High detail (close)
      const highGeometry = new THREE.IcosahedronGeometry(1, 5);
      const material = new THREE.MeshPhongMaterial({ color: 0xff0000 });
      const highMesh = new THREE.Mesh(highGeometry, material);
      lod.addLevel(highMesh, 0);
      
      // Medium detail (medium distance)
      const medGeometry = new THREE.IcosahedronGeometry(1, 3);
      const medMesh = new THREE.Mesh(medGeometry, material);
      lod.addLevel(medMesh, 10);
      
      // Low detail (far)
      const lowGeometry = new THREE.IcosahedronGeometry(1, 1);
      const lowMesh = new THREE.Mesh(lowGeometry, material);
      lod.addLevel(lowMesh, 20);
      
      lod.position.set(pos.x, pos.y, pos.z);
      this.scene.add(lod);
    });
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    // Update LOD based on camera distance
    this.scene.traverse(obj => {
      if (obj instanceof THREE.LOD) {
        obj.update(this.camera);
      }
    });
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- THREE.LOD for automatic level-of-detail switching
- Distance-based geometry swapping
- Automatic update based on camera position

---

## Pattern 12: Screen Space Reflections

Implement reflections using screen space techniques for performance.

```javascript
class ScreenSpaceReflections {
  constructor(scene, camera, renderer) {
    this.scene = scene;
    this.camera = camera;
    this.renderer = renderer;
    
    this.createReflectiveSurface();
    this.setupShaders();
    this.animate();
  }
  
  createReflectiveSurface() {
    const geometry = new THREE.PlaneGeometry(10, 10, 64, 64);
    
    const material = new THREE.ShaderMaterial({
      uniforms: {
        tDiffuse: { value: null },
        tNormal: { value: null },
        uTime: { value: 0 }
      },
      vertexShader: `
        varying vec2 vUv;
        varying vec3 vNormal;
        
        void main() {
          vUv = uv;
          vNormal = normalize(normalMatrix * normal);
          gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
        }
      `,
      fragmentShader: `
        uniform sampler2D tDiffuse;
        uniform float uTime;
        varying vec2 vUv;
        varying vec3 vNormal;
        
        void main() {
          vec3 normal = normalize(vNormal);
          vec2 reflectUv = vUv + normal.xy * 0.1;
          
          vec4 reflectedColor = texture2D(tDiffuse, reflectUv);
          vec4 baseColor = vec4(0.2, 0.4, 0.8, 1.0);
          
          gl_FragColor = mix(baseColor, reflectedColor, 0.5);
        }
      `
    });
    
    this.mesh = new THREE.Mesh(geometry, material);
    this.scene.add(this.mesh);
  }
  
  setupShaders() {
    // Render scene to texture for reflection
    this.renderTarget = new THREE.WebGLRenderTarget(
      window.innerWidth,
      window.innerHeight
    );
  }
  
  animate() {
    requestAnimationFrame(() => this.animate());
    
    // Update shader uniforms
    this.mesh.material.uniforms.uTime.value += 0.016;
    
    this.renderer.render(this.scene, this.camera);
  }
}
```

**Key techniques:**
- Custom ShaderMaterial for screen space effects
- Render targets for texture-based reflections
- Normal mapping for reflection direction

---

## Summary: Key Patterns & Best Practices

### Common Themes Across Patterns

1. **Performance Optimization**
   - Use BufferGeometry for large datasets
   - Implement LOD systems for complex scenes
   - Leverage post-processing selectively
   - Monitor GPU memory and frame rates

2. **Interactivity**
   - Smooth interpolation for responsive controls
   - Event-driven updates (mouse, scroll, click)
   - Normalized coordinate systems
   - Raycasting for precise interactions

3. **Visual Effects**
   - Combine multiple techniques (bloom + reflections)
   - Use shader materials for custom effects
   - Leverage environment maps for realism
   - Apply post-processing for polish

4. **Animation Techniques**
   - RequestAnimationFrame for smooth 60fps
   - Trigonometric functions for natural motion
   - Lerp/interpolation for smooth transitions
   - Time-based animations for consistency

### Best Practices

- **Always normalize user input** (mouse coordinates, scroll values)
- **Use BufferAttribute.needsUpdate** when modifying geometry
- **Implement proper cleanup** in destructors (dispose geometries, materials)
- **Profile before optimizing** (use Performance Monitor pattern)
- **Combine patterns** for richer experiences (scroll + particles + bloom)
- **Test on target devices** (mobile performance differs significantly)
- **Use appropriate material types** (Basic for UI, Standard for realism, Shader for custom)

### Performance Considerations

- Particle systems: Use Points instead of individual meshes
- Text rendering: Use canvas textures or pre-rendered atlases
- Reflections: Prefer screen-space over cube maps for performance
- Animations: Use GPU-based transforms when possible
- Memory: Reuse geometries and materials across similar objects

These patterns form the foundation of modern web-based 3D experiences and can be combined and extended for virtually any interactive visualization need.
