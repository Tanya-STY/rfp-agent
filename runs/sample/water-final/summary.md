# RFP Solution Summary - rfp_water_fieldops.md

_Run `water-final` - model `qwen2.5:7b` - critic passed after 1 revision(s)_

## Executive summary

The client requires a field maintenance knowledge assistant in English that can answer questions from documents and library, assist in writing work orders, and ensure no SCADA control. The proposed solution includes an NLP module for document retrieval, text generation for work order assistance, and offline functionality on ruggedized tablets. Key risks include potential conflicts between the required deadline and lead time, as well as ambiguity around data deletion versus retention policies.

## Requirements (30)

| ID | Priority | Title | Description | Source | Quote |
|---|---|---|---|---|---|
| FR-01 | must | Knowledge assistant in English | Technicians can ask questions in plain English. | S03 | "Ellery Water is seeking a supplier to deliver a knowledge assistant that field technicians can ask questions of, in plain English," |
| FR-02 | must | Answers from documents | Assistant answers from the Corporation's own documents. | S03 | "and that answers from the Corporation's own documents." |
| FR-03 | must | Help write work orders | Assistant helps technicians write up completed work orders. | S03 | "The assistant will also help technicians write up completed work orders." |
| FR-04 | must | No SCADA control | Assistant must not issue commands to the SCADA system. | S03 | "The assistant must not issue commands to the SCADA system under any circumstances." |
| FR-05 | must | Answer questions from library | Assistant must answer technicians' questions using only the Corporation's approved document library and cite sources. | S04 | "The assistant shall answer technicians' questions using only the Corporation's approved document library and shall cite the document and page for every answer." |
| FR-06 | must | Refuse uncertain answers | Assistant must say plainly when the library does not contain an answer, rather than guessing. | S04 | "Where the library does not contain an answer, the assistant shall say so plainly rather than offering a best guess." |
| FR-07 | must | Display full safe work procedures | Assistant must display relevant safe work procedure in full for safety-critical questions. | S04 | "For any question involving isolation, confined-space entry, chlorine handling or live electrical work, the assistant shall display the relevant safe work procedure in full, not a summary." |
| FR-08 | should | Draft work order notes | Assistant should draft completion notes for a work order from a technician's description. | S04 | "The assistant should draft the completion notes for a work order from a technician's spoken or typed description, for the technician to check and submit to the Maximo asset management system." |
| FR-09 | must | Record tips by senior technicians | Solution must allow nominated senior technicians to record tips and workarounds which are reviewed before adding to library. | S04 | "The solution shall let nominated senior technicians record tips and workarounds, which are reviewed by a maintenance planner before being added to the library." |
| FR-10 | must | Flag wrong answers | Technicians must be able to flag any answer as wrong or unhelpful in two taps. | S04 | "**F6 Feedback.** Technicians shall be able to flag any answer as wrong or unhelpful in no more than two taps." |
| FR-11 | must | Tool usable without mobile coverage | Solution must work offline, as most sites have no mobile coverage and some are far from signals. | S04 | "Most of our sites have no mobile coverage." |
| FR-12 | should | Voice input capability | Solution should support voice input as some technicians may want to use it while wearing gloves. | S04 | "Technicians wear gloves for most tasks, and some will want to use the assistant by voice." |
| NFR-01 | should | Quick response time | Answers should be returned quickly enough that technicians do not abandon the tool. | S05 | "**N1 Response time.** Answers should be returned quickly enough that technicians do not abandon the tool." |
| NFR-02 | must | High accuracy | Supplier must demonstrate correct answers on a test set of at least 300 questions with an accuracy of at least 90% before go-live. | S05 | "**N2 Accuracy.** The supplier shall demonstrate, before go-live, that the assistant answers correctly on a test set of at least 300 questions agreed with Ellery Water, with an accuracy of at least 90%." |
| NFR-03 | must | Run on standard tablets | Assistant must run on the Corporation's standard ruggedised Android tablets (Samsung Galaxy Tab Active5). | S05 | "**N3 Devices.** The assistant shall run on the Corporation's standard ruggedised Android tablets (Samsung Galaxy Tab Active5)." |
| NFR-04 | must | Update content quickly | New or revised documents must be searchable by the assistant within two working days of approval. | S05 | "**N4 Content updates.** New or revised documents shall be searchable by the assistant within two working days of being approved in the document library." |
| SEC-01 | must | Cloud hosting in Australia | The solution may use cloud services provided they are hosted in Australian data centres. Data shall not leave Australia. | S07 | "The solution may use cloud services provided they are hosted in Australian data centres." |
| SEC-02 | must | Data shall not leave Australia | Data shall not leave Australia. | S07 | "Data shall not leave Australia." |
| SEC-03 | must | Retain public records for seven years | Every question asked of the assistant, the answer given and the documents cited shall be retained as a public record for seven years. | S07 | "**S2 Records.** Every question asked of the assistant, the answer given and the documents cited shall be retained as a public record for seven years." |
| SEC-04 | must | No storage of voice recordings after transcription | Voice recordings of technicians shall not be stored after transcription. | S07 | "**S3 Voice.** Voice recordings of technicians shall not be stored after transcription, under the Corporation's agreement with the technicians' union." |
| SEC-05 | must | Access control for contractors | Contractors working for Ellery Water shall have access only to the documents relevant to their contract. | S07 | "**S4 Access.** Contractors working for Ellery Water shall have access only to the documents relevant to their contract." |
| INT-01 | must | Read/write from IBM Maximo | Work orders shall be read from and written to IBM Maximo 7.6 through its existing REST API. | S06 | "**I1** Work orders shall be read from and written to IBM Maximo 7.6 through its existing REST API." |
| INT-02 | must | Read documents from SharePoint Online | The solution shall read documents from the Corporation's Microsoft 365 tenant without keeping an unmanaged copy elsewhere. | S06 | "The solution shall read documents from there and shall not keep an unmanaged copy elsewhere." |
| INT-03 | must | User sign-in with Microsoft Entra ID | Users shall sign in with their existing Microsoft Entra ID accounts. | S06 | "**I3** Users shall sign in with their existing Microsoft Entra ID accounts." |
| INT-04 | could | Desirable GIS integration | Integration with the GIS (Esri ArcGIS) to show nearby assets would be desirable but is not essential for the first release. | S06 | "Integration with the GIS (Esri ArcGIS) to show nearby assets would be desirable but is not essential for the first release." |
| COM-01 | must | Design consultation required | Consultation can begin only once the tool's design is settled. | S08 | "Consultation can begin only once the tool's design is settled." |
| COM-02 | must | Fixed price for pilot | The supplier shall provide a fixed price for the pilot. Also covers: Per-user annual subscription. | S08 | "The supplier shall provide a fixed price for the pilot and a per-user annual subscription price for rollout." |
| COM-03 | should | Total contract value limit | The total contract value is not expected to exceed AUD 1.8 million over three years. | S08 | "The total contract value is not expected to exceed AUD 1.8 million over three years." |
| COM-04 | must | Training provided | The supplier shall provide training for all field technicians, delivered at depots. Also covers: No reliance on self-paced training. | S08 | "The supplier shall provide training for all field technicians, delivered at depots, and shall not rely on online self-paced training alone." |
| TL-01 | should | Pilot group delivery by July 2027 | The assistant should be in the hands of a pilot group of 30 technicians by 1 July 2027. Also covers: Full rollout by end of 2027. | S08 | "The Corporation would like the assistant in the hands of a pilot group of 30 technicians by 1 July 2027, with full rollout by the end of 2027." |

