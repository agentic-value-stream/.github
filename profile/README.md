# Agentic Value Stream

> **A Value Stream in which one or more material portions of value realization are performed through agentic participation, where an authorized actor is entrusted with an intended outcome or progression objective and is able to interpret relevant context and select permissible actions or progression paths within a bounded authority rather than merely executing a completely predetermined sequence.**
> Canonical definition per CR-ES-005 and ADR-ES-005, with the accepted qualification framework (CR-VAS-002 / ES-ADR-052) layered on top. Carried forward into this organization as the authoritative space on the concept.

**This organization is the organizing portfolio of the Agentic Value Stream concept.** One concept, developed in the open, under governance, with every asset it needs to mature: a canonical record, a normative specification, a governance trail, worked examples, cross-authority mappings, reproducible visuals, and a conformance harness.

---

## Concept identity

| Field                | Value                                                                 |
| -------------------- | -------------------------------------------------------------------- |
| Concept ID           | `ES:CONCEPT:agentic-value-stream` (identifier preserved for continuity with the founding record) |
| Canonical name       | Agentic Value Stream                                                 |
| Status               | `Candidate`                                                          |
| Version              | 1.7.0                                                                |
| Concept type         | `agentic-value-stream`                                              |
| Specializes          | `ES:CONCEPT:value-stream`                                            |
| Founding decisions   | CR-ES-005 + ADR-ES-005 (Enterprise-Semantics), extended by CR-VAS-002 to CR-VAS-010 |
| Governed by          | This organization (`agentic-value-stream`)                           |
| License              | Apache-2.0 (all repositories)                                        |

---

## Why a dedicated organization

