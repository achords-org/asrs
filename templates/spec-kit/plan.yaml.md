# /speckit.plan - ASRS Output Template

## Instruction

Generate a technical implementation plan in ASRS format.

## Input

The user provides:
- Tech stack choices
- Architecture decisions
- Constraints

## Output Format

Update the ASRS spec with technical details:

```yaml
# Add to existing spec.yaml

components:
- id: COMP-{NAME}
  type: {Type}
  technology: {Technology from user}
  responsibilities:
  - {Responsibility}
  creates:
  - RES-{NAME}
  reads:
  - RES-{NAME}
  verify:
  - MUST {Technical requirement}
  - SHOULD {Performance requirement}

resources:
- id: RES-{NAME}
  type: {Type}
  schema:
  - 'field: type'
```

## Validation

After generation, validate:
```bash
python3 path/to/asrs-validator.py .specify/specs/{name}.asrs.yaml
```

## Example

Input:
> Use Vite with vanilla HTML/CSS/JS. SQLite for metadata.

Update spec:
```yaml
components:
- id: COMP-APP
  type: Frontend
  technology: Vite + Vanilla JS
  responsibilities:
  - Render UI
  - Handle interactions
  - Manage state
  creates:
  - RES-ALBUMS
  - RES-PHOTOS
  verify:
  - MUST use vanilla JS (no frameworks)
  - MUST work offline

- id: COMP-DB
  type: Library
  technology: SQLite
  responsibilities:
  - Store metadata
  - Query photos
  creates:
  - RES-ALBUMS
  - RES-PHOTOS
  verify:
  - MUST persist data locally
  - MUST support CRUD operations

resources:
- id: RES-ALBUMS
  type: Table
  schema:
  - 'id: uuid'
  - 'name: string'
  - 'date: timestamp'
  - 'created_at: timestamp'

- id: RES-PHOTOS
  type: Table
  schema:
  - 'id: uuid'
  - 'album_id: uuid'
  - 'path: string'
  - 'metadata: json'
```
