# Map Entity Workflow

Map a domain concept, data model, or field to the ValueFlows 1.0 ontology.

## When to Use

- User provides a domain entity (e.g. "an invoice", "a user", "a stock item") and wants to know its VF equivalent
- User wants to align an existing data model to VF classes/properties
- User needs a mapping table between their schema and VF IRIs

## Steps

### 1. Load Ontology Reference

Read `ontology.md` for the full class and property reference.

### 2. Understand the Domain Entity

Extract from the user's description:

- What the entity **represents** (a thing, an event, a plan, an agreement?)
- Its **relationships** to other entities (owns, initiates, receives, specifies?)
- Whether it is **instantiated** (a real thing) or a **specification/template**
- The **lifecycle stage**: is it observed, planned, or promised?

### 3. Identify the Best-Fit VF Layer and Class

Apply this decision tree:

```
Is it something physical or digital that gets tracked?
  → vf:EconomicResource (or vf:ResourceSpecification if it's a type/template)

Is it something that happened (a flow, transaction, transfer)?
  → vf:EconomicEvent

Is it a person, organization, or non-human with agency?
  → vf:Person / vf:Organization / vf:EcologicalAgent (all sub-classes of vf:Agent)

Is it an activity that transforms inputs to outputs?
  → vf:Process (or vf:RecipeProcess if it's a template)

Is it something desired or estimated (one party)?
  → vf:Intent

Is it a bilateral promise (two parties agreed)?
  → vf:Commitment

Is it a mutual agreement with reciprocal obligations?
  → vf:Agreement

Is it a published offer or request?
  → vf:Proposal

Is it a template/recipe for producing something?
  → vf:Recipe / vf:RecipeProcess / vf:RecipeFlow

Is it a quantity with a unit?
  → vf:Measure + vf:Unit

Is it a geographic location?
  → vf:SpatialThing
```

### 4. Map Fields to VF Properties

For each field in the domain entity, identify the matching VF object or datatype property:

- Check the domain class's properties in `ontology.md`
- Note domain/range constraints
- Flag fields with no direct VF equivalent — suggest `vf:classifiedAs` or `vf:note` as fallback

### 5. Output

Provide:

**Class Mapping Table**

| Domain Entity | VF Class | VF IRI | Notes |
|---------------|----------|--------|-------|
| Invoice | vf:Commitment or vf:Agreement | `vf#Commitment` | Depends on whether bilateral |

**Property Mapping Table**

| Domain Field | VF Property | VF IRI | Range |
|--------------|-------------|--------|-------|
| amount | vf:resourceQuantity | `vf#resourceQuantity` | vf:Measure |
| due_date | vf:due | `vf#due` | xsd:dateTimeStamp |

**JSON-LD Example** (concise, showing key properties):

```json
{
  "@context": { "vf": "https://w3id.org/valueflows/ont/vf#" },
  "@type": "vf:Commitment",
  "vf:resourceQuantity": {
    "@type": "vf:Measure",
    "vf:hasNumericalValue": 100,
    "vf:hasUnit": { "vf:symbol": "USD" }
  },
  "vf:due": "2026-05-01T00:00:00Z"
}
```

**Unmapped fields** — list any domain fields with no direct VF mapping and explain why.
