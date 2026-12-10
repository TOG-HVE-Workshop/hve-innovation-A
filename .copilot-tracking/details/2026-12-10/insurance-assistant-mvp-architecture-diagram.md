<!-- markdownlint-disable-file -->
# Insurance Assistant MVP Architecture

* Date: 2026-12-10
* Status: Draft for human review; planned/conceptual views, not deployment evidence.
* Session: hve-innovation-a
* Confirmed system boundary: Assistant solution, including the existing mobile app and proposed assistant backend.
* Ownership and hosting: Unknown. The proposed Azure service boundary is not a verified subscription, network, or deployment boundary.
* Sources: .copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md; .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md; .copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md; .copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md; .copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md; .copilot-tracking/details/2026-12-10/insurance-assistant-mvp-architecture-design-plan.md; .copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-architecture.md.

The user confirmed the assistant solution as the system boundary and stated that component ownership is unknown. The diagrams show a planned read-only claim-status job, not current deployed architecture. A proposed container split is used only to communicate the documented mobile-app and cloud-service responsibilities; actual separately deployable units are unknown. No deployment diagram is included because no deployment topology or infrastructure-as-code evidence is available.

The MVP is limited to one authenticated member's claim-status lookup. It requires explicit confirmation before an external read, backend authorization, source-supported status and citation, clear uncertainty, and an owner-approved human escalation route. Transaction writes, automated eligibility decisions, public inquiry flows, and a Microsoft 365 Copilot agent are outside this diagram's scope.

