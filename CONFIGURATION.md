# ADT Configuration

**Version:** 0.1.0  
**Last Updated:** 2026-02-22

---

## Overview

ADT uses a layered configuration system that allows users to customize discovery behavior at multiple levels.

---

## Configuration Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONFIGURATION LAYERS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Priority: CLI FLAGS > PROJECT CONFIG > DEFAULTS                │
│                                                                 │
│  1. DEFAULTS (built-in)                                         │
│     └── Sensible defaults, no file needed                       │
│                                                                 │
│  2. PROJECT CONFIG (adt.config.json)                            │
│     └── Project-specific settings, checked into git             │
│                                                                 │
│  3. CLI FLAGS                                                   │
│     └── One-time overrides for specific runs                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Full Configuration Schema

```json
{
  "$schema": "https://adt.dev/schemas/config.json",
  
  "target": {
    "url": "https://example.com",
    "type": "auto",
    "description": "Target to discover"
  },
  
  "discovery": {
    "targetPriority": "web-first",
    "depth": "progressive",
    "startingLevel": 3,
    "maxDepth": 5,
    "timeout": 30000
  },
  
  "auth": {
    "strategy": "prompt",
    "credentials": {
      "username": "",
      "password": ""
    },
    "credentialStore": "./credentials.enc",
    "sessionReuse": true
  },
  
  "engines": {
    "e2e": {
      "enabled": true,
      "browser": "chromium",
      "headless": true,
      "viewport": { "width": 1280, "height": 720 }
    },
    "api": {
      "enabled": false,
      "baseUrl": "",
      "headers": {}
    },
    "mobile": {
      "enabled": false,
      "platform": "android",
      "device": "pixel-5"
    }
  },
  
  "output": {
    "formats": ["json", "markdown"],
    "directory": "./outputs",
    "artifacts": {
      "screenshots": true,
      "harFiles": true,
      "videos": false
    }
  },
  
  "bdd": {
    "enabled": true,
    "granularity": "adaptive",
    "language": "en",
    "style": "gherkin"
  },
  
  "ux": {
    "qualityAnalysis": true,
    "standards": ["wcag-2.1", "nielsen-heuristics"],
    "passThreshold": 7,
    "warnThreshold": 4
  },
  
  "assumptions": {
    "documentAssumptions": true,
    "confidenceLevels": ["high", "medium", "low"],
    "validationChecklist": true
  },
  
  "cooperative": {
    "enabled": true,
    "pauseOnDiscovery": false,
    "askForGuidance": true,
    "realTimeFeedback": true
  }
}
```

---

## Configuration Options

### 1. Target Configuration

Configure what ADT should discover.

```yaml
target:
  url: string              # Target URL or identifier
  type: "auto" | "web" | "api" | "mobile"  # Force type or auto-detect
  description: string      # Human-readable description
```

**CLI:** `adt discover --url https://example.com --type web`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `url` | string | (required) | Target URL, API endpoint, or app identifier |
| `type` | string | `auto` | Force target type or auto-detect |
| `description` | string | `""` | Human-readable description for reports |

**Type Values:**
- `auto` - Auto-detect target type (default)
- `web` - Force web application discovery
- `api` - Force API discovery
- `mobile` - Force mobile app discovery

---

### 2. Discovery Configuration

Control how ADT explores the target.

```yaml
discovery:
  targetPriority: "web-first" | "api-first" | "mobile-first" | "parallel"
  depth: "shallow" | "deep" | "progressive"
  startingLevel: 1 | 2 | 3
  maxDepth: number
  timeout: number
```

**CLI:** `adt discover --depth progressive --starting-level 3`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `targetPriority` | string | `web-first` | Order of engine execution |
| `depth` | string | `progressive` | How deep to explore |
| `startingLevel` | number | `3` | BDD granularity starting point |
| `maxDepth` | number | `5` | Maximum exploration depth |
| `timeout` | number | `30000` | Per-action timeout (ms) |

