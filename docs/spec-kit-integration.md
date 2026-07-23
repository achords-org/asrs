# ASRS + Spec Kit Integration

## Overview

ASRS provides the **format layer** for Spec Kit's workflow. Spec Kit handles the process; ASRS provides structured, machine-readable specifications.

```
┌─────────────────────────────────────────┐
│  Spec Kit (Proceso)                     │
│  constitution → specify → plan → tasks  │
│                                         │
│  Output: ASRS YAML                      │
│  (via templates)                        │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│  ASRS (Lenguaje)                        │
│  - Validación de entidades              │
│  - Referencias cruzadas                 │
│  - Multi-formato                        │
│  - Traceability                         │
└─────────────────────────────────────────┘
```

## How It Works

1. **Spec Kit** generates specifications using its workflow
2. **ASRS templates** format output as YAML (not markdown)
3. **ASRS validator** ensures spec integrity
4. **ASRS tools** enable format conversion

## Installation

### 1. Install Spec Kit

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

### 2. Initialize Project

```bash
specify init my-project --integration copilot
cd my-project
```

### 3. Add ASRS Templates

```bash
# Copy ASRS templates to overrides directory
cp -r path/to/asrs/templates/spec-kit/.specify/ .specify/

# Templates take priority over Spec Kit defaults
```

### 4. Install ASRS Tools

```bash
# Clone ASRS repository
git clone https://github.com/achords-org/asrs.git
cd asrs

# Validate specs
python3 tools/asrs-validator.py path/to/spec.yaml
```

## Workflow

### Step 1: Constitution

```bash
/speckit.constitution Create principles focused on code quality and testing
```

Output: `.specify/constitution.md` (Spec Kit format)

### Step 2: Specify

```bash
/speckit.specify Build a photo organizer with albums grouped by date
```

Output: `.specify/specs/photo-organizer.asrs.yaml` (ASRS format)

### Step 3: Plan

```bash
/speckit.plan Use Vite with vanilla JS. SQLite for metadata.
```

Output: Updated `.specify/specs/photo-organizer.asrs.yaml`

### Step 4: Tasks

```bash
/speckit.tasks
```

Output: Updated `.specify/specs/photo-organizer.asrs.yaml` with tasks

### Step 5: Validate

```bash
python3 path/to/asrs-validator.py .specify/specs/photo-organizer.asrs.yaml
# ✓ Document is valid
```

### Step 6: Implement

```bash
/speckit.implement
```

## Benefits

### For ASRS Users

- **Structured workflow**: Spec Kit provides the process
- **Agent integration**: 30+ AI agents supported
- **Templates**: Pre-defined ASRS templates
- **Validation**: Ensures spec integrity

### For Spec Kit Users

- **Machine-readable specs**: YAML format for tools
- **Traceability**: Entity references and validation
- **Multi-format**: Convert to JSON/TOML if needed
- **Extensibility**: ASRS tools can process specs

## Template Resolution

Spec Kit resolves templates in this order:

1. `.specify/templates/overrides/` (project-local) ← **ASRS goes here**
2. `.specify/presets/templates/` (preset)
3. `.specify/extensions/templates/` (extension)
4. `.specify/templates/` (core)

ASRS templates in `overrides/` take priority.

## Validation

Always validate ASRS specs after generation:

```bash
# Basic validation
python3 tools/asrs-validator.py spec.yaml

# Strict mode (warnings as errors)
python3 tools/asrs-validator.py spec.yaml --strict

# Summary
python3 tools/asrs-validator.py spec.yaml --summary

# JSON output
python3 tools/asrs-validator.py spec.yaml --json
```

## Format Conversion

Convert between formats as needed:

```bash
# YAML to ASRS (human-readable)
python3 tools/asrs-convert.py spec.yaml --to asrs

# ASRS to YAML
python3 tools/asrs-convert.py spec.asrs --to yaml

# YAML to JSON (planned)
python3 tools/asrs-convert.py spec.yaml --to json
```

## Example: Complete Workflow

```bash
# 1. Initialize
specify init photo-app --integration copilot
cd photo-app

# 2. Add ASRS templates
cp -r path/to/asrs/templates/spec-kit/.specify/ .specify/

# 3. Create constitution
/speckit.constitution Focus on simplicity and offline support

# 4. Specify requirements
/speckit.specify Photo organizer with date-based albums

# 5. Plan implementation
/speckit.plan Vite + vanilla JS + SQLite

# 6. Generate tasks
/speckit.tasks

# 7. Validate spec
python3 path/to/asrs-validator.py .specify/specs/photo-app.asrs.yaml

# 8. Implement
/speckit.implement
```

## Troubleshooting

### Template not found

Ensure ASRS templates are in `.specify/templates/overrides/`:

```bash
ls -la .specify/templates/overrides/
# Should see: specify.yaml.md, plan.yaml.md, tasks.yaml.md
```

### Validation fails

Check the error message and fix the spec:

```bash
python3 tools/asrs-validator.py spec.yaml
# Shows specific errors with line numbers
```

### Spec Kit uses markdown instead of YAML

Ensure ASRS templates have higher priority:

```bash
# Check template resolution
ls -la .specify/templates/overrides/
ls -la .specify/templates/
# overrides/ should exist and contain ASRS templates
```

## References

- [ASRS Specification](https://github.com/achords-org/asrs)
- [Spec Kit Documentation](https://github.github.io/spec-kit/)
- [Spec Kit Repository](https://github.com/github/spec-kit)
