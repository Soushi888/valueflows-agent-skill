# Validate Mapping Workflow

Validate an existing mapping against the ValueFlows 1.0 specification — check class applicability, property domain/range constraints, and semantic correctness.

## When to Use

- User has a mapping table, code, or description and wants to verify it's correct VF
- User is unsure whether they've chosen the right VF class for a domain entity
- User wants to check whether property usage violates domain/range constraints
- User needs a review before implementing a VF-based data model

## Steps

### 1. Load Ontology Reference

Read `ontology.md` for the full class and property reference.

### 2. Parse the User's Mapping

Accept any of these formats:

- A mapping table (domain entity → VF class, domain field → VF property)
- TypeScript/GraphQL code with VF annotations
- JSON-LD snippet
- Natural language description ("I'm using EconomicEvent for invoices")

Extract each claim:

- `[domain entity] maps to [vf:Class]`
- `[domain field] maps to [vf:property]`

### 3. Validate Each Class Mapping

For each `domain entity → vf:Class` claim, check:

| Check | Pass Condition |
|-------|----------------|
| IRI exists | Class is in the VF 1.0 ontology |
| Semantic fit | Entity description matches the VF class definition |
| Layer fit | Lifecycle stage matches (observed → EconomicEvent, planned → Intent/Commitment, template → Recipe*) |
| Instantiation | Real instance uses the class; kind/type uses ResourceSpecification/ProcessSpecification |

### 4. Validate Each Property Mapping

For each `domain field → vf:property` claim, check:

| Check | Pass Condition |
|-------|----------------|
| IRI exists | Property is in the VF 1.0 ontology |
| Domain match | The class being annotated is in the property's domain |
| Range match | The value type matches the property's range |
| Cardinality fit | Single value vs. multiple values is appropriate |
| Semantic fit | The meaning of the field matches the property description |

### 5. Output Validation Report

Produce a structured report:

```
## Validation Report

### Summary
| Total Claims | PASS | WARN | FAIL |
|---|---|---|---|
| N | n | n | n |

### Class Mappings
| Domain Entity | Mapped To | Status | Reason |
|---|---|---|---|
| Invoice | vf:Commitment | ✅ PASS | A commitment is a planned economic flow scheduled by one agent to another — matches bilateral invoice |
| StockItem | vf:EconomicEvent | ❌ FAIL | EconomicEvent is an observed flow, not a tracked thing. Use vf:EconomicResource instead |

### Property Mappings
| Domain Field | Mapped To | Status | Reason |
|---|---|---|---|
| amount | vf:resourceQuantity | ✅ PASS | Correct — resourceQuantity domain is the flow classes; range is vf:Measure |
| due_date | vf:hasEnd | ⚠️ WARN | Valid but vf:due is more semantically precise for expected completion dates on commitments |
| seller_id | vf:provider | ✅ PASS | Provider is the agent who initiates the event/commitment |

### Corrective Suggestions
- Replace `vf:EconomicEvent` with `vf:EconomicResource` for StockItem
- Consider using `vf:due` instead of `vf:hasEnd` for the invoice due date
```

**Status codes:**

- `✅ PASS` — correct per VF 1.0 spec
- `⚠️ WARN` — valid but a more precise VF concept exists, or the mapping works but is non-idiomatic
- `❌ FAIL` — violates domain/range constraints, class doesn't exist, or semantic mismatch