## Legend

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart LR
    person_legend(["`**Name**
*[Person]*
Description`"])
    sys_legend["`**Name**
*[Software System]*
Description`"]
    ctr_legend("`**Name**
*[Container]*
Description`")
    cmp_legend["`**Name**
*[Component]*
Description`"]
    ext_legend["`**Name**
*[External System]*
Description`"]
    ext_legend_store[("`**Name**
*[External Data Store]*
Description`")]
    infra_legend["`**Name**
*[Infrastructure Node]*
Description`"]

    subgraph deploy_legend["`**Parent Name** *[Deployment Node]*`"]
        subgraph deploy_nested_legend["`**Nested Name**
*[Deployment Node]*`"]
            ctr_legend_i("`**Name**
*[Container Instance]*
Description`")
        end
    end

    subgraph bnd_legend["`**Name**
*[Software System]*`"]
        ctr_legend_store[("`**Name**
*[Internal Data Store]*
Description`")]
    end

    %% Layout only: chains the entries into a single row
    person_legend ~~~ sys_legend
    sys_legend ~~~ ctr_legend
    ctr_legend ~~~ cmp_legend
    cmp_legend ~~~ ext_legend
    ext_legend ~~~ ext_legend_store
    ext_legend_store ~~~ infra_legend
    infra_legend ~~~ deploy_legend
    deploy_legend ~~~ bnd_legend

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef infrastructure fill:#b0c4de,stroke:#7b899b,color:#000000

    class person_legend person
    class sys_legend system
    class ctr_legend,ctr_legend_i,ctr_legend_store container
    class cmp_legend component
    class ext_legend,ext_legend_store external
    class infra_legend infrastructure

    style deploy_legend fill:none,stroke:#2e6295,color:#2e6295
    style deploy_nested_legend fill:none,stroke:#2e6295,color:#2e6295
    style bnd_legend fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Level 1: System Context

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_member(["`**Authenticated Member**
*[Person]*
Intended user; authorization rules remain to be verified`"])
    end

    subgraph layout_center[" "]
        sys_insurance_assistant["`**Insurance Assistant**
*[Software System]*
Provides one confirmed, read-only claim-status chat job`"]
    end

    subgraph layout_bottom[" "]
        ext_entra["`**Microsoft Entra**
*[External System]*
User-directed identity choice; tenant and flow TBD`"]
        ext_claim_status_source["`**Claim-Status Source**
*[External System]*
Authoritative system, API, owner, and access contract TBD`"]
        ext_approved_knowledge["`**Approved Knowledge Sources**
*[External System]*
Source inventory, ownership, and permission behavior TBD`"]
        ext_language_model["`**Optional Language Model Endpoint**
*[External System]*
Provider, data flow, and configuration unselected`"]
        person_support(["`**Human Support Recipient**
*[Person]*
Role and approved escalation route TBD`"])
    end

    person_member -->|"`uses the chat to request a claim-status lookup`"| sys_insurance_assistant
    sys_insurance_assistant -->|"`uses the proposed identity direction; flow TBD`"| ext_entra
    sys_insurance_assistant -->|"`reads confirmed claim status from`"| ext_claim_status_source
    sys_insurance_assistant -->|"`retrieves approved explanatory evidence from`"| ext_approved_knowledge
    sys_insurance_assistant -.->|"`optionally requests language composition from; payload TBD`"| ext_language_model
    sys_insurance_assistant -->|"`routes unresolved cases through the approved path to`"| person_support

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_member,person_support person
    class sys_insurance_assistant system
    class ext_entra,ext_claim_status_source,ext_approved_knowledge,ext_language_model external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
```

## Level 2: Containers

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_member(["`**Authenticated Member**
*[Person]*
Intended user; authorization rules remain to be verified`"])
    end

    subgraph layout_center[" "]
        subgraph sys_insurance_assistant["`**Insurance Assistant** *[Software System]*`"]
            subgraph bnd_mobile_app["`**Mobile App Interaction Boundary**
*[Trust Boundary; ownership and platform TBD]*`"]
                ctr_mobile_application("`**Existing Mobile Application**
*[Container]*
Hosts the chat; runtime and owner unverified`")
            end

            subgraph bnd_proposed_azure_service["`**Proposed Azure Service Boundary**
*[Trust Boundary; deployment and owner TBD]*`"]
                ctr_proposed_assistant_service("`**Assistant Service**
*[Container]*
Proposed logical runtime grouping; deployable units TBD`")
            end
        end
    end

    subgraph layout_bottom[" "]
        ext_entra["`**Microsoft Entra**
*[External System]*
User-directed identity choice; tenant and flow TBD`"]
        ext_claim_status_source["`**Claim-Status Source**
*[External System]*
Authoritative system, API, owner, and access contract TBD`"]
        ext_approved_knowledge["`**Approved Knowledge Sources**
*[External System]*
Source inventory, ownership, and permission behavior TBD`"]
        ext_language_model["`**Optional Language Model Endpoint**
*[External System]*
Provider, data flow, and configuration unselected`"]
        person_support(["`**Human Support Recipient**
*[Person]*
Role and approved escalation route TBD`"])
    end

    person_member -->|"`uses chat in`"| ctr_mobile_application
    ctr_mobile_application -->|"`sends a confirmed claim-status request to`"| ctr_proposed_assistant_service
    ctr_mobile_application -->|"`uses the proposed identity direction; flow TBD`"| ext_entra
    ctr_proposed_assistant_service -->|"`validates identity using the proposed direction`"| ext_entra
    ctr_proposed_assistant_service -->|"`reads the requested status from`"| ext_claim_status_source
    ctr_proposed_assistant_service -->|"`retrieves approved explanatory evidence from`"| ext_approved_knowledge
    ctr_proposed_assistant_service -.->|"`optionally requests language composition from; payload TBD`"| ext_language_model
    ctr_proposed_assistant_service -->|"`routes unresolved cases through the approved path to`"| person_support

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_member,person_support person
    class ctr_mobile_application,ctr_proposed_assistant_service container
    class ext_entra,ext_claim_status_source,ext_approved_knowledge,ext_language_model external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
    style sys_insurance_assistant fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
    style bnd_mobile_app fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
    style bnd_proposed_azure_service fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Level 3: Assistant Service Components

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        ctr_mobile_application("`**Existing Mobile Application**
*[Container]*
Hosts the chat; runtime and owner unverified`")
    end

    subgraph layout_center[" "]
        subgraph bnd_proposed_azure_service["`**Proposed Azure Service Boundary** *[Trust Boundary; deployment and owner TBD]*`"]
            subgraph ctr_proposed_assistant_service["`**Assistant Service**
*[Container]*`"]
                cmp_application_service["`**Application Service**
*[Component]*
Coordinates the confirmed request and result`"]
                cmp_identity_access["`**Identity and Access Gate**
*[Component]*
Checks authenticated identity and member-to-claim authorization`"]
                cmp_claim_lookup["`**Read-Only Claim Lookup**
*[Component]*
Requests one permitted status after confirmation`"]
                cmp_knowledge_retrieval["`**Approved Knowledge Retrieval**
*[Component]*
Retrieves permission-filtered explanatory evidence`"]
                cmp_response_composition["`**Response Composition**
*[Component]*
Returns cited status or uncertainty; model use is optional`"]
                cmp_protected_configuration["`**Protected Configuration**
*[Component]*
Credential/configuration responsibility; mechanism TBD`"]
                cmp_audit_operations["`**Audit and Operations**
*[Component]*
Owner-approved, privacy-minimized evidence; policy TBD`"]
            end
        end
    end

    subgraph layout_bottom[" "]
        ext_entra["`**Microsoft Entra**
*[External System]*
User-directed identity choice; tenant and flow TBD`"]
        ext_claim_status_source["`**Claim-Status Source**
*[External System]*
Authoritative system, API, owner, and access contract TBD`"]
        ext_approved_knowledge["`**Approved Knowledge Sources**
*[External System]*
Source inventory, ownership, and permission behavior TBD`"]
        ext_language_model["`**Optional Language Model Endpoint**
*[External System]*
Provider, data flow, and configuration unselected`"]
        person_support(["`**Human Support Recipient**
*[Person]*
Role and approved escalation route TBD`"])
    end

    ctr_mobile_application ---->|"`submits a confirmed lookup to and receives its result from`"| cmp_application_service
    cmp_application_service -->|"`checks identity and authorization through`"| cmp_identity_access
    cmp_identity_access -->|"`authorizes one read-only request through`"| cmp_claim_lookup
    cmp_application_service -->|"`requests supporting evidence from`"| cmp_knowledge_retrieval
    cmp_application_service -->|"`uses response composition for the returned answer`"| cmp_response_composition
    cmp_response_composition -->|"`uses the permitted status result from`"| cmp_claim_lookup
    cmp_response_composition -->|"`uses approved citation evidence from`"| cmp_knowledge_retrieval
    cmp_identity_access ---->|"`validates the proposed identity direction with; protocol TBD`"| ext_entra
    cmp_claim_lookup --->|"`reads the permitted status and reference from`"| ext_claim_status_source
    cmp_knowledge_retrieval ---->|"`reads approved explanatory material from`"| ext_approved_knowledge
    cmp_response_composition -.->|"`optionally requests language composition from; do not assume claim data is sent`"| ext_language_model
    cmp_application_service ----->|"`routes unresolved cases through the approved path to`"| person_support
    cmp_claim_lookup -->|"`uses protected configuration from; mechanism TBD`"| cmp_protected_configuration
    cmp_identity_access -->|"`emits owner-approved minimized events to`"| cmp_audit_operations
    cmp_claim_lookup -->|"`emits owner-approved minimized events to`"| cmp_audit_operations
    cmp_response_composition -->|"`emits owner-approved minimized events to`"| cmp_audit_operations

    %% Layout only: keep lower-level components above their external dependencies.
    cmp_audit_operations ~~~ ext_entra
    cmp_audit_operations ~~~ ext_claim_status_source
    cmp_audit_operations ~~~ ext_approved_knowledge
    cmp_audit_operations ~~~ ext_language_model
    cmp_audit_operations ~~~ person_support

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class ctr_mobile_application container
    class cmp_application_service,cmp_identity_access,cmp_claim_lookup,cmp_knowledge_retrieval,cmp_response_composition,cmp_protected_configuration,cmp_audit_operations component
    class ext_entra,ext_claim_status_source,ext_approved_knowledge,ext_language_model external
    class person_support person

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
    style bnd_proposed_azure_service fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
    style ctr_proposed_assistant_service fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

The mobile app initiates the confirmed request; the returned answer is part of that interaction, not a separately specified API. The arrows express documented dependencies and request initiation, not a complete wire-level sequence. The layout-only links are invisible rank constraints, not data flows.

## Assumptions and Unresolved Details

| Area | Diagram treatment |
|------|-------------------|
| System boundary | The user selected the assistant solution boundary. Its app and backend owner(s) are unknown. |
| Container split | The existing mobile application and proposed assistant service are shown as conceptual container candidates. Their separate deployability, ownership, and hosting are unverified. |
| Trust boundaries | The mobile-app interaction and proposed Azure service boundaries are documented design boundaries, not verified network perimeters. |
| Claim status | The external source and read-only integration are planned; the actual system, API, owner, fields, freshness, and permission contract remain P07 gates. SAP is not shown as the source because its authority is unverified. |
| Knowledge | Retrieval of approved, permission-filtered supporting material is planned; no corpus, vector store, owner, or source integration is known. No data store is invented. |
| Identity | Microsoft Entra is a user-directed choice; product variant, tenant, token flow, and member mapping remain unverified. |
| AI endpoint | Model-based language composition is optional. Provider, data flow, controls, and whether any claim content could be sent remain undecided; the diagram does not imply claim data is sent. |
| Human escalation | An approved human route is required by the plan, but recipient role, system, channel, and ownership are unknown. |
| Deployment and operations | No region, subscription, network topology, hosting resource, service count, or runtime placement is depicted. Audit and protected-configuration nodes are logical responsibilities, not selected products. |

## Key Relationships

* The member submits a confirmed one-claim lookup through the existing mobile chat.
* The proposed backend validates identity and member-to-claim authorization before the read-only lookup.
* The lookup depends on an owner-verified source; the exact integration and authority remain unconfirmed.
* Supporting knowledge is permission-filtered and used for explanatory evidence and citations; source and permission propagation remain open.
* Uncertain or unresolved cases use an approved human route whose details remain open.
* The optional model endpoint is not a source of claim authority. Its provider and data handling require owner approval.

## Human Review

- [x] Reviewed by accountable product, app, source, identity, security, privacy, operations, language, and accessibility owners.
