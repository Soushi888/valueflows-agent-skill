# Generate Types Workflow

Generate typed code structures from ValueFlows 1.0 classes — TypeScript interfaces, GraphQL schema, or JSON-LD context.

## When to Use

- User wants TypeScript types for VF classes to use in a project
- User needs a GraphQL schema implementing VF
- User wants a JSON-LD `@context` document for VF data
- User needs to serialize domain objects as VF-compliant linked data

## Steps

### 1. Load Ontology Reference

Read `ontology.md` for the full class and property reference.

### 2. Identify Target Format and Scope

Determine from the user's request:

- **Format:** TypeScript | GraphQL | JSON-LD context | all three
- **Scope:** specific classes (e.g. "just EconomicEvent and Agent") or a full layer (e.g. "the core layer")
- **Style preferences:** optional fields marked with `?`, enums for fixed vocabulary, strict vs. permissive

### 3. Generate the Code

#### TypeScript

- Use `interface` for VF classes
- Properties marked `?` unless required by the spec
- Object properties use the interface type; datatype properties use primitive types
- Include a JSDoc comment with the VF IRI for each interface and property
- Use `string` for IRIs (or `URL` if the project prefers)
- For `vf:Measure`, generate a `Measure` interface with `hasNumericalValue` and `hasUnit`
- For `vf:Action`, generate a string union of the standard action verbs

**Example:**

```typescript
/** https://w3id.org/valueflows/ont/vf#EconomicEvent */
interface EconomicEvent {
  /** vf:action — The kind of flow */
  action: VfAction;
  /** vf:provider — Agent who initiates the event */
  provider?: Agent;
  /** vf:receiver — Agent the event is for */
  receiver?: Agent;
  /** vf:resourceInventoriedAs — Resource involved in the flow */
  resourceInventoriedAs?: EconomicResource;
  /** vf:resourceQuantity — Amount of resource */
  resourceQuantity?: Measure;
  /** vf:effortQuantity — Amount of effort */
  effortQuantity?: Measure;
  /** vf:hasPointInTime — When the event occurred */
  hasPointInTime?: string; // xsd:dateTimeStamp
  /** vf:note */
  note?: string;
}

type VfAction =
  | 'consume' | 'produce' | 'use' | 'work' | 'cite'
  | 'transfer' | 'transfer-all-rights' | 'transfer-custody'
  | 'move' | 'raise' | 'lower' | 'accept' | 'modify'
  | 'dropoff' | 'pickup' | 'deliver-service';
```

#### GraphQL

- Use `type` for VF classes, `enum` for action vocabulary
- Follow GraphQL naming conventions (no colons, PascalCase types)
- Include comments with VF IRIs
- Use `ID` for IRI references to other objects; use scalar types for datatype properties
- Add `input` types for mutations if user needs them

**Example:**

```graphql
"""https://w3id.org/valueflows/ont/vf#EconomicEvent"""
type EconomicEvent {
  """vf:action"""
  action: VfAction!
  """vf:provider"""
  provider: Agent
  """vf:receiver"""
  receiver: Agent
  """vf:resourceQuantity"""
  resourceQuantity: Measure
  """vf:hasPointInTime"""
  hasPointInTime: String
}

enum VfAction {
  CONSUME
  PRODUCE
  USE
  WORK
  TRANSFER
  # ... etc
}
```

#### JSON-LD Context

- Generate a `@context` document mapping short names to VF IRIs
- Include the `vf:` prefix declaration
- Map each class and property to its full IRI
- Add `@type` mappings for datatype properties (e.g. `xsd:dateTimeStamp`)

**Example:**

```json
{
  "@context": {
    "vf": "https://w3id.org/valueflows/ont/vf#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "EconomicEvent": "vf:EconomicEvent",
    "action": "vf:action",
    "provider": { "@id": "vf:provider", "@type": "@id" },
    "receiver": { "@id": "vf:receiver", "@type": "@id" },
    "resourceQuantity": "vf:resourceQuantity",
    "hasPointInTime": { "@id": "vf:hasPointInTime", "@type": "xsd:dateTimeStamp" }
  }
}
```

### 4. Annotate Unmapped Concepts

If the user's scope includes concepts not directly in VF (e.g. custom fields), note them explicitly and suggest `vf:classifiedAs` or `vf:note` as extension points.

### 5. Output

Deliver the generated code in fenced code blocks with language tags. For multiple formats, use separate blocks. Include a brief mapping summary table if the scope is large.
