# Architecture Diagram - Object Reconstruction Engine

## Visual Architecture (Mermaid)

```mermaid
graph TB
    subgraph GITHUB["GitHub (Central Repository)"]
        GH[Main Repository]
        GH_CI[CI/CD Workflows]
        GH_ISS[Issue Tracking]
        GH --> GH_CI
        GH --> GH_ISS
    end

    subgraph DEV_IDE["Dev IDE (Core Development)"]
        DEV[Rust Engine]
        DEV_WASM[WASM Modules]
        DEV_TEST[Unit Tests]
        DEV --> DEV_WASM
        DEV --> DEV_TEST
    end

    subgraph VS_CODE["VS Code (Local Testing)"]
        VS[Python Scripts]
        VS_DEBUG[Debug Tools]
        VS_VALIDATE[GLB Validation]
        VS --> VS_DEBUG
        VS --> VS_VALIDATE
    end

    subgraph LINUX["Linux Server (Production)"]
        LX_BUILD[Build System]
        LX_SERVICE[Production Service]
        LX_VALIDATE[Medical Validation]
        LX_BUILD --> LX_SERVICE
        LX_SERVICE --> LX_VALIDATE
    end

    GH -->|git push/pull| DEV
    DEV -->|git push| GH
    GH -->|git pull| VS
    VS -->|Pull Request| GH
    GH -->|CI/CD| LX_BUILD
    LX_BUILD -->|artifacts| VS
```

## Component Distribution

### GitHub - Version Control & Collaboration
```
┌─────────────────────────────────────────┐
│  object-reconstruction-engine/          │
│  ├── .github/workflows/                 │
│  │   ├── linux-build.yml               │
│  │   ├── wasm-build.yml                │
│  │   └── test-pipeline.yml             │
│  ├── engine/src/                        │
│  │   ├── object_geometry.rs (2GB)      │
│  │   ├── object_volume.rs              │
│  │   └── glb.rs                        │
│  ├── geometry-wasm/                     │
│  ├── volume-wasm/                       │
│  ├── scripts/                           │
│  ├── web/                               │
│  └── service/                           │
└─────────────────────────────────────────┘
```

### Dev IDE - Core Development
```
┌─────────────────────────────────────────┐
│  Development Tasks                      │
│  ├─ Rust Engine (memory optimization)  │
│  ├─ WASM Module Development            │
│  ├─ Algorithm Implementation           │
│  └─ Unit Tests                          │
└─────────────────────────────────────────┘
```

### VS Code - Local Testing
```
┌─────────────────────────────────────────┐
│  Testing & Validation                   │
│  ├─ test_sphere.py                     │
│  ├─ debug_sphere*.py                   │
│  ├─ GLB validation                     │
│  └─ Quick iteration                    │
└─────────────────────────────────────────┘
```

### Linux Server - Production
```
┌─────────────────────────────────────────┐
│  Production Build                       │
│  ├─ cargo build --release               │
│  ├─ WASM builds                        │
│  ├─ Service deployment                 │
│  └─ Medical validation                 │
└─────────────────────────────────────────┘
```

## Data Flow Diagram

```mermaid
sequenceDiagram
    participant Dev as Dev IDE
    participant GH as GitHub
    participant VS as VS Code
    participant LX as Linux Server

    Dev->>GH: git push (feature)
    GH->>GH: CI/CD Build
    GH->>LX: Trigger Linux Build
    LX->>LX: Build with 2GB
    LX->>GH: Build artifacts
    GH->>VS: Pull Request
    VS->>VS: Local Tests
    VS->>GH: Test Results
    GH->>LX: Merge to main
    LX->>LX: Deploy Production
    LX->>LX: Medical Validation
```

## Memory & Performance Distribution

| Platform | Memory | Purpose |
|----------|--------|---------|
| Dev IDE | 4-8 GB | Development & testing |
| VS Code | 2-4 GB | Local validation |
| Linux Server | 16-32 GB | Production builds |
| WASM (Browser) | 512 MB | Quality control |

## File Sync Strategy

```
GitHub (Source of Truth)
    ↓
    ├─ Dev IDE: Pull → Modify → Push
    ├─ VS Code: Pull → Test → PR
    └─ Linux Server: Pull → Build → Deploy
```

## Error Handling Distribution

| Platform | Error Type | Action |
|----------|------------|--------|
| Dev IDE | Compile errors | Fix code |
| VS Code | Test failures | Debug locally |
| GitHub | CI/CD failures | Review logs |
| Linux Server | Runtime errors | Medical validation |

## Deployment Pipeline

```mermaid
graph LR
    A[Feature Branch] --> B[Dev IDE]
    B --> C[GitHub PR]
    C --> D[CI/CD Build]
    D --> E[Linux Build]
    E --> F[Medical Validation]
    F --> G[Production]
```

## Communication Channels

- **GitHub Issues**: Bug reports, features
- **Dev IDE**: Algorithm discussions
- **VS Code**: Testing feedback
- **Linux Server**: Production alerts