**Target Priority Values:**
- `web-first` - Start with web UI, then API
- `api-first` - Start with API, then web
- `mobile-first` - Start with mobile app
- `parallel` - Run all engines simultaneously

**Depth Values:**
- `shallow` - Quick surface scan only
- `deep` - Exhaustive exploration
- `progressive` - Start shallow, go deeper on user direction

**Starting Level Values:**
- `1` - Action-level BDD (raw interactions)
- `2` - Flow-level BDD (step sequences)
- `3` - Feature-level BDD (user goals) - default

---

### 3. Authentication Configuration

Configure how ADT handles authentication.

```yaml
auth:
  strategy: "prompt" | "skip" | "auto" | "store"
  credentials:
    username: string
    password: string
  credentialStore: string
  sessionReuse: boolean
```

**CLI:** `adt discover --auth prompt --credentials user:pass`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `strategy` | string | `prompt` | How to handle authentication |
| `credentials.username` | string | `""` | Username for auto strategy |
| `credentials.password` | string | `""` | Password for auto strategy |
| `credentialStore` | string | `""` | Path to encrypted credential store |
| `sessionReuse` | boolean | `true` | Reuse existing sessions |

**Strategy Values:**
- `prompt` - Ask user when auth detected (cooperative)
- `skip` - Only explore public areas
- `auto` - Use provided credentials automatically
- `store` - Use encrypted credential store

---

### 4. Engine Configuration

Configure discovery engines.

```yaml
engines:
  e2e:
    enabled: boolean
    browser: "chromium" | "firefox" | "webkit"
    headless: boolean
    viewport: { width: number, height: number }
    
  api:
    enabled: boolean
    baseUrl: string
    headers: object
    
  mobile:
    enabled: boolean
    platform: "android" | "ios"
    device: string
```

**CLI:** `adt discover --engine e2e --browser chromium --headless`

#### E2E Engine

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable E2E discovery |
| `browser` | string | `chromium` | Browser to use |
| `headless` | boolean | `true` | Run in headless mode |
| `viewport.width` | number | `1280` | Viewport width |
| `viewport.height` | number | `720` | Viewport height |

#### API Engine

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable API discovery |
| `baseUrl` | string | `""` | Base URL for API |
| `headers` | object | `{}` | Custom headers |

#### Mobile Engine

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable mobile discovery |
| `platform` | string | `android` | Mobile platform |
| `device` | string | `pixel-5` | Device to emulate |

---

### 5. Output Configuration

Configure output formats and artifacts.

```yaml
output:
  formats: ["json", "markdown", "html"]
  directory: string
  artifacts:
    screenshots: boolean
    harFiles: boolean
    videos: boolean
```

**CLI:** `adt discover --output json,markdown --output-dir ./reports`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `formats` | string[] | `["json", "markdown"]` | Output formats |
| `directory` | string | `"./outputs"` | Output directory |
| `artifacts.screenshots` | boolean | `true` | Capture screenshots |
| `artifacts.harFiles` | boolean | `true` | Save network captures |
| `artifacts.videos` | boolean | `false` | Record sessions |

**Format Values:**
- `json` - Machine-readable JSON output
- `markdown` - Human-readable Markdown reports
- `html` - Interactive HTML dashboards

---

### 6. BDD Configuration

Configure BDD scenario generation.

```yaml
bdd:
  enabled: boolean
  granularity: "adaptive" | "fixed"
  fixedLevel: 1 | 2 | 3
  language: string
  style: "gherkin" | "simple"
```

**CLI:** `adt discover --bdd --granularity adaptive`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable BDD generation |
| `granularity` | string | `adaptive` | Granularity mode |
| `fixedLevel` | number | `2` | Fixed level if granularity is "fixed" |
| `language` | string | `"en"` | Gherkin language code |
| `style` | string | `gherkin` | Output style |

**Granularity Values:**
- `adaptive` - Adjust level based on design clarity
- `fixed` - Always use specified level

---

### 7. UX Quality Configuration

Configure UX quality analysis.