## Solution approach (10)

### 1. Develop a natural language processing (NLP) module that understands English queries and retrieves answers from the document library.

- **Addresses:** FR-01, FR-02, FR-05, FR-07
- **Components:** NLP engine, Document retrieval API, Search index, Mobile app client
- **Rationale:** This approach aligns with the requirement for a knowledge assistant in English and ensures accurate answers from documents.

### 2. Integrate a text generation module that assists technicians in writing work orders based on provided tips and guidelines from senior technicians.

- **Addresses:** FR-03, FR-09
- **Components:** Text generation model, API for tip retrieval, Work order template
- **Rationale:** This component supports the need to help write work orders and record tips by senior technicians without requiring changes to existing systems.

### 3. Implement a rule-based system that prevents any commands from being issued to the SCADA system, ensuring no control of plant equipment is possible through the assistant.

- **Addresses:** FR-04
- **Components:** SCADA command filter, Rule engine
- **Rationale:** This ensures compliance with the requirement to not issue SCADA commands under any circumstances.

### 4. Develop a mechanism for flagging uncertain or incorrect answers, ensuring that only confident responses are displayed to the user.

- **Addresses:** FR-06, FR-10
- **Components:** Uncertainty scoring model, Answer validation API
- **Rationale:** This addresses the need to refuse uncertain answers and flag wrong ones, enhancing the reliability of the assistant.

