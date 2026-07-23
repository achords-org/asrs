# /speckit.tasks - ASRS Output Template

## Instruction

Generate implementation tasks from the ASRS spec.

## Input

Existing ASRS spec with:
- Components
- Resources
- Scenarios
- Tests

## Output Format

Generate a task list that maps to ASRS entities:

```yaml
tasks:
- id: TASK-{NUMBER}
  name: {Task Name}
  description: {What to do}
  entity: {ASRS Entity ID}
  type: component|resource|scenario|test
  depends_on:
  - TASK-{NUMBER}
  verify:
  - {How to verify completion}
```

## Validation

After generation, validate:
```bash
python3 path/to/asrs-validator.py .specify/specs/{name}.asrs.yaml
```

## Example

From the photo organizer spec:

```yaml
tasks:
- id: TASK-001
  name: Create project structure
  description: Initialize Vite project with vanilla JS
  entity: COMP-APP
  type: component
  depends_on: []
  verify:
  - npm run dev starts successfully

- id: TASK-002
  name: Set up SQLite database
  description: Create database schema for albums and photos
  entity: COMP-DB
  type: component
  depends_on: []
  verify:
  - Database file created
  - Tables exist

- id: TASK-003
  name: Implement album CRUD
  description: Create, read, update, delete albums
  entity: RES-ALBUMS
  type: resource
  depends_on:
  - TASK-002
  verify:
  - Can create album
  - Can list albums
  - Can delete album

- id: TASK-004
  name: Implement photo upload
  description: Add photos to albums with metadata
  entity: RES-PHOTOS
  type: resource
  depends_on:
  - TASK-002
  - TASK-003
  verify:
  - Can upload photo
  - Metadata stored correctly

- id: TASK-005
  name: Create album view
  description: Display albums in tile interface
  entity: SCN-CREATE-ALBUM
  type: scenario
  depends_on:
  - TASK-001
  - TASK-003
  verify:
  - Albums displayed
  - Drag-drop works

- id: TASK-006
  name: Write tests
  description: Create tests for album creation
  entity: TEST-CREATE-ALBUM
  type: test
  depends_on:
  - TASK-005
  verify:
  - Tests pass
  - Coverage > 80%
```