```yaml
ux:
  qualityAnalysis: boolean
  standards: ["wcag-2.1", "nielsen-heuristics", "material-design"]
  passThreshold: number
  warnThreshold: number
```

**CLI:** `adt discover --ux-analysis --standards wcag-2.1,nielsen-heuristics`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `qualityAnalysis` | boolean | `true` | Enable UX analysis |
| `standards` | string[] | `["wcag-2.1", "nielsen-heuristics"]` | Standards to check |
| `passThreshold` | number | `7` | Score >= this = Pass |
| `warnThreshold` | number | `4` | Score >= this = Warn, else Fail |

**Standards Values:**
- `wcag-2.1` - WCAG 2.1 accessibility guidelines
- `nielsen-heuristics` - Nielsen's usability heuristics
- `material-design` - Material Design guidelines
- `human-interface` - Apple Human Interface Guidelines

---

### 8. Assumptions Configuration

Configure assumptions documentation.

```yaml
assumptions:
  documentAssumptions: boolean
  confidenceLevels: ["high", "medium", "low"]
  validationChecklist: boolean
```

**CLI:** `adt discover --assumptions --validation-checklist`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `documentAssumptions` | boolean | `true` | Generate assumptions report |
| `confidenceLevels` | string[] | `["high", "medium", "low"]` | Confidence levels to include |
| `validationChecklist` | boolean | `true` | Generate validation checklist |

---

### 9. Cooperative Mode Configuration

Configure cooperative discovery mode.

```yaml
cooperative:
  enabled: boolean
  pauseOnDiscovery: boolean
  askForGuidance: boolean
  realTimeFeedback: boolean
```

**CLI:** `adt discover --cooperative --pause-on-discovery`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable cooperative mode |
| `pauseOnDiscovery` | boolean | `false` | Pause after each discovery |
| `askForGuidance` | boolean | `true` | Ask user for direction |
| `realTimeFeedback` | boolean | `true` | Show discoveries in real-time |

---

## Example Configurations

### Minimal Config (Quick Start)

```json
{
  "target": {
    "url": "https://myapp.example.com"
  },
  "discovery": {
    "depth": "shallow"
  },
  "auth": {
    "strategy": "prompt"
  }
}
```

### Full Config (Production)

```json
{
  "target": {
    "url": "https://staging.myapp.example.com",
    "type": "web"
  },
  
  "discovery": {
    "targetPriority": "web-first",
    "depth": "progressive",
    "startingLevel": 3,
    "maxDepth": 10,
    "timeout": 60000
  },
  
  "auth": {
    "strategy": "store",
    "credentialStore": "./secrets/credentials.enc",
    "sessionReuse": true
  },
  
  "engines": {
    "e2e": {
      "enabled": true,
      "browser": "chromium",
      "headless": true
    },
    "api": {
      "enabled": true,
      "baseUrl": "https://api.myapp.example.com"
    }
  },
  
  "output": {
    "formats": ["json", "markdown", "html"],
    "directory": "./test-results/discovery",
    "artifacts": {
      "screenshots": true,
      "harFiles": true,
      "videos": false
    }
  },
  
  "bdd": {
    "enabled": true,
    "granularity": "adaptive"
  },
  
  "ux": {
    "qualityAnalysis": true,
    "standards": ["wcag-2.1", "nielsen-heuristics"],
    "passThreshold": 7,
    "warnThreshold": 4
  },
  
  "assumptions": {
    "documentAssumptions": true,
    "validationChecklist": true
  },
  
  "cooperative": {
    "enabled": true,
    "realTimeFeedback": true
  }
}
```

### API-Only Config

```json
{
  "target": {
    "url": "https://api.example.com",
    "type": "api"
  },
  
  "discovery": {
    "depth": "deep"
  },
  
  "engines": {
    "e2e": { "enabled": false },
    "api": {
      "enabled": true,
      "headers": {
        "X-API-Key": "${API_KEY}"
      }
    }
  },
  
  "output": {
    "formats": ["json"],
    "directory": "./api-discovery"
  }
}
```

### Mobile App Config

