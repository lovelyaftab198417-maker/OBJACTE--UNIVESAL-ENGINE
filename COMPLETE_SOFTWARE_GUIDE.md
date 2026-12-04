# Complete Software Guide: Multi-View 3D Reconstruction Engine
## Scale: 2GB to 200GB

---

## Table of Contents
1. [Multi-View Reconstruction (Front, Back, Side)](#multi-view-reconstruction)
2. [Mesh Rendering & Triangular Counting](#mesh-rendering)
3. [Shape Asset Library](#shape-asset-library)
4. [Software Architecture for 200GB Scale](#software-architecture)
5. [Implementation Roadmap](#implementation-roadmap)

---

## 1. Multi-View Reconstruction (Front, Back, Side)

### 1.1 Concept
Multi-view reconstruction uses multiple camera angles to create accurate 3D models:
- **Single View**: Only front view - limited accuracy, inferred back
- **Visual Hull**: Multiple views intersect to create accurate 3D volume
- **Recommended**: Front + Back + Side (minimum 3 views for human body)

### 1.2 Camera Projection Setup

Each view requires:
- **Camera Position**: Where the camera is in 3D space
- **Projection Vectors**: Horizontal, Vertical, Outward directions
- **Projection Type**: Orthographic or Perspective

#### Front View Configuration
```json
{
  "id": "front",
  "projection": {
    "horizontal": [1, 0, 0],      // X-axis (right)
    "vertical": [0, 1, 0],        // Y-axis (up)
    "outward": [0, 0, 1],         // Z-axis (forward)
    "horizontal_range": [-1, 1],
    "vertical_range": [-1, 1]
  }
}
```

#### Back View Configuration
```json
{
  "id": "back",
  "projection": {
    "horizontal": [-1, 0, 0],     // Opposite of front
    "vertical": [0, 1, 0],        // Same Y (up)
    "outward": [0, 0, -1],       // Opposite Z (backward)
    "horizontal_range": [-1, 1],
    "vertical_range": [-1, 1]
  }
}
```

#### Side View Configuration (Left)
```json
{
  "id": "side_left",
  "projection": {
    "horizontal": [0, 0, -1],     // Z-axis
    "vertical": [0, 1, 0],        // Y-axis (up)
    "outward": [1, 0, 0],        // X-axis (right)
    "horizontal_range": [-1, 1],
    "vertical_range": [-1, 1]
  }
}
```

#### Side View Configuration (Right)
```json
{
  "id": "side_right",
  "projection": {
    "horizontal": [0, 0, 1],      // Opposite Z
    "vertical": [0, 1, 0],        // Y-axis (up)
    "outward": [-1, 0, 0],       // Opposite X (left)
    "horizontal_range": [-1, 1],
    "vertical_range": [-1, 1]
  }
}
```

### 1.3 Complete Multi-View Test Script

```python
"""Multi-view reconstruction: Front + Back + Side views"""
import json
import struct
import urllib.request
from pathlib import Path

ROOT = Path(__file__).resolve().parents[0]
URL = "http://127.0.0.1:8789/api/objects/reconstruct"
OUTPUT = ROOT / "outputs" / "multi-view-human"
OUTPUT.mkdir(parents=True, exist_ok=True)

# Image paths for each view
images = {
    "front": ROOT / "outputs" / "human-front-transparent.png",
    "back": ROOT / "outputs" / "human-back-transparent.png",
    "side_left": ROOT / "outputs" / "human-side-left-transparent.png",
}

def request_multi_view(resolution):
    manifest = {
        "mode": "quality",
        "bounds": {"min": [-1, -1, -1], "max": [1, 1, 1]},
        "resolution": resolution,
        "views": [
            {
                "id": "front",
                "projection": {
                    "horizontal": [1, 0, 0],
                    "vertical": [0, 1, 0],
                    "outward": [0, 0, 1],
                    "horizontal_range": [-1, 1],
                    "vertical_range": [-1, 1],
                },
            },
            {
                "id": "back",
                "projection": {
                    "horizontal": [-1, 0, 0],
                    "vertical": [0, 1, 0],
                    "outward": [0, 0, -1],
                    "horizontal_range": [-1, 1],
                    "vertical_range": [-1, 1],
                },
            },
            {
                "id": "side_left",
                "projection": {
                    "horizontal": [0, 0, -1],
                    "vertical": [0, 1, 0],
                    "outward": [1, 0, 0],
                    "horizontal_range": [-1, 1],
                    "vertical_range": [-1, 1],
                },
            },
        ],
        "material": {"base_color": [1, 1, 1, 1], "roughness": 0.6, "metallic": 0.1},
    }

    parts = [("manifest", json.dumps(manifest).encode())]
    for view_id, image_path in images.items():
        if image_path.exists():
            parts.append((f"view:{view_id}", image_path.read_bytes()))

    boundary = "multi-view-test"
    body = bytearray()
    for name, value in parts:
        body.extend(f'--{boundary}\r\nContent-Disposition: form-data; name="{name}"\r\n\r\n'.encode())
        body.extend(value)
        body.extend(b"\r\n")
    body.extend(f'--{boundary}--\r\n'.encode())

    req = urllib.request.Request(
        URL,
        body,
        {"Content-Type": f"multipart/form-data; boundary={boundary}"},
        method="POST",
    )
    
    with urllib.request.urlopen(req, timeout=300) as response:
        data = response.read()
        headers = response.headers

    output = OUTPUT / f"multi-view-{resolution[0]}.glb"
    output.write_bytes(data)

    return {
        "resolution": resolution,
        "faces": int(headers["x-object-faces"]),
        "vertices": int(headers["x-object-vertices"]),
        "glb_bytes": len(data),
        "asset": str(output.relative_to(ROOT)),
    }

# Test with different resolutions
results = [
    request_multi_view([96, 96, 96]),
    request_multi_view([128, 128, 128]),
]

report = {"fixture": "multi-view human body", "results": results}
(OUTPUT / "multi-view-report.json").write_text(json.dumps(report, indent=2))
print(json.dumps(report, indent=2))
```

### 1.4 Visual Hull Algorithm

Located in: `engine/src/object_volume.rs`

**How it works:**
1. Each view creates a silhouette mask
2. For each voxel in 3D space, project to all views
3. Voxel is occupied if ALL views project to foreground
4. Intersection of all silhouettes = Visual Hull

**Key Parameters:**
- `thickness`: 0.92 (default) - relative thickness for single view
- `front_adjust`: 0.0 - front offset adjustment
- `back_adjust`: 0.0 - back offset adjustment

---

## 2. Mesh Rendering & Triangular Counting

### 2.1 Mesh Generation Pipeline

**Location:** `engine/src/object_geometry.rs`

**Steps:**
1. **Volume to Field**: Convert voxel occupancy to scalar field
2. **Marching Tetrahedra**: Extract isosurface using marching tetrahedra algorithm
3. **Triangle Generation**: Create indexed triangles from surface
4. **Optimization**: Reduce vertices/faces while preserving quality

### 2.2 Triangular Counting

**Current Limits (GeometryConfig):**
```rust
max_bytes: 2048 * 1024 * 1024,  // 2 GB
max_vertices: 5_000_000,         // 5 million vertices
max_faces: 10_000_000,            // 10 million triangles
```

**Triangle Count Formula:**
- For resolution N³: Approximately 6 × N² triangles
- 64³ → ~24,000 triangles
- 96³ → ~55,000 triangles
- 128³ → ~98,000 triangles
- 192³ → ~220,000 triangles
- 256³ → ~390,000 triangles

**Quality Levels:**
```rust
pub enum GeometryQuality {
    Original,      // Basic extraction
    Balanced,      // Optimized for speed/quality balance
    HighQuality,   // More triangles, better detail
    Enhanced,      // Maximum detail, adaptive feature preservation
}
```

### 2.3 Mesh Rendering Methods

**GLB Export:** `engine/src/glb.rs`

**Vertex Format:**
```rust
struct Vertex {
    position: [f32; 3],  // X, Y, Z coordinates
    normal: [f32; 3],    // Surface normal for lighting
    uv: [f32; 2],        // Texture coordinates
}
```

**Triangle Format:**
```rust
struct Triangle {
    indices: [u32; 3],   // 3 vertex indices
}
```

**Rendering Pipeline:**
1. **Vertex Buffer**: Store all vertices
2. **Index Buffer**: Store triangle indices
3. **UV Atlas**: Texture coordinates for all faces
4. **Material**: Color, roughness, metallic properties

### 2.4 Mesh Optimization

**Location:** `engine/src/object_mesh_optimization.rs`

**Techniques:**
- **Vertex Deduplication**: Remove duplicate vertices
- **Index Buffer Compression**: Use smaller index types (u16 vs u32)
- **Quantization**: Reduce precision of positions/normals
- **LOD Generation**: Create lower-detail versions

---

## 3. Shape Asset Library

### 3.1 Recommended Asset Categories

**Basic Shapes (for testing):**
- Sphere (test_sphere.py)
- Cube (test_cube.py)
- Cylinder (test_cylinder.py)

**Human Body Parts:**
- Full body (front + back + side views)
- Head (multiple angles)
- Torso
- Arms (left/right)
- Legs (left/right)
- Hands
- Feet

**Objects:**
- Furniture (chair, table)
- Vehicles (car, bike)
- Tools
- Electronics

### 3.2 Asset Preparation Guidelines

**Image Requirements:**
- Format: PNG with transparency (alpha channel)
- Size: 256px to 1024px (recommended 512px)
- Background: Transparent (alpha = 0)
- Subject: Opaque (alpha > 0)

**Preparation Script:**
```python
"""Prepare image for reconstruction"""
from PIL import Image
from pathlib import Path

def prepare_image(input_path: Path, output_path: Path, target_size: int = 512):
    img = Image.open(input_path).convert("RGBA")
    
    # Resize to target size
    img = img.resize((target_size, target_size), Image.Resampling.LANCZOS)
    
    # Ensure transparency
    if img.mode != "RGBA":
        img = img.convert("RGBA")
    
    # Save
    img.save(output_path, "PNG")
    print(f"Saved: {output_path}")

# Usage
prepare_image(
    Path("input/human-front.jpg"),
    Path("outputs/human-front-transparent.png"),
    512
)
```

### 3.3 Asset Library Structure

```
assets/
├── human/
│   ├── full_body/
│   │   ├── front.png
│   │   ├── back.png
│   │   ├── side_left.png
│   │   └── side_right.png
│   ├── head/
│   │   ├── front.png
│   │   └── side.png
│   └── torso/
│       └── front.png
├── objects/
│   ├── chair/
│   │   ├── front.png
│   │   └── side.png
│   └── table/
│       └── top.png
└── shapes/
    ├── sphere.png
    ├── cube.png
    └── cylinder.png
```

---

## 4. Software Architecture for 200GB Scale

### 4.1 Memory Budget Tiers

**Tier 1: 2GB (Current Default)**
- Resolution: 128³
- Vertices: 500,000
- Faces: 1,000,000
- Use case: Desktop applications

**Tier 2: 8GB**
- Resolution: 192³
- Vertices: 2,000,000
- Faces: 4,000,000
- Use case: Professional workstations

**Tier 3: 32GB**
- Resolution: 256³
- Vertices: 5,000,000
- Faces: 10,000,000
- Use case: High-end workstations

**Tier 4: 128GB**
- Resolution: 384³
- Vertices: 15,000,000
- Faces: 30,000,000
- Use case: Server-grade hardware

**Tier 5: 200GB**
- Resolution: 512³
- Vertices: 25,000,000
- Faces: 50,000,000
- Use case: Cloud/Enterprise

### 4.2 Configuration Updates for 200GB

**Update `engine/src/object_quality.rs`:**
```rust
// Change from:
pub const QUALITY_BUDGET_BYTES: usize = 1024 * 1024 * 1024; // 1GB

// To:
pub const QUALITY_BUDGET_BYTES: usize = 200 * 1024 * 1024 * 1024; // 200GB
```

**Update `engine/src/object_geometry.rs`:**
```rust
impl Default for GeometryConfig {
    fn default() -> Self {
        Self {
            max_bytes: 200 * 1024 * 1024 * 1024, // 200 GB
            max_vertices: 25_000_000,             // 25 million
            max_faces: 50_000_000,                // 50 million
            quality: GeometryQuality::Enhanced,
        }
    }
}
```

**Update `engine/src/object_volume.rs`:**
```rust
impl Default for VolumeConfig {
    fn default() -> Self {
        Self {
            dimensions: [512, 512, 512],         // 512³ voxels
            bounds_min: [-1.0, -1.0, -1.0],
            bounds_max: [1.0, 1.0, 1.0],
            max_bytes: 200 * 1024 * 1024 * 1024, // 200 GB
            chunk_voxels: 1_048_576,             // 1M voxels per chunk
            thickness: 0.92,
            front_adjust: 0.0,
            back_adjust: 0.0,
        }
    }
}
```

### 4.3 Streaming Architecture for Large Models

**Problem:** 200GB models cannot fit in RAM
**Solution:** Streaming processing

**Implementation:**
```rust
// Stream voxels in chunks
pub struct StreamingVolume {
    chunk_size: usize,
    total_chunks: usize,
}

impl StreamingVolume {
    pub fn process_chunk(&mut self, chunk_id: usize) -> Vec<u8> {
        // Load only one chunk at a time
        let chunk_data = self.load_chunk_from_disk(chunk_id);
        self.process_chunk_in_memory(chunk_data)
    }
}
```

**File Structure for Streaming:**
```
temp/
├── volume_chunk_0.bin
├── volume_chunk_1.bin
├── volume_chunk_2.bin
└── ...
```

### 4.4 Distributed Processing (Optional)

For 200GB scale, consider distributed processing:

**Master Node:**
- Coordinates processing
- Manages chunk distribution
- Aggregates results

**Worker Nodes:**
- Process individual chunks
- Return partial meshes
- Parallel processing

---

## 5. Implementation Roadmap

### Phase 1: Multi-View Support (Today)
- [x] Update memory budget to 1GB
- [x] Create multi-view test script
- [ ] Prepare front/back/side images
- [ ] Test 3-view reconstruction
- [ ] Verify accuracy improvement

### Phase 2: Mesh Optimization (Tomorrow)
- [ ] Implement vertex deduplication
- [ ] Add index buffer compression
- [ ] Create LOD generation
- [ ] Benchmark triangle counts

### Phase 3: Asset Library (Week 1)
- [ ] Create asset directory structure
- [ ] Prepare 10+ human body assets
- [ ] Prepare 20+ object assets
- [ ] Create asset validation script

### Phase 4: 200GB Scale (Week 2)
- [ ] Update all memory budgets
- [ ] Implement streaming architecture
- [ ] Test with 256³ resolution
- [ ] Test with 512³ resolution
- [ ] Benchmark performance

### Phase 5: Production (Week 3)
- [ ] Create user interface
- [ ] Add batch processing
- [ ] Implement quality presets
- [ ] Documentation
- [ ] Testing & validation

---

## Quick Start Commands

### 1. Start Service
```powershell
.\target\release\object-engine-service.exe
```

### 2. Test Single View
```powershell
python test_human_body_1gb.py
```

### 3. Test Multi-View
```powershell
python test_multi_view.py
```

### 4. Rebuild with New Budget
```powershell
cargo build --release
```

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `engine/src/object_quality.rs` | Quality pipeline orchestration |
| `engine/src/object_volume.rs` | Voxel volume generation |
| `engine/src/object_geometry.rs` | Mesh extraction |
| `engine/src/object_uv.rs` | Texture mapping |
| `service/src/main.rs` | HTTP API service |
| `test_human_body_1gb.py` | Single-view test |
| `test_multi_view.py` | Multi-view test |

---

## Summary

**To build complete software today:**

1. **Multi-View**: Use front + back + side images with correct projection vectors
2. **Mesh Counting**: Current limit 10M triangles, can scale to 50M for 200GB
3. **Assets**: Prepare transparent PNG images for each view
4. **200GB Scale**: Update memory budgets and implement streaming

**Next Immediate Steps:**
1. Prepare back and side view images
2. Run multi-view test script
3. Verify improved accuracy
4. Scale to higher resolutions as needed