### 5. Ensure the application is designed for offline use on ruggedized Android tablets, allowing it to function without mobile coverage.

- **Addresses:** FR-11
- **Components:** Offline mode, Local database
- **Rationale:** This meets the requirement that the tool be usable in areas with no mobile coverage.

### 6. Implement a content management system that ensures new or revised documents are indexed and searchable within two working days of approval.

- **Addresses:** NFR-02, NFR-04
- **Components:** Document indexing service, API adapter, Search engine integration
- **Rationale:** Meets the requirement for quick content updates while leveraging existing document libraries.

### 7. Develop a compatibility layer to run the application on standard ruggedised Android tablets (Samsung Galaxy Tab Active5).

- **Addresses:** NFR-03
- **Components:** Compatibility layer, Custom UI for tablets
- **Rationale:** Ensures the platform is accessible on the devices used by field technicians.

### 8. Implement a secure, compliant cloud solution hosted in Australian data centers with strict data residency policies.

- **Addresses:** SEC-01, SEC-02, SEC-03, SEC-04, SEC-05
- **Components:** Australian cloud provider, Data encryption at rest and in transit, Retention policy enforcement, Transcription service integration, Access control management system
- **Rationale:** Ensures compliance with the State Records Act and information security framework.

### 9. Integrate with IBM Maximo, SharePoint Online, and Microsoft Entra ID for seamless data exchange.

- **Addresses:** INT-01, INT-02, INT-03
- **Components:** API adapter for Maximo, SharePoint connector, Entra ID SSO integration
- **Rationale:** Reuses existing interfaces to minimize changes to the core systems.

### 10. Provide a fixed-price pilot solution including design consultation and training.

- **Addresses:** COM-01, COM-02, COM-04
- **Components:** Pilot project plan, Fixed price proposal, Training materials
- **Rationale:** Ensures clarity on costs and scope, aligns with client's preference for a defined budget.

## Risks (3)

| ID | Category | Title | L | I | Mitigation | Related |
|---|---|---|---|---|---|---|
| R-01 | requirement_conflict | **Deadline vs lead time** - The fixed pilot date of July 2027 conflicts with the twelve-week formal consultation period required by the union, which must begin before design is settled. | high | high | Agree an interim approved hosting option for the pilot or re-baseline the date at contract award to accommodate the consultation period. | TL-01, COM-01 |
| R-02 | requirement_conflict | **Deletion vs retention** - The requirement to delete voice recordings after transcription (SEC-04) conflicts with the need to retain public records for seven years (SEC-03). This could lead to disputes over data management. | medium | high | Clarify in contract negotiations whether voice recordings can be stored after transcription but not retained as public records, or if a different solution is needed for compliance. | SEC-03, SEC-04 |
| R-03 | ambiguity | **Vague target: Quick response time** - The requirement for quick response times (NFR-01) is not quantified, which could lead to disputes over what constitutes a 'quick' response. | medium | medium | Define a specific time threshold for quick response in the contract, such as 5 seconds or less, and include this in the design and testing criteria. | NFR-01 |

## Assumptions

