# Output Schema

Use this reference before generating HTML. The visual layer must be rendered from this decoded structure, not directly from the raw brief.

Do not expose this schema to the user unless useful.

## Brief Decode Data Shape

```json
{
  "metadata": {
    "title": "",
    "document_type": "",
    "output_language": "",
    "confidence_note": ""
  },
  "core_task": {
    "summary": "",
    "success_condition": "",
    "surface_vs_deeper_objective": ""
  },
  "non_negotiables": [
    {
      "category": "",
      "requirement": "",
      "risk": "High | Medium | Low",
      "evidence": "",
      "status": "Explicit | Inferred | Unclear"
    }
  ],
  "deliverables": [
    {
      "name": "",
      "format": "",
      "quantity": "",
      "deadline": "",
      "submission_method": "",
      "status": "Explicit | Inferred | Unclear",
      "evidence": ""
    }
  ],
  "constraints": {
    "time": [],
    "location": [],
    "materials_tools": [],
    "format_technical": [],
    "eligibility_stakeholders": [],
    "safety_compliance": [],
    "process": []
  },
  "implied_criteria": [
    {
      "criterion": "",
      "label": "Inferred | Suggested by the brief | Needs confirmation",
      "evidence": "",
      "execution_impact": ""
    }
  ],
  "ambiguities": [
    {
      "point": "",
      "why_ambiguous": "",
      "question": "",
      "priority": "P0 | P1 | P2"
    }
  ],
  "priority_map": {
    "p0_blockers": [],
    "p1_core_delivery": [],
    "p2_enhancements": []
  },
  "action_plan": [
    {
      "step": "",
      "action_verb": "",
      "object": "",
      "outcome": ""
    }
  ],
  "quick_checklist": {
    "confirm": [],
    "execute": [],
    "submit": []
  }
}
```

## Missing Values

Use `Not specified` for missing factual fields.

Use `Needs confirmation` for uncertain interpretations.

Do not invent fields to make the HTML look complete.

