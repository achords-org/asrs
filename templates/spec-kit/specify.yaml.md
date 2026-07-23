# /speckit.specify - ASRS Output Template

## Instruction

Generate an ASRS specification from the user's requirements.

## Input

The user provides:
- What they want to build (requirements)
- Why they want to build it (context)

## Output Format

Generate a YAML file in ASRS format:

```yaml
project:
  id: PROJECT-{NAME}
  name: {Project Name}
  specification: ASRS 1.0.0
  document_version: 1.0.0

principals:
- id: PRINCIPAL-{NAME}
  type: Human|External System|Service|Agent|Scheduler|Device
  description: {Description}
  can:
  - {Capability}

features:
- id: FEAT-{NAME}
  description: {Description}
  requirements:
  - REQ-{NAME}

scenarios:
- id: SCN-{NAME}
  principal: PRINCIPAL-{NAME}
  uses:
  - COMP-{NAME}
  given:
  - {Initial state}
  when:
  - {Action}
  then:
  - {Expected result}

components:
- id: COMP-{NAME}
  type: Service|Frontend|Backend|Library|Worker|Agent|Gateway|External
  technology: {Technology}
  responsibilities:
  - {Responsibility}
  verify:
  - MUST {Requirement}

resources:
- id: RES-{NAME}
  type: Table|Bucket|Cache|Queue|Secret
  schema:
  - 'field: type'

tests:
- id: TEST-{NAME}
  validates:
  - SCN-{NAME}
  - COMP-{NAME}
  given:
  - {Initial state}
  when:
  - {Action}
  then:
  - {Expected result}
```

## Validation

After generation, validate:
```bash
python3 path/to/asrs-validator.py .specify/specs/{name}.asrs.yaml
```

## Example

Input:
> Build a photo organizer with albums grouped by date

Output:
```yaml
project:
  id: PROJECT-PHOTO
  name: Photo Organizer
  specification: ASRS 1.0.0
  document_version: 1.0.0

principals:
- id: PRINCIPAL-USER
  type: Human
  description: Photo organizer user
  can:
  - Create albums
  - Add photos
  - Reorganize albums

features:
- id: FEAT-ALBUMS
  description: Album management
  requirements:
  - REQ-ALBUM-CREATE
  - REQ-ALBUM-REORGANIZE

scenarios:
- id: SCN-CREATE-ALBUM
  principal: PRINCIPAL-USER
  uses:
  - COMP-APP
  given:
  - User has photos
  when:
  - User creates album
  then:
  - Album created with date grouping

components:
- id: COMP-APP
  type: Frontend
  technology: Vanilla HTML/CSS/JS
  responsibilities:
  - Display albums
  - Handle drag-drop
  - Preview photos
  verify:
  - MUST support drag-drop reordering
  - MUST group albums by date

resources:
- id: RES-ALBUMS
  type: Table
  schema:
  - 'id: uuid'
  - 'name: string'
  - 'date: timestamp'

tests:
- id: TEST-CREATE-ALBUM
  validates:
  - SCN-CREATE-ALBUM
  - COMP-APP
  given:
  - User has photos
  when:
  - User creates album
  then:
  - Album appears in list
  - Photos grouped by date
```