The Agentic Value Stream began as an investigation inside the [Enterprise-Semantics](https://github.com/Enterprise-Semantics) organization: a hypothesis, then a governed decision (CR-ES-005 + ADR-ES-005), then a canonical concept record. The concept then acquired a full semantic body: one canonical definition, eight characteristics, seven properties, five relationships, seven invariants, and three cross-authority mappings.

A concept with that much structure earns its own space. This organization is that space. Every repository here exists to ensemble and grow this one concept, and only this concept:

- **Define it**: the canonical structured record, in YAML, machine-accessible.
- **Specify it**: a normative specification others can conform to.
- **Govern it**: ADRs, CRs, and Findings; the concept is governed here, not just described.
- **Show it**: worked examples that demonstrate agentic value streams in action.
- **Map it**: assertions to Enterprise-Semantics, WSF, and OpenDEA; mappings, not copies.
- **Draw it**: reproducible diagrams, versioned beside the concept.
- **Verify it**: a conformance harness that keeps the record honest.

The single source of truth is the [`agentic-value-stream`](https://github.com/agentic-value-stream/agentic-value-stream) repository. Every other repository supports it. Not eight competing sources of truth: one authority plus its supporting repositories.

---

## Visual guides

Each visual below is a governed view of the concept. Every heading is an anchor; link to it directly from issues, ADRs, specs, and external documents (for example `#visual-3-the-eight-characteristics`). Sources for every diagram live in [`agentic-value-stream-visuals`](https://github.com/agentic-value-stream/agentic-value-stream-visuals).

### Visual 1: Semantic Position in the Enterprise Stack

```mermaid
graph TD
    WSF["WSF
    World Semantic Foundation
    foundational semantics"] -->|foundation grounding| AVS["AGENTIC VALUE STREAM
    this organization
    enterprise semantic grounding for the concept"]
    AVS -->|formalization| ODEA["OpenDEA
    enterprise architecture metamodel"]
    ODEA -->|instances| CAT["DEA Catalogs
    cataloged instances"]
    AVS --> RES["Research
    findings, hypotheses"]
    AVS --> CON["Concepts
    canonical record"]
    AVS --> MAP["Mappings
    ES, WSF, OpenDEA"]
```

**Explanation.** The Agentic Value Stream sits in the enterprise semantic layer: grounded from above by WSF, feeding formalization downward into OpenDEA, which in turn is instantiated by DEA Catalogs. The arrows represent semantic reference, specialization, alignment, and mapping: **not ownership transfer**. WSF remains the authority for foundational semantics; Enterprise-Semantics remains the authority for its governed enterprise scope; OpenDEA remains the authority for its metamodel. This organization carries the concept forward within the enterprise semantic layer.

### Visual 2: Definition Decomposition

```mermaid
graph TD
    D["Canonical definition"] --> P1["A Value Stream
    parent semantics fully preserved"]
    D --> P2["one or more stages
    agentic participation may be localized
    mixed realization is valid"]
    D --> P3["materially realized through agentic behavior
    not incidental, not cosmetic"]
    D --> P4["enabling
    delegated interpretation
    action selection
    coordination
    adaptation
    execution"]
    D --> P5["toward stakeholder value realization
    outcome orientation"]
```

**Explanation.** The definition has five load-bearing parts. It is a Value Stream first: the parent construct is not replaced. Agentic realization must be **material**: one or more stages genuinely realized through agentic behavior, with the five enabled behaviors from the definition. And it remains directed at stakeholder value: agentic behavior serves outcomes, not task execution for its own sake.

### Visual 3: The Eight Characteristics

```mermaid
graph TD
    C["Agentic Value Stream
    ADR-ES-005 §4"] --> C1["Delegated Intent
    §4.1"]
    C --> C2["Contextual Interpretation
    §4.2"]
    C --> C3["Dynamic Action Selection
    §4.3"]
    C --> C4["Agentic Coordination
    §4.4"]
    C --> C5["Adaptive Progression
    §4.5"]
    C --> C6["Bounded Authority
    §4.6"]
    C --> C7["Intervention
    §4.7"]
    C --> C8["Outcome Orientation
    §4.8"]
```

**Explanation.** Per ADR-ES-005 §4, an Agentic Value Stream may exhibit one or more of these eight characteristics: an established or delegated intent guides behavior; context is interpreted during value realization rather than fully predetermined; actions and paths are selected dynamically; agents may coordinate participants, services, processes, and other agents within their authority; progression through stages adapts to new information; all of this operates inside explicitly bounded authority; human intervention, escalation, approval, or oversight may remain part of the stream; and behavior stays directed at stakeholder outcomes.

The characteristics are not jointly required. Coverage is contextual, not binary at the stream level: a value stream may contain conventional execution, automated execution, human decision, agentic decision, agentic coordination, and human intervention together, and it qualifies on the materiality of its agentic participation.

### Visual 4: Concept Properties

```mermaid
graph TD
    subgraph required["Required properties"]
        R1["agentic_scope
        stages, decisions, execution areas
        with material agentic participation"]
        R2["delegated_intent
        the intent guiding agentic participation"]
        R3["authority_context
        the authority within which participation occurs"]
    end
    subgraph optional["Optional properties"]
        O1["decision_boundary
        decisions interpretable or selectable agentically"]
        O2["intervention_model
        human-in-loop, human-on-loop,
        human-over-loop, mixed, none-specified"]
        O3["adaptation_scope
        where contextual adaptation is permitted"]
        O4["realization_mode
        mixed, predominantly-agentic,
        agentic-partial, agentic-coordinated"]
    end
```

**Explanation.** Three properties are mandatory for any instance of the concept: you must say **where** agentic behavior participates (`agentic_scope`), **why** it participates (`delegated_intent`), and **under whose authority** (`authority_context`). Four are optional refinements: which decisions may be delegated, how humans intervene, where adaptation is permitted, and how the realization is mixed. Per CR-ES-005 §5 + §9 + §10 and ADR-ES-005 §4 + §8.

### Visual 5: Relationship Model

```mermaid
graph TD
    AVS["Agentic Value Stream"] -->|specializes| VS["Value Stream
    ES:CONCEPT:value-stream"]
    AVS -->|realizes| SV["Stakeholder Value
    external:concept:stakeholder-value"]
    AVS -->|contains| ST["Value Stage
    ES:CONCEPT:value-stage"]
    AVS -->|engages| AG["Agent
    ES:CONCEPT:agent"]
    AVS -->|agent-realizes| ST
```

**Explanation.** Five canonical relationships define the concept's place in the semantic web. Agentic Value Stream **specializes** Value Stream (type-specialisation, not replacement). It **realizes** Stakeholder Value end to end, inherited from the parent. It **contains** Value Stages: the Value Stage construct is preserved, and notably no "Agentic Value Stage" concept is introduced (ADR-ES-005 §6, rejected alternative 18.6). It **engages** Agents, and a Value Stage may be **agent-realized**. Agent semantics are inherited from CR-ES-004 §5.

### Visual 6: Intervention Model

```mermaid
graph LR
    IM["intervention_model"] --> I1["human-in-loop
    human approves each significant action"]
    IM --> I2["human-on-loop
    human supervises and can interject"]
    IM --> I3["human-over-loop
    human governs boundaries and outcomes"]
    IM --> I4["mixed
    combination of the above"]
    IM --> I5["none-specified
    intervention not yet declared"]
```

**Explanation.** Per CR-ES-005 §5 + ADR-ES-005 §4.7, an agentic value stream declares where humans remain part of the stream. This is a first-class property of the concept, not an afterthought: bounded authority (characteristic §4.6) and intervention (characteristic §4.7) together define the human oversight envelope of the stream.

### Visual 7: Invariants: What the Concept Is Not

```mermaid
graph TD
    N["Agentic Value Stream
    invariants AVS-INV-001 to 013"] --> N1["IS a Value Stream
    NOT a replacement, not a parallel construct"]
    N --> N2["Agentic participation may be localized
    mixed realization is valid"]
    N --> N3["does NOT imply Autonomous Value Stream"]
    N --> N4["does NOT require AI"]
    N --> N5["does NOT imply Automation"]
    N --> N6["does NOT redefine Process, Activity,
    Task, or Workflow"]
    N --> N7["does NOT establish Agentic Workflow
    or Agentic Operations; held for separate ADRs"]
    N --> N8["is NOT deterministic automation
    a predetermined sequence is a different construct"]
```

**Explanation.** The negative space of the concept is as deliberate as the positive space. Agentic is a semantic-property overlay, not an AI claim, not an automation claim, and not autonomy. The concept does not silently absorb neighboring constructs; Agentic Workflow and Agentic Operations were explicitly held for their own future decisions. These invariants prevent the most common misreadings of "agentic".

The authoritative record carries thirteen invariants (AVS-INV-001 to AVS-INV-013). The eight shown above are the ones that define the boundary. The remaining five constrain realisation rather than scope: value-realisation effect (AVS-INV-008), AI-not-required (AVS-INV-009), autonomy-not-required (AVS-INV-010), automation-not-required (AVS-INV-011), and determinism-exclusion (AVS-INV-012). The full set is normative and lives in the authority repository.

### Visual 8: Concept Lifecycle

```mermaid
graph LR
    S1["Candidate"] --> S2["Investigating"] --> S3["Proposed"] --> S4["Established"] --> S5["Canonical"] --> S6["Mapped"] --> S7["Deprecated or Retired"]
```

**Explanation.** The concept itself moves through the governed semantic lifecycle. It currently holds `Candidate` status (v0.4.0) with explicit provenance. Promotion through investigating, proposed, established, canonical, mapped, and eventually deprecated or retired happens only through the governance sequence in [`agentic-value-stream-governance`](https://github.com/agentic-value-stream/agentic-value-stream-governance). Seed content is candidate until proven; published content is normative only when its lifecycle state says so. **Authority requires the appropriate semantic lifecycle state.**

### Visual 9: Repository Portfolio Map

```mermaid
graph TD
    ORG["agentic-value-stream
    the organizing portfolio"] --> AUTH["agentic-value-stream
    THE AUTHORITY
    canonical concept record"]
    ORG --> SPEC["agentic-value-stream-spec
    normative specification"]
    ORG --> GOV["agentic-value-stream-governance
    ADRs, CRs, Findings"]
    ORG --> EX["agentic-value-stream-examples
    worked examples"]
    ORG --> MAP["agentic-value-stream-mappings
    ES, WSF, OpenDEA"]
    ORG --> VIS["agentic-value-stream-visuals
    reproducible diagrams"]
    ORG --> PROBE["agentic-value-stream-test-probe
    conformance harness"]
    ORG --> GH[".github
    profile and community files"]
    AUTH -.->|derived from| SPEC
    AUTH -.->|governed by| GOV
    AUTH -.->|verified by| PROBE
```

**Explanation.** One authority, seven supporting repositories. The canonical record in the authority repository is the single source of truth; the specification, governance trail, examples, mappings, visuals, and test harness all derive from or hold it accountable. Changes enter through governance, land in the authority repository, and propagate outward.

---

### Visual 10: Binding to the Value Stream Catalog

```mermaid
graph TD
    CAT["DEA Value Stream catalog
    technehub-labs/dea-catalog-value-streams
    111 canonical entries"] -->|qualification candidate| AVS["AGENTIC VALUE STREAM
    the concept"]
    AVS -->|overlay applied per stage| OVL["agentic_scope
    delegated_intent
    authority_context"]
    OVL -->|qualified instance| INST["Catalogued value stream
    that satisfies the qualification rule"]
    CAT -.->|not modified| NOTE["no_modification
    referenced by identifier"]
```

**Explanation.** The concept is a type-level qualification overlay. The catalog is the definitive standard catalogue of value streams and holds instances. A catalogued value stream becomes an Agentic Value Stream when one or more of its stages are materially realized through agentic participation, with an entrusted intent, a bounded authority, contextual interpretation, and action selection. The catalog is referenced by identifier and never modified: qualification is asserted against an entry, and the agentic participation is carried by an overlay, not by edits to the entry.

## Repository portfolio

| Repository                      | Purpose                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| [agentic-value-stream](https://github.com/agentic-value-stream/agentic-value-stream) | The authority repository. Canonical structured semantic source (YAML): concept record, identifier registry, provenance. Single source of truth. |
| [agentic-value-stream-spec](https://github.com/agentic-value-stream/agentic-value-stream-spec) | Normative specification: definition decomposition, eight characteristics, properties, invariants, lifecycle, conformance requirements. |
| [agentic-value-stream-governance](https://github.com/agentic-value-stream/agentic-value-stream-governance) | ADRs, CRs, Findings, workflow templates. Where the concept is governed, not just described. |
| [agentic-value-stream-examples](https://github.com/agentic-value-stream/agentic-value-stream-examples) | Worked agentic value stream models and reference applications. |
| [agentic-value-stream-mappings](https://github.com/agentic-value-stream/agentic-value-stream-mappings) | Bi-directional mapping assertions: AVS to Enterprise-Semantics, AVS to WSF, AVS to OpenDEA, and AVS to the DEA Value Stream catalog. Mappings, not copies. |
| [agentic-value-stream-visuals](https://github.com/agentic-value-stream/agentic-value-stream-visuals) | Mermaid, PlantUML, and SVG sources; reproducible, versioned diagrams of the concept. |
| [agentic-value-stream-test-probe](https://github.com/agentic-value-stream/agentic-value-stream-test-probe) | Conformance harness: schema validation, ID uniqueness, broken-reference detection, mapping integrity, lifecycle validity. |
| [.github](https://github.com/agentic-value-stream/.github) | Organization profile and shared community files (this page). |

---

## Human and machine access are both first-class

**Human.** A person should be able to navigate concept, definition, characteristics, properties, relationships, rationale, sources, mappings, and examples without understanding the underlying data representation.

**Machine.** A machine should be able to retrieve `concept_id`, `canonical_name`, `definition`, `status`, `version`, `relationships`, `aliases`, `classifications`, `provenance`, and `mappings` from structured YAML or JSON without scraping Markdown.

**Human-readable Markdown, including this page, is a presentation of the semantic model, not its machine source of truth.**

---

## Governance

- **Decisions**: architectural decisions and change requests live in [`agentic-value-stream-governance`](https://github.com/agentic-value-stream/agentic-value-stream-governance) as ADRs and CRs.
- **Founding provenance**: the definition and semantic body originate from CR-ES-005 + ADR-ES-005 in the [Enterprise-Semantics](https://github.com/Enterprise-Semantics) organization, extended by the accepted framework series CR-VAS-002 to CR-VAS-010 and ported here under CR-AVS-0001 and ADR-AVS-0001. The founding decisions superseded the earlier profile hypothesis (FND-ES-AG-002); specialisation, not profiling, is the canonical reading.
- **Upstream reconciliation**: the authority repository carries the authoritative concept record with explicit provenance naming the upstream artefact it was taken from. The concept is governed here; the upstream record remains the provenance of record.
- **Authorship**: all commits are authored by [@emmanuel-a-otchere](https://github.com/emmanuel-a-otchere). Proposing agents may prepare changes; the human is the approver.
- **Style**: en-dash and em-dash do not appear in authored content; colons and semicolons are used consistently.

### Contribution workflow

```mermaid
graph LR
    F["Finding
    candidate hypothesis"] --> A["ADR
    governed decision"] --> C["CR
    implementable change"] --> P["PR
    against target repository"] --> CI["CI
    conformance + schema validation"] --> R["Release
    semantic version tag"]
```

See [CONTRIBUTING.md](https://github.com/agentic-value-stream/.github/blob/main/CONTRIBUTING.md) for the full process and templates.

---

## Related authorities

- [Enterprise-Semantics](https://github.com/Enterprise-Semantics): the organization where this concept was founded and decided (CR-ES-005 + ADR-ES-005).
- [World Semantic Foundation](https://github.com/world-semantic-foundation): upstream foundational semantics; this concept specialises WSF Value Stream.
- [OpenDEA](https://github.com/opendea): downstream enterprise architecture metamodel; this concept specialises OpenDEA Value Stream.
- [technehub-labs/dea-catalog-value-streams](https://github.com/technehub-labs/dea-catalog-value-streams): the definitive standard catalogue of value streams; this organisation qualifies catalogued entries against the concept without modifying the catalogue.

---

## License

All repositories in this organization are licensed under the **Apache License 2.0**. See the LICENSE file in each repository.