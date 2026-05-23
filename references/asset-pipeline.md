# Asset Pipeline Documentation

A comprehensive guide for converting, optimizing, and processing 3D assets for web and real-time applications.

## Table of Contents

1. [Supported Formats](#supported-formats)
2. [Conversion Commands](#conversion-commands)
3. [Optimization Techniques](#optimization-techniques)
4. [Validation](#validation)
5. [Workflow Examples](#workflow-examples)
6. [Texture Processing](#texture-processing)
7. [Model Inspection](#model-inspection)
8. [Performance Guidelines](#performance-guidelines)
9. [Troubleshooting](#troubleshooting)
10. [Tools Reference](#tools-reference)
11. [Quick Reference](#quick-reference)

## Supported Formats

### Input Formats

- **OBJ** - Wavefront OBJ (geometry + materials)
- **FBX** - Autodesk FBX (rigged models, animations)
- **GLTF** - GL Transmission Format (JSON + buffers)
- **GLB** - Binary GLTF (single file)
- **DAE** - COLLADA (interchange format)
- **STL** - Stereolithography (3D printing)
- **USD** - Universal Scene Description (Pixar)

### Output Formats

- **GLTF** - Recommended for web (human-readable)
- **GLB** - Recommended for distribution (single file)
- **USDZ** - Apple AR Quick Look
- **WebP** - Optimized textures
- **KTX2** - GPU-compressed textures

## Conversion Commands

### OBJ to GLTF

Convert Wavefront OBJ to GLTF format with embedded textures:

```bash
# Basic conversion
gltf-transform import model.obj model.gltf

# With texture embedding
gltf-transform import model.obj model.gltf --embed

# Preserve materials
gltf-transform import model.obj model.gltf --embed --keep-materials
```

### GLTF to GLB

Convert GLTF to binary GLB format for distribution:

```bash
# Basic conversion
gltf-transform import model.gltf model.glb

# With compression
gltf-transform import model.gltf model.glb --compress

# Draco compression
gltf-transform import model.gltf model.glb --draco
```

### GLB to GLTF

Convert binary GLB back to human-readable GLTF:

```bash
# Extract to GLTF
gltf-transform export model.glb model.gltf

# With separate textures
gltf-transform export model.glb model.gltf --separate-textures
```

### FBX to GLTF

Convert Autodesk FBX with animations and rigging:

```bash
# Using FBX2glTF
FBX2glTF -i model.fbx -o model.glb

# Preserve animations
FBX2glTF -i model.fbx -o model.glb --animations

# With skeletal data
FBX2glTF -i model.fbx -o model.glb --skins
```

### Batch Conversion

Convert multiple OBJ files to GLB:

```bash
# Convert all OBJ files in directory
for file in *.obj; do
  gltf-transform import "$file" "${file%.obj}.glb" --draco
done

# Convert with progress tracking
find . -name "*.obj" -type f | while read file; do
  echo "Converting: $file"
  gltf-transform import "$file" "${file%.obj}.glb"
done
```

## Optimization Techniques

### Draco Compression

Reduce geometry size by 90% using Draco compression:

```bash
# Apply Draco compression
gltf-transform draco model.gltf model-compressed.glb

# Custom compression settings
gltf-transform draco model.gltf model-compressed.glb \
  --compression-level 7 \
  --quantization-bits 14
```

### Texture Optimization

Optimize textures for web delivery:

```bash
# Convert to WebP
cwebp -q 80 texture.png -o texture.webp

# Batch convert textures
for file in *.png; do
  cwebp -q 80 "$file" -o "${file%.png}.webp"
done

# Resize large textures
convert texture.png -resize 2048x2048 texture-optimized.png

# Create mipmap chain
gltf-transform inspect model.glb | grep -i texture
```

### Mesh Optimization

Reduce polygon count and optimize mesh data:

```bash
# Simplify mesh (50% reduction)
gltf-transform simplify model.gltf model-simplified.glb --ratio 0.5

# Remove unused data
gltf-transform prune model.gltf model-pruned.glb

# Merge meshes
gltf-transform merge model.gltf model-merged.glb
```

### Material Optimization

Optimize material definitions:

```bash
# Remove unused materials
gltf-transform prune model.gltf model-clean.glb

# Unlit materials (faster rendering)
gltf-transform unlit model.gltf model-unlit.glb

# Quantize material properties
gltf-transform quantize model.gltf model-quantized.glb
```

## Validation

### Schema Validation

Validate GLTF/GLB files against specification:

```bash
# Validate GLTF file
gltf-transform validate model.gltf

# Validate GLB file
gltf-transform validate model.glb

# Detailed validation report
gltf-transform validate model.glb --verbose
```

### File Integrity

Check file structure and completeness:

```bash
# Inspect file structure
gltf-transform inspect model.glb

# Check for missing textures
gltf-transform inspect model.glb | grep -i "image\|texture"

# Verify buffer integrity
gltf-transform inspect model.glb | grep -i "buffer"
```

### Performance Metrics

Analyze model performance characteristics:

```bash
# Get file size and stats
ls -lh model.glb
gltf-transform inspect model.glb | head -20

# Count triangles
gltf-transform inspect model.glb | grep -i "primitive"
```

## Workflow Examples

### Workflow 1: Game Asset Pipeline

Convert game model from FBX with animations to optimized GLB:

```bash
# Step 1: Convert FBX to GLB with animations
FBX2glTF -i character.fbx -o character.glb --animations --skins

# Step 2: Validate conversion
gltf-transform validate character.glb

# Step 3: Apply Draco compression
gltf-transform draco character.glb character-compressed.glb \
  --compression-level 7

# Step 4: Optimize textures
for texture in textures/*.png; do
  cwebp -q 80 "$texture" -o "${texture%.png}.webp"
done

# Step 5: Final validation
gltf-transform validate character-compressed.glb
gltf-transform inspect character-compressed.glb
```

### Workflow 2: Web Product Visualization

Convert CAD model to web-ready format with texture optimization:

```bash
# Step 1: Import OBJ with embedded textures
gltf-transform import product.obj product.gltf --embed

# Step 2: Simplify geometry (80% reduction)
gltf-transform simplify product.gltf product-simplified.glb --ratio 0.2

# Step 3: Optimize textures to WebP
for texture in *.png; do
  cwebp -q 75 "$texture" -o "${texture%.png}.webp"
done

# Step 4: Apply compression
gltf-transform draco product-simplified.glb product-final.glb

# Step 5: Verify file size
ls -lh product-final.glb
gltf-transform inspect product-final.glb
```

### Workflow 3: AR Model Preparation

Prepare model for Apple AR Quick Look with USDZ export:

```bash
# Step 1: Convert FBX to GLB
FBX2glTF -i model.fbx -o model.glb

# Step 2: Optimize for mobile
gltf-transform simplify model.glb model-mobile.glb --ratio 0.5

# Step 3: Compress geometry
gltf-transform draco model-mobile.glb model-ar.glb \
  --compression-level 7 \
  --quantization-bits 12

# Step 4: Convert to USDZ (using external tool)
# Note: Requires USD tools or online converter
# gltf2usdz model-ar.glb model-ar.usdz

# Step 5: Validate final model
gltf-transform validate model-ar.glb
gltf-transform inspect model-ar.glb
```

## Texture Processing

### Texture Format Conversion

Convert textures to optimized formats:

```bash
# PNG to WebP (lossy, smaller)
cwebp -q 80 texture.png -o texture.webp

# PNG to WebP (lossless)
cwebp -lossless texture.png -o texture.webp

# Batch conversion with quality settings
for file in *.png; do
  cwebp -q 80 "$file" -o "${file%.png}.webp"
done
```

### Texture Resizing

Resize textures to optimal dimensions:

```bash
# Resize to power-of-two dimensions
convert texture.png -resize 2048x2048 texture-2k.png

# Resize maintaining aspect ratio
convert texture.png -resize 2048x2048\> texture-scaled.png

# Batch resize all textures
for file in *.png; do
  convert "$file" -resize 2048x2048 "optimized/${file}"
done
```

### Texture Compression

Apply GPU compression for real-time rendering:

```bash
# Create KTX2 compressed texture
toktx --t2 texture.png texture.ktx2

# Batch compress textures
for file in *.png; do
  toktx --t2 "$file" "${file%.png}.ktx2"
done
```

### Normal Map Processing

Prepare normal maps for optimal rendering:

```bash
# Verify normal map format
identify -verbose normal.png | grep -i "colorspace\|depth"

# Convert to sRGB if needed
convert normal.png -colorspace sRGB normal-srgb.png

# Optimize normal map
cwebp -q 85 normal.png -o normal.webp
```

## Model Inspection

### Inspect Model Structure

Examine model hierarchy and components:

```bash
# Full model inspection
gltf-transform inspect model.glb

# Check scene hierarchy
gltf-transform inspect model.glb | grep -i "node\|mesh\|scene"

# List all materials
gltf-transform inspect model.glb | grep -i "material"

# Check animations
gltf-transform inspect model.glb | grep -i "animation"
```

### Extract Model Information

Get specific model metadata:

```bash
# Get file size and format info
file model.glb
ls -lh model.glb

# Count meshes and primitives
gltf-transform inspect model.glb | grep -c "mesh"

# Check texture count
gltf-transform inspect model.glb | grep -c "image"
```

### Verify Model Integrity

Ensure model is valid and complete:

```bash
# Run full validation
gltf-transform validate model.glb

# Check for missing references
gltf-transform inspect model.glb | grep -i "null\|undefined"

# Verify buffer alignment
gltf-transform inspect model.glb | grep -i "buffer"
```

## Performance Guidelines

### File Size Targets

Recommended file sizes for different use cases:

- **Web product viewer**: < 5 MB
- **Mobile AR**: < 2 MB
- **Real-time game**: < 10 MB
- **Streaming**: < 1 MB per second

### Optimization Checklist

```bash
# 1. Check initial size
ls -lh model.glb

# 2. Apply Draco compression
gltf-transform draco model.glb model-draco.glb

# 3. Simplify geometry if needed
gltf-transform simplify model-draco.glb model-simple.glb --ratio 0.5

# 4. Optimize textures
for texture in *.png; do
  cwebp -q 80 "$texture" -o "${texture%.png}.webp"
done

# 5. Verify final size
ls -lh model-simple.glb
```

### Loading Performance

Optimize for fast loading:

```bash
# Use GLB format (single file, faster loading)
gltf-transform import model.gltf model.glb

# Apply compression
gltf-transform draco model.glb model-compressed.glb

# Verify compression ratio
echo "Original: $(ls -lh model.glb | awk '{print $5}')"
echo "Compressed: $(ls -lh model-compressed.glb | awk '{print $5}')"
```

## Troubleshooting

### Common Issues

**Issue: Textures not loading after conversion**

```bash
# Check texture references
gltf-transform inspect model.glb | grep -i "image"

# Re-embed textures
gltf-transform import model.gltf model-fixed.glb --embed
```

**Issue: Model appears black or unlit**

```bash
# Check material definitions
gltf-transform inspect model.glb | grep -i "material"

# Regenerate materials
gltf-transform unlit model.glb model-unlit.glb
```

**Issue: File size too large**

```bash
# Apply aggressive compression
gltf-transform draco model.glb model-compressed.glb --compression-level 7

# Simplify geometry
gltf-transform simplify model.glb model-simple.glb --ratio 0.3

# Check texture sizes
du -sh *.png *.webp
```

**Issue: Validation errors**

```bash
# Run detailed validation
gltf-transform validate model.glb --verbose

# Prune invalid data
gltf-transform prune model.glb model-clean.glb

# Re-validate
gltf-transform validate model-clean.glb
```

### Debug Commands

```bash
# Verbose inspection
gltf-transform inspect model.glb --verbose

# Check for warnings
gltf-transform validate model.glb 2>&1 | grep -i "warning"

# Extract raw JSON (GLTF only)
cat model.gltf | jq '.meshes' | head -20
```

## Tools Reference

### gltf-transform

Command-line tool for GLTF/GLB manipulation:

```bash
# Installation
npm install -g @gltf-transform/cli

# Common commands
gltf-transform import <input> <output>
gltf-transform export <input> <output>
gltf-transform validate <file>
gltf-transform inspect <file>
gltf-transform draco <input> <output>
gltf-transform simplify <input> <output>
gltf-transform prune <input> <output>
```

### FBX2glTF

Convert FBX files to GLTF/GLB:

```bash
# Installation (macOS)
brew install fbx2gltf

# Basic usage
FBX2glTF -i model.fbx -o model.glb

# With options
FBX2glTF -i model.fbx -o model.glb --animations --skins
```

### cwebp

Google's WebP image encoder:

```bash
# Installation (macOS)
brew install webp

# Convert PNG to WebP
cwebp -q 80 image.png -o image.webp

# Batch conversion
for file in *.png; do
  cwebp -q 80 "$file" -o "${file%.png}.webp"
done
```

### ImageMagick

General-purpose image processing:

```bash
# Installation (macOS)
brew install imagemagick

# Resize image
convert image.png -resize 2048x2048 image-resized.png

# Convert format
convert image.png image.jpg

# Batch processing
mogrify -resize 2048x2048 *.png
```

## Quick Reference

### Essential Commands

```bash
# Convert OBJ to GLB
gltf-transform import model.obj model.glb

# Convert FBX to GLB with animations
FBX2glTF -i model.fbx -o model.glb --animations

# Apply Draco compression
gltf-transform draco model.glb model-compressed.glb

# Validate model
gltf-transform validate model.glb

# Inspect model
gltf-transform inspect model.glb

# Optimize textures
cwebp -q 80 texture.png -o texture.webp

# Simplify geometry
gltf-transform simplify model.glb model-simple.glb --ratio 0.5
```

### Optimization Pipeline

```bash
# Complete optimization workflow
FBX2glTF -i model.fbx -o model.glb --animations
gltf-transform draco model.glb model-draco.glb --compression-level 7
gltf-transform simplify model-draco.glb model-final.glb --ratio 0.5
gltf-transform validate model-final.glb
ls -lh model-final.glb
```

### Batch Processing Template

```bash
#!/bin/bash
# Batch convert and optimize all FBX files

for fbx_file in *.fbx; do
  base_name="${fbx_file%.fbx}"
  echo "Processing: $fbx_file"
  
  # Convert to GLB
  FBX2glTF -i "$fbx_file" -o "${base_name}.glb" --animations
  
  # Apply compression
  gltf-transform draco "${base_name}.glb" "${base_name}-compressed.glb"
  
  # Validate
  gltf-transform validate "${base_name}-compressed.glb"
  
  echo "Completed: ${base_name}-compressed.glb"
done
```

---

**Last Updated**: 2026-05-23
**Version**: 1.0
