# Explain Concept Workflow

Explain any ValueFlows 1.0 class or property in depth — purpose, usage, relationships, and concrete examples.

## When to Use

- User asks "what is vf:EconomicEvent?"
- User wants to understand the difference between similar VF concepts
- User needs to know when to use one class vs another
- User wants to understand how a property works (domain, range, semantics)

## Steps

### 1. Load Ontology Reference

Read `ontology.md` for the full class and property reference.

### 2. Locate the Concept

Find the class or property by:

- Exact name (e.g. `EconomicEvent`, `accountingQuantity`)
- Partial name or natural language (e.g. "accounting quantity", "economic event")
- IRI (e.g. `https://w3id.org/valueflows/ont/vf#EconomicEvent`)

If the concept is not found, say so and suggest the closest match.

### 3. Explain the Concept

Provide all of:

**Definition** — restate the official VF description in plain language.

**Layer** — which ontology layer it belongs to (Core / Planning / Exchange / Recipe / Effect).

**When to Use** — concrete conditions for choosing this class/property over alternatives.

**Relationships** — for classes: list its key object properties (domain) and properties pointing to it (range). For properties: state domain, range, and whether it's an object or datatype property.

**Contrast with Similar Concepts** — address the most common points of confusion:

- `accountingQuantity` vs `onhandQuantity` (rights vs physical custody)
- `resourceInventoriedAs` vs `toResourceInventoriedAs` (sender's vs receiver's view)
- `Intent` vs `Commitment` (one-party desire vs bilateral promise)
- `Agreement` vs `Commitment` (container vs clause)
- `vf:Process` vs `vf:RecipeProcess` (actual vs template)

### 4. Show a Concrete Example

Provide a realistic JSON-LD snippet or a narrative scenario illustrating the concept in use.

**Format:**

```json
{
  "@context": { "vf": "https://w3id.org/valueflows/ont/vf#" },
  "@type": "vf:[ClassName]",
  "vf:[property]": "value"
}
```

Or a narrative:

> "A bakery (vf:Organization) consumes 5 kg of flour (vf:EconomicEvent with action: consume) from their flour inventory (vf:EconomicResource). The bakery's `onhandQuantity` of flour decreases by 5 kg."

### 5. Output Structure

```
## vf:[ConceptName]

**IRI:** `https://w3id.org/valueflows/ont/vf#ConceptName`
**Layer:** [Core / Planning / Exchange / Recipe / Effect]
**Type:** [Class / Object Property / Datatype Property]

### Definition
[Plain-language explanation]

### When to Use
[Conditions and decision rules]

### Properties / Domain+Range
[For classes: key properties. For properties: domain → range]

### Contrasts
[Similar concepts and how to choose]

### Example
[JSON-LD snippet or narrative]
```
