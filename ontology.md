# ValueFlows 1.0 Ontology Reference

**Namespace prefix:** `vf:`
**Namespace URI:** `https://w3id.org/valueflows/ont/vf#`
**Version:** 1.0.0
**License:** CC-BY-SA 4.0

## References

- Spec overview: https://www.valueflo.ws/specification/spec-overview/#source-specification
- Ontology IRI: https://w3id.org/valueflows/ont/vf
- TTL source: https://codeberg.org/valueflows/pages/src/branch/main/assets/all_vf.TTL

---

## Core Economic Layer

The fundamental REA (Resources, Events, Agents) layer — what actually happens.

### Classes

| Class | IRI | Description |
|-------|-----|-------------|
| `vf:EconomicResource` | `vf#EconomicResource` | Economic or environmental things (material or digital), media of exchange, which agents agree should be accounted for and inventoried |
| `vf:EconomicEvent` | `vf#EconomicEvent` | An observed economic flow — creation or change in quantity, location, accountability, or responsibility of a resource |
| `vf:Agent` | `vf#Agent` | An identifiable entity that can commit to and/or perform economic/ecological activity under its own power or authority |
| `vf:Person` | `vf#Person` | A human being. Sub-class of Agent |
| `vf:Organization` | `vf#Organization` | A functional structure (formal or informal) with its own agency. Sub-class of Agent |
| `vf:EcologicalAgent` | `vf#EcologicalAgent` | A non-human being or ecosystem with agency. Sub-class of Agent |
| `vf:Process` | `vf#Process` | An activity that changes inputs into outputs by transforming or transporting economic resources |
| `vf:Action` | `vf#Action` | An action verb defining the kind of flow and its behavior (consume, produce, transfer, etc.) |
| `vf:Measure` | `vf#Measure` | A quantity expressed as a numeric value with a unit of measure |
| `vf:Unit` | `vf#Unit` | A standard unit of measure. Sub-class of OM-2 Unit |
| `vf:ResourceSpecification` | `vf#ResourceSpecification` | Specifies the kind of economic or environmental resource (material, digital, service, currency, skill) |
| `vf:ProcessSpecification` | `vf#ProcessSpecification` | Specifies the kind of process |
| `vf:SpatialThing` | `vf#SpatialThing` | Data that locates something relative to Earth (fixed location) |
| `vf:BatchLotRecord` | `vf#BatchLotRecord` | Document containing detail about production of a particular batch or lot |

### Object Properties — EconomicResource

| Property | Range | Description |
|----------|-------|-------------|
| `vf:accountingQuantity` | Measure | Current amount for which agent has primary rights/responsibilities (ownership) |
| `vf:onhandQuantity` | Measure | Current amount under direct control of the agent (physically present) |
| `vf:primaryAccountable` | Agent | Agent with primary rights/responsibilities for this resource |
| `vf:conformsTo` | ResourceSpecification | Primary resource specification/definition |
| `vf:currentLocation` | SpatialThing | Current physical location |
| `vf:containedIn` | EconomicResource | Container resource (e.g. tool kit containing this tool) |
| `vf:contains` | EconomicResource | Resources contained within this resource |
| `vf:unitOfEffort` | Unit | Unit used for use/work/cite actions on this resource |
| `vf:ofBatchLot` | BatchLotRecord | Batch/lot record for this resource |

### Object Properties — EconomicEvent

| Property | Range | Description |
|----------|-------|-------------|
| `vf:action` | Action | The kind of flow (consume, produce, transfer, etc.) |
| `vf:provider` | Agent | Agent who initiates the event |
| `vf:receiver` | Agent | Agent the event is for |
| `vf:resourceInventoriedAs` | EconomicResource | Economic resource involved in the flow |
| `vf:toResourceInventoriedAs` | EconomicResource | Receiver's resource (used when sender/receiver identify it differently) |
| `vf:resourceQuantity` | Measure | Amount of economic resource counted/inventoried |
| `vf:effortQuantity` | Measure | Amount of work/use/citation effort (often time-based) |
| `vf:toLocation` | SpatialThing | New location of the receiver resource |
| `vf:fulfills` | Commitment | Commitment(s) fulfilled by this event |
| `vf:settles` | Claim | Claim(s) settled by this event |
| `vf:realizationOf` | Agreement | Agreement this non-reciprocal event realizes |
| `vf:reciprocalRealizationOf` | Agreement | Agreement this reciprocal event realizes |
| `vf:corrects` | EconomicEvent | Event being corrected (initial event cannot be changed) |

### Object Properties — Process

| Property | Range | Description |
|----------|-------|-------------|
| `vf:hasInput` | EconomicEvent/Commitment/Intent | All input flows |
| `vf:hasOutput` | EconomicEvent/Commitment/Intent | All output flows |
| `vf:basedOn` | ProcessSpecification | The definition or standard for this process |
| `vf:inScopeOf` | Agent | Agent in whose context this process is executed |
| `vf:inputOf` | Process | Relates an input flow to its process |
| `vf:outputOf` | Process | Relates an output flow to its process |

### Object Properties — Agent

| Property | Range | Description |
|----------|-------|-------------|
| `vf:primaryLocation` | SpatialThing | Main place the agent is located |

### Object Properties — ResourceSpecification

| Property | Range | Description |
|----------|-------|-------------|
| `vf:defaultUnitOfResource` | Unit | Default unit for the resource itself |
| `vf:defaultUnitOfEffort` | Unit | Default unit for use/work/cite actions |

### Action Vocabulary

Standard VF action verbs and their effects on resource quantities:

| Action | accounting effect | onhand effect | location effect | accountable effect | Input/Output |
|--------|-------------------|---------------|-----------------|-------------------|--------------|
| `produce` | increment | increment | none | none | output |
| `consume` | decrement | decrement | none | none | input |
| `use` | none | none | none | none | input |
| `work` | none | none | none | none | input |
| `cite` | none | none | none | none | input |
| `transfer` | decrement/increment | none | none | receiver | neither |
| `transfer-all-rights` | decrement/increment | none | none | receiver | neither |
| `transfer-custody` | none | decrement/increment | update | none | neither |
| `move` | none | decrement/increment | update | none | neither |
| `raise` | increment | increment | none | none | neither |
| `lower` | decrement | decrement | none | none | neither |
| `accept` | none | none | none | none | input |
| `modify` | none | none | none | none | output |
| `dropoff` | none | decrement | update | none | output |
| `pickup` | none | increment | update | none | input |
| `deliver-service` | none | none | none | none | output |

---

## Planning Layer

What is intended or promised — the planning dimension.

### Classes

| Class | IRI | Description |
|-------|-----|-------------|
| `vf:Intent` | `vf#Intent` | A desired/proposed/planned/estimated economic flow, usually one agent, which could become a commitment/event |
| `vf:Commitment` | `vf#Commitment` | A planned economic flow scheduled or promised by one agent to another |
| `vf:Claim` | `vf#Claim` | A claim for future economic event(s) in reciprocity for an event that already occurred |
| `vf:Plan` | `vf#Plan` | A logical collection of processes (+ optional agreements) constituting scheduled work with defined deliverables |

### Object Properties — Intent

| Property | Range | Description |
|----------|-------|-------------|
| `vf:availableQuantity` | Measure | Amount of offered resource currently available |
| `vf:minimumQuantity` | Measure | Minimum required order amount |
| `vf:satisfies` | Intent | Intent(s) satisfied by an event or commitment |

### Object Properties — Commitment

| Property | Range | Description |
|----------|-------|-------------|
| `vf:clauseOf` | Agreement | Agreement this commitment is a primary part of |
| `vf:reciprocalClauseOf` | Agreement | Agreement this commitment is a reciprocal part of |
| `vf:independentDemandOf` | Plan | Plan this commitment/intent will realize |

### Object Properties — Claim

| Property | Range | Description |
|----------|-------|-------------|
| `vf:triggeredBy` | EconomicEvent | Economic event that implied this claim |

### Object Properties — Plan

| Property | Range | Description |
|----------|-------|-------------|
| `vf:hasIndependentDemand` | Commitment | Commitments/intents this plan was created to deliver |
| `vf:planIncludes` | Process/Commitment/Intent | Processes and non-process items that constitute the plan |
| `vf:plannedWithin` | Plan | Plan this item is part of |

---

## Exchange Layer

Agreements and proposals between agents.

### Classes

| Class | IRI | Description |
|-------|-----|-------------|
| `vf:Agreement` | `vf#Agreement` | A set of reciprocal commitments among agents and/or reciprocal economic events |
| `vf:AgreementBundle` | `vf#AgreementBundle` | A grouping of agreements (e.g. bundled order line items) |
| `vf:Proposal` | `vf#Proposal` | Published requests or offers, sometimes with expected return |
| `vf:ProposalList` | `vf#ProposalList` | A grouping of proposals for publishing as a list |
| `vf:ProposalPurpose` | `vf#ProposalPurpose` | Type of proposal: `offer` or `request` |

### Object Properties — Agreement

| Property | Range | Description |
|----------|-------|-------------|
| `vf:stipulates` | Commitment | Primary commitments constituting the agreement |
| `vf:stipulatesReciprocal` | Commitment | Reciprocal commitments constituting the agreement |
| `vf:realizes` | EconomicEvent | Non-reciprocal events that realize the agreement |
| `vf:realizesReciprocal` | EconomicEvent | Reciprocal events that realize the agreement |
| `vf:bundledIn` | AgreementBundle | Bundle this agreement belongs to |

### Object Properties — Proposal

| Property | Range | Description |
|----------|-------|-------------|
| `vf:publishes` | Intent | Primary intent(s) of this proposal (used for intent matching) |
| `vf:reciprocal` | Intent | Reciprocal intent(s) — not for matching |
| `vf:purpose` | ProposalPurpose | offer or request |
| `vf:eligibleLocation` | SpatialThing | Location/area where proposal is valid |
| `vf:listedIn` | ProposalList | Lists this proposal belongs to |
| `vf:proposedTo` | Agent | Agent(s) this proposal is published to |

---

## Recipe Layer

Templates for planning processes from specification.

### Classes

| Class | IRI | Description |
|-------|-----|-------------|
| `vf:Recipe` | `vf#Recipe` | Optional instance directly specifying recipe processes included |
| `vf:RecipeProcess` | `vf#RecipeProcess` | Specifies a process in a recipe for planning |
| `vf:RecipeFlow` | `vf#RecipeFlow` | Specifies resource inflow/outflow from a recipe process, or a clause of a recipe exchange |
| `vf:RecipeExchange` | `vf#RecipeExchange` | Specifies an exchange type agreement as part of a recipe |

### Object Properties — Recipe/RecipeProcess

| Property | Range | Description |
|----------|-------|-------------|
| `vf:recipeIncludes` | RecipeProcess | Processes needed for this recipe |
| `vf:primaryOutput` | ResourceSpecification | Main resource the recipe is intended to produce |
| `vf:hasRecipeInput` | RecipeFlow | All inputs of a recipe process |
| `vf:hasRecipeOutput` | RecipeFlow | All outputs of a recipe process |
| `vf:hasDuration` | Measure | Temporal extent of the process |
| `vf:processConformsTo` | ProcessSpecification | Standard specification for this process type |

### Object Properties — RecipeFlow

| Property | Range | Description |
|----------|-------|-------------|
| `vf:recipeInputOf` | RecipeProcess | Process this flow is input to |
| `vf:recipeOutputOf` | RecipeProcess | Process this flow is output from |
| `vf:recipeClauseOf` | RecipeExchange | Exchange agreement this flow is a primary clause of |
| `vf:recipeReciprocalClauseOf` | RecipeExchange | Exchange agreement this flow is a reciprocal clause of |

---

## Effect Classes (Action Semantics)

These describe what effect an Action has — used as values on Action properties.

| Class | Description |
|-------|-------------|
| `vf:AccountableEffect` | Effect on `primaryAccountable` (updated to receiver, or not) |
| `vf:AccountingEffect` | Increment/decrement effect on `accountingQuantity` |
| `vf:OnhandEffect` | Increment/decrement effect on `onhandQuantity` |
| `vf:LocationEffect` | Effect on `currentLocation` (updated or not) |
| `vf:StageEffect` | Effect on resource stage |
| `vf:StateEffect` | Effect on resource state |
| `vf:ContainedEffect` | Effect on `containedIn` resource (updated or removed) |
| `vf:EventQuantity` | Which quantity applies: resource quantity, effort quantity, or both |
| `vf:CreateResource` | Whether the action can create a new economic resource |
| `vf:InputOutput` | Whether the action is input, output, or not applicable to a process |

---

## Key Datatype Properties

| Property | Domain | XSD Type | Description |
|----------|--------|----------|-------------|
| `vf:name` | many | string | Informal/formal textual identifier (not unique) |
| `vf:note` | many | string | Any useful textual information |
| `vf:image` | many | anyURI | URI to image (logo, avatar, photo) |
| `vf:hasBeginning` | flows/processes | dateTimeStamp | Planned/actual beginning date |
| `vf:hasEnd` | flows/processes | dateTimeStamp | Planned/actual ending date |
| `vf:hasPointInTime` | flows | dateTimeStamp | Single point in time (alternative to begin/end) |
| `vf:finished` | flows/processes | boolean | Complete or not (default false) |
| `vf:created` | many | dateTimeStamp | Date information was agreed or recorded |
| `vf:due` | Commitment | dateTimeStamp | Expected completion date |
| `vf:trackingIdentifier` | EconomicResource | string | Serial number, VIN, or other singular identifier |
| `vf:currentCurrencyLocation` | EconomicResource | string | Bank account, crypto wallet address |
| `vf:currentVirtualLocation` | EconomicResource | anyURI | Location of digital resource |
| `vf:hasNumericalValue` | Measure | numericUnion | The numeric quantity value |
| `vf:latitude` | SpatialThing | numericUnion | WGS84 latitude (decimal degrees) |
| `vf:longitude` | SpatialThing | numericUnion | WGS84 longitude (decimal degrees) |
| `vf:altitude` | SpatialThing | numericUnion | WGS84 altitude (decimal meters) |
| `vf:mappableAddress` | SpatialThing | string | Textual address mappable by software |
| `vf:substitutable` | ResourceSpecification | boolean | Can any resource of this type be freely substituted? |
| `vf:mediumOfExchange` | ResourceSpecification | boolean | Is a currency, token, credit? (default false) |
| `vf:symbol` | Unit | string | Human-readable unit symbol |
| `vf:omUnitIdentifier` | Unit | anyURI | OM-2 unit identifier for cross-network standardization |
| `vf:batchLotCode` | BatchLotRecord | string | Code/identifier for this batch or lot |
| `vf:expirationDate` | BatchLotRecord | dateTimeStamp | Date after which resource should not be used |
| `vf:unitBased` | Proposal | boolean | Unit-based quantities (price list/e-commerce)? (default false) |
| `vf:classifiedAs` | many | string | URI(s) or string tag(s) for categorization |

---

## Common Patterns

### The REA Flow

```
Intent (one agent, estimated)
  → Commitment (bilateral, promised)
    → EconomicEvent (observed, actual)
```

### Process with Input/Output

```
Process
  hasInput: EconomicEvent (action: consume/use/work)
  hasOutput: EconomicEvent (action: produce)
  basedOn: ProcessSpecification
  inScopeOf: Agent (organization executing it)
```

### Transfer between Agents

```
EconomicEvent (action: transfer)
  provider: Agent A
  receiver: Agent B
  resourceInventoriedAs: EconomicResource (A's inventory)
  toResourceInventoriedAs: EconomicResource (B's inventory)
  resourceQuantity: Measure { hasNumericalValue: 5, hasUnit: Unit }
```

### Agreement with Reciprocal Commitments

```
Agreement
  stipulates: Commitment (A provides 10 apples to B)
  stipulatesReciprocal: Commitment (B provides $20 to A)
  realizes: EconomicEvent (actual apple transfer)
  realizesReciprocal: EconomicEvent (actual payment)
```