- The document library will provide a structured set of documents for the assistant to search. _(Assumes the existence of a well-organized document library as per N4 from S05.)_
- The SCADA system has a defined API that can be used to check commands before they are issued. _(Assumes access to an existing SCADA system API for validation purposes, which is necessary to implement the rule-based command filter.)_
- The document library in SharePoint Online will be updated with new or revised documents within two working days of approval. _(Assumption based on the expected workflow and timeline provided.)_
- The existing APIs for document indexing and content management are available and can be integrated without significant development effort. _(Assumption based on the integration requirements specified in S06.)_
- The transcription service will not store voice recordings after transcription. _(Complies with the Corporation's agreement with the technicians' union.)_
- Consultation with the union is required before introducing any new tool. _(Ensures compliance with the enterprise agreement and avoids delays.)_
- The exact scope of design consultation will be defined during initial meetings. _(RFP does not specify detailed requirements for the design phase.)_
- Training content and materials can be customized based on client's needs. _(RFP does not provide specific details about training requirements.)_

## Open questions for the client

- What specific actions or tools are needed for capturing senior technicians' knowledge? _(The RFP mentions the need but does not specify how this should be done.)_
- What is the acceptable response time for quick answers? _(The RFP mentions that answers should be returned quickly, but does not specify a numeric threshold.)_
- What is the exact definition of 'desirable' in the context of GIS integration? _(The quote states it would be desirable but does not specify a clear requirement.)_
- Is the total contract value limit fixed or an estimate? _(The RFP mentions that the total contract value is 'not expected to exceed' AUD 1.8 million, which could imply flexibility.)_
- How will the twelve-week formal consultation period be managed to ensure it does not delay the pilot group delivery by July 2027? _(To address the potential conflict between the fixed date and the required union consultation.)_
- Can voice recordings be stored after transcription for quality assurance purposes without violating data retention policies? _(To resolve the ambiguity between the need to delete voice recordings and retain public records.)_

## Critic history

- Pass 0: FAIL - 4 issue(s), 1 blocking
  - [high] must_coverage -> design_approach: These must-priority requirements are not addressed by any approach item: INT-01, INT-02, INT-03. Add them to the relevant items.
  - [medium] llm_review -> extract_requirements: FR-06 and FR-10 are redundant as they both address uncertainty in answers, with FR-10 being more specific about flagging. Consider consolidating these into a single requirement.
  - [medium] llm_review -> design_approach: The approach for [SEC-02, SEC-04] violates the stated constraint that data shall not leave Australia. Ensure the design does not propose storing or transmitting voice recordings outside of Australia.
  - [low] llm_review -> analyze_risks: R-01 and R-03 are related to the same issue (quick response time) but should be combined into a single risk. R-02 is not present in the draft.
- Pass 1: PASS - 5 issue(s), 0 blocking
  - [medium] llm_review -> extract_requirements: FR-06 and FR-10 are redundant as they both address uncertain answers, with FR-10 being more specific to flagging incorrect answers. Consider consolidating these into a single requirement.
  - [medium] llm_review -> design_approach: The approach for FR-04 (No SCADA control) violates the constraint in SEC-02, which states that data shall not leave Australia. Ensure the design does not involve any external systems or data transfers.
  - [low] llm_review -> analyze_risks: R-03 (Vague target: Quick response time) should be more specific. Consider defining what constitutes a quick response time in the context of this project.
  - [medium] llm_review -> extract_requirements: FR-12 (Voice input capability) is marked as 'should' but could be considered a 'must' given the functional importance of voice input in many industrial settings.
  - [medium] llm_review -> analyze_risks: There is no risk related to the potential tension between TL-01 (Pilot group delivery by July 2027) and SEC-03 (Retain public records for seven years). Consider adding a risk that addresses how data retention will be managed during the pilot phase.

## Run metadata

- Prompt versions: extract_requirements@1.4.0, design_approach@2.0.0, analyze_risks@1.2.0, critic@1.0.0, executive_summary@1.0.0
- LLM calls: 23, prompt tokens: 27338, completion tokens: 8034, model latency: 339.3s, cost: $0.0000
- Wall time: 339.4s
