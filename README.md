# 3D Dev Skill for Claude Code

A lightweight 3D development assistant skill that helps developers quickly generate 3D scene code and process 3D assets.

## Features

- **Quick Scene Generation**: Generate working Three.js scenes from natural language descriptions
- **Multiple Templates**: Basic, animated, and interactive scene templates
- **Best Practices**: Built-in optimization tips and common patterns
- **Asset Processing**: Convert between 3D formats (OBJ → GLTF, etc.)

## Installation

1. Clone this repository to your Claude Code skills directory:
```bash
# TODO: Update this URL after creating the GitHub repository
git clone https://github.com/aipmAndy/3d-dev-skill.git ~/.openclaw/skills/3d-dev-skill
```

2. The skill will be automatically available in Claude Code

## Usage

Trigger the skill with natural language:

- "Create a rotating cube with lighting"
- "Generate a Three.js scene with a textured sphere"
- "Show me an interactive 3D scene"
- "Convert model.obj to GLTF"

## Structure

```
3d-dev-skill/
├── skill.md                    # Main skill instructions
├── templates/                  # Code templates
│   └── threejs/               # Three.js templates
├── references/                 # Documentation
│   ├── best-practices.md
│   ├── components-library.md
│   ├── asset-pipeline.md
│   └── troubleshooting.md
└── examples/                   # Reference implementations
    └── dragonir-patterns.md
```

## Examples

### Generate a Basic Scene
```
User: "Create a rotating cube"
Skill: Generates complete HTML file with Three.js scene
```

### Convert 3D Model
```
User: "Convert model.obj to GLTF"
Skill: Runs obj2gltf and outputs model.gltf
```

## Requirements

External tools (invoked via npx, no installation needed):
- `obj2gltf` - OBJ to GLTF conversion
- `gltf-pipeline` - GLTF optimization
- `@gltf-transform/cli` - Advanced GLTF processing

## License

MIT License - see LICENSE file for details

## Contributing

Contributions welcome! Please open an issue or PR.

## Credits

Inspired by:
- [dragonir/3d](https://github.com/dragonir/3d) - Three.js creative demos
- [playcanvas/supersplat](https://github.com/playcanvas/supersplat) - 3D Gaussian Splat editor
- [3DCellForge](https://github.com/3DCellForge) - AI-powered 3D generation

## Author

Andy ([@aipmAndy](https://github.com/aipmAndy))
