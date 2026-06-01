# Examples

## Example 1: Weak Output Versus Brief Decode

### Source Snippet

```text
Create a pavilion for the campus courtyard using only cardboard and string. Teams may use up to 20 cardboard sheets. The pavilion must fit within a 3m x 3m area and be completed during the final workshop on May 12 from 09:00 to 15:00. Submit one A1 board and a short process report. Extra materials are not allowed. The project should explore "temporary shelter" and will be reviewed for material intelligence, structural stability, and visitor experience.
```

### Weak Output

```md
The task is to create a cardboard pavilion about temporary shelter. Students should make sure it is stable, attractive, and completed on time. They also need to submit a board and report.
```

Why this is weak:

- It flattens hard requirements and evaluation criteria.
- It omits the 3m x 3m size limit.
- It omits the exact workshop time.
- It omits the material ban.
- It gives no ambiguity questions or action hierarchy.

### Better Brief Decode

```md
# Brief Decode

## 1. Core Task

Create a temporary shelter pavilion for the campus courtyard using only cardboard and string. The work must fit inside a 3m x 3m area and be completed during the May 12 workshop.

The deeper success condition is not only making a pavilion form, but proving material intelligence, structural stability, and visitor experience under strict material and time constraints.

## 2. Non-negotiables

| Category | Requirement | Source Evidence | Risk |
|---|---|---|---|
| Material | Use only cardboard and string | "using only cardboard and string"; "Extra materials are not allowed" | High |
| Quantity | Use up to 20 cardboard sheets | "up to 20 cardboard sheets" | High |
| Size | Fit within 3m x 3m | "must fit within a 3m x 3m area" | High |
| Time | Complete on May 12, 09:00-15:00 | "completed during the final workshop..." | High |

## 3. Deliverables

| Deliverable | Format | Deadline | Status |
|---|---|---|---|
| Pavilion | 1:1 physical build | May 12, 15:00 | Explicit |
| Presentation board | One A1 board | Not specified | Explicit, deadline unclear |
| Process report | Short report | Not specified | Explicit, deadline unclear |

## 5. Implied Criteria

- Material intelligence: the pavilion should show why cardboard and string are used structurally, not decoratively.
- Visitor experience: the pavilion should define how people approach, enter, pause, or perceive shelter.

## 6. Ambiguities

| Ambiguous Point | Question To Ask | Priority |
|---|---|---|
| Board and report deadline | Are the A1 board and process report due before, during, or after the workshop? | P0 |
| String amount | Is there a maximum length or type of string? | P1 |

## 7. Priority Map

- P0: Confirm submission timing and material limits.
- P1: Prototype a stable cardboard-string structural system.
- P2: Refine visitor experience and presentation clarity.
```

