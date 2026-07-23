# ASRS Templates for Spec Kit

These templates allow Spec Kit to output ASRS YAML format instead of markdown.

## Installation

1. Copy templates to your Spec Kit project:
   ```bash
   cp -r templates/spec-kit/.specify/overrides/ .specify/templates/overrides/
   ```

2. Validate generated specs:
   ```bash
   python3 path/to/asrs-validator.py .specify/specs/*.yaml
   ```

## Templates

### specify.yaml
Output from `/speckit.specify` in ASRS format.

### plan.yaml
Output from `/speckit.plan` in ASRS format.

### tasks.yaml
Output from `/speckit.tasks` in ASRS format.

## Usage with Spec Kit

```bash
# Initialize project
specify init my-project --integration copilot

# Copy ASRS templates
cp -r path/to/asrs/templates/spec-kit/.specify/ .specify/

# Use Spec Kit as normal
/speckit.specify Build a photo organizer
# Output: .specify/specs/photo-organizer.asrs.yaml

# Validate with ASRS
python3 path/to/asrs-validator.py .specify/specs/photo-organizer.asrs.yaml
```

## Template Resolution

Spec Kit resolves templates in this order:
1. `.specify/templates/overrides/` (project-local)
2. `.specify/presets/templates/` (preset)
3. `.specify/extensions/templates/` (extension)
4. `.specify/templates/` (core)

ASRS templates go in `overrides/` to take priority.