```json
{
  "target": {
    "url": "myapp://deep-link",
    "type": "mobile"
  },
  
  "engines": {
    "e2e": { "enabled": false },
    "mobile": {
      "enabled": true,
      "platform": "android",
      "device": "pixel-5"
    }
  },
  
  "output": {
    "artifacts": {
      "screenshots": true,
      "videos": true
    }
  }
}
```

---

## CLI Commands Reference

### Basic Discovery

```bash
# Basic discovery with defaults
adt discover https://example.com

# With config file
adt discover --config adt.config.json

# Override config with CLI
adt discover --config adt.config.json --depth deep --headless false
```

### Target Options

```bash
adt discover https://example.com --type web
adt discover https://api.example.com --type api
adt discover myapp:// --type mobile
```

### Discovery Options

```bash
adt discover https://example.com --depth progressive
adt discover https://example.com --starting-level 3
adt discover https://example.com --max-depth 10
adt discover https://example.com --timeout 60000
```

### Authentication Options

```bash
adt discover https://example.com --auth prompt
adt discover https://example.com --auth skip
adt discover https://example.com --auth auto --credentials user:pass
adt discover https://example.com --auth store --credential-store ./creds.enc
```

### Engine Options

```bash
adt discover https://example.com --engine e2e
adt discover https://example.com --engine e2e,api
adt discover https://example.com --browser firefox --headless false
```

### Output Options

```bash
adt discover https://example.com --output json,markdown,html
adt discover https://example.com --output-dir ./reports
adt discover https://example.com --screenshots --videos
```

### BDD Options

```bash
adt discover https://example.com --bdd
adt discover https://example.com --bdd --granularity fixed --fixed-level 2
adt discover https://example.com --bdd --language de
```

### UX Analysis Options

```bash
adt discover https://example.com --ux-analysis
adt discover https://example.com --ux-analysis --standards wcag-2.1,nielsen-heuristics
adt discover https://example.com --ux-analysis --pass-threshold 8 --warn-threshold 5
```

### Cooperative Mode Options

```bash
adt discover https://example.com --cooperative
adt discover https://example.com --cooperative --pause-on-discovery
adt discover https://example.com --no-cooperative
```

### Run Management

```bash
# Start a discovery run with specific ID
adt discover https://example.com --run-id RUN-2026-02-22-001

# List all runs
adt runs list
adt runs list --type verification
adt runs list --target https://example.com

# Show run details
adt runs show RUN-2026-02-22-001

# Compare runs
adt runs compare RUN-001 RUN-002
```

### Baseline Management

```bash
# Create baseline from run
adt baseline create RUN-2026-02-22-001 --name "Auth Flows"

# List baselines
adt baseline list

# Run verification against baseline
adt verify --baseline BL-2026-02-22-001

# Update baseline after drift
adt baseline update BL-2026-02-22-001 --from-run RUN-2026-02-23-001

# Rollback baseline
adt baseline rollback BL-2026-02-25-001 --to BL-2026-02-22-001
```

---

## Environment Variables

ADT supports configuration via environment variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `ADT_TARGET_URL` | Target URL | `https://example.com` |
| `ADT_AUTH_USERNAME` | Auth username | `testuser` |
| `ADT_AUTH_PASSWORD` | Auth password | `password123` |
| `ADT_API_KEY` | API key for API engine | `sk-abc123` |
| `ADT_OUTPUT_DIR` | Output directory | `./outputs` |
| `ADT_HEADLESS` | Headless mode | `true` |
| `ADT_BROWSER` | Browser to use | `chromium` |

---

## Configuration Validation

ADT validates configuration on startup:

```bash
# Validate config file
adt config validate adt.config.json

# Show effective config (defaults + file + CLI)
adt config show

# Show defaults only
adt config defaults
```

---

## Document Evolution

This document is a living artifact. It will be updated as:
- New configuration options are added
- Default values change based on feedback
- New engines and features are implemented

**Version History:**
- 0.1.0 (2026-02-22) — Initial configuration document