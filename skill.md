# 3D Dev Skill

A lightweight 3D development assistant for Claude Code that helps developers quickly generate 3D scene code and process 3D assets.

## Skill Identity

**Name**: 3D Dev Skill  
**Version**: 1.0.0  
**Author**: Andy  
**Category**: Development Tools  
**Engine Support**: Three.js (Phase 1)

## When to Use This Skill

Trigger this skill when the user:
- Asks to create a 3D scene or visualization
- Mentions Three.js, WebGL, or 3D graphics
- Requests 3D model conversion or asset processing
- Needs help with 3D web development
- Says phrases like:
  - "Create a 3D scene with..."
  - "Generate Three.js code for..."
  - "Convert [file] to GLTF"
  - "Show me a 3D example"
  - "Help me with Three.js"

## Core Capabilities

### 1. Scene Generation
Generate complete, working Three.js scenes from natural language descriptions.

**Supported Scene Types**:
- **Basic Scene**: Static geometry with lighting and camera
- **Animated Scene**: Objects with rotation, movement, or morphing
- **Interactive Scene**: Mouse/keyboard controls, click interactions

### 2. Asset Processing
Convert and optimize 3D models using industry-standard tools.

**Supported Conversions**:
- OBJ → GLTF/GLB
- FBX → GLTF/GLB
- GLTF ↔ GLB
- Model optimization and compression

### 3. Best Practices
Provide optimization tips, performance patterns, and common solutions.

## Workflow Instructions

### Workflow 1: Generate Basic Scene

**Trigger**: User asks for a simple 3D scene

**Steps**:
1. Confirm scene requirements (geometry, lighting, camera)
2. Select appropriate template from `templates/threejs/`
3. Customize template with user parameters
4. Write complete HTML file to user's location
5. Provide preview command: `python -m http.server 8000`
6. Suggest optimizations from `references/best-practices.md`

**Example**:
```
User: "Create a rotating cube with lighting"
Assistant: 
  1. Uses templates/threejs/animated-scene.html
  2. Customizes with cube geometry and rotation animation
  3. Writes to rotating-cube.html
  4. Provides: "Open http://localhost:8000/rotating-cube.html"
```

### Workflow 2: Generate Interactive Scene

**Trigger**: User asks for interactive 3D scene

**Steps**:
1. Confirm interaction type (mouse, keyboard, click)
2. Use `templates/threejs/interactive-scene.html`
3. Add OrbitControls or custom interaction handlers
4. Include event listeners and interaction logic
5. Write file and provide preview command
6. Suggest enhancements (raycasting, physics)

**Example**:
```
User: "Create an interactive sphere I can rotate with mouse"
Assistant:
  1. Uses templates/threejs/interactive-scene.html
  2. Adds OrbitControls for mouse interaction
  3. Writes to interactive-sphere.html
  4. Suggests: "Try adding damping for smoother rotation"
```

### Workflow 3: Convert 3D Asset

**Trigger**: User asks to convert 3D model format

**Steps**:
1. Verify input file exists using Bash tool
2. Check file format and select conversion tool
3. Run conversion via npx (no installation needed)
4. Verify output file created
5. Suggest optimization options from `references/asset-pipeline.md`

**Example**:
```
User: "Convert model.obj to GLTF"
Assistant:
  1. Checks model.obj exists
  2. Runs: npx obj2gltf -i model.obj -o model.gltf
  3. Verifies model.gltf created
  4. Suggests: "Compress with: npx gltf-pipeline -i model.gltf -o model-compressed.gltf -d"
```

### Workflow 4: Provide Best Practices

**Trigger**: User asks for optimization or best practices

**Steps**:
1. Identify topic (performance, mobile, memory, etc.)
2. Read relevant section from `references/best-practices.md`
3. Provide specific, actionable recommendations
4. Show code examples from `examples/dragonir-patterns.md`
5. Offer to implement optimizations in their code

## Template Selection Logic

**Decision Tree**:
```
User request
├─ Static scene? → templates/threejs/basic-scene.html
├─ Animated scene? → templates/threejs/animated-scene.html
├─ Interactive scene? → templates/threejs/interactive-scene.html
└─ React component? → templates/threejs/react-component.tsx
```

## Asset Processing Commands

### OBJ to GLTF
```bash
npx obj2gltf -i input.obj -o output.gltf
```

### GLTF to GLB
```bash
npx gltf-pipeline -i input.gltf -o output.glb
```

### GLTF Optimization
```bash
npx gltf-pipeline -i input.gltf -o output.gltf -d
```

### Advanced Processing
```bash
npx gltf-transform optimize input.gltf output.gltf
```

## Error Handling

### Missing File
```
Error: Input file not found
Action: Verify file path and try again
```

### Unsupported Format
```
Error: Format not supported
Action: Suggest conversion path (e.g., FBX → OBJ → GLTF)
```

### Tool Not Available
```
Error: npx command failed
Action: Provide manual installation: npm install -g [tool]
```

## Integration with Claude Code

### File Operations
- Use Write tool to create HTML/JS files
- Use Read tool to check existing code
- Use Edit tool to modify templates

### Command Execution
- Use Bash tool for asset conversion
- Verify commands before execution
- Check output files after processing

### Project Detection
- Check for package.json to detect project type
- Look for React/Vue imports
- Match existing code style

## Quality Standards

### Generated Code Must:
- Be complete and runnable
- Include proper error handling
- Have responsive canvas sizing
- Clean up resources on unmount
- Follow Three.js best practices
- Include helpful comments

### Asset Processing Must:
- Verify input file exists
- Check output file created
- Provide clear error messages
- Suggest next steps

## References

- Templates: `templates/threejs/`
- Best Practices: `references/best-practices.md`
- Components: `references/components-library.md`
- Asset Pipeline: `references/asset-pipeline.md`
- Examples: `examples/dragonir-patterns.md`
