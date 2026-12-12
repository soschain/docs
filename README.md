# SOSChain

**A shared data space for emergencies, continuity of care and research, for people and animals.**

Original overview © 2024 Fernando Latorre López, CTO at ConnectHealth.

SOSChain is an independent data space connected to the European data space Global DataCare. It can also connect to other data spaces.

When someone needs care away from home, important information may be spread across clinics, hospitals, personal records and other services. The professional attending to them needs to know where to look, what the information means and what they are allowed to see. A family member may simply need to know what is happening.

SOSChain brings those needs together. A person or authorized representative can prepare emergency information, link records held by participating services and define who may use them. A professional can find the records needed for a specific purpose and request access under the applicable permissions. The same approach also helps organizations share information for routine care and approved research.

The design builds on the Unified Identification Protocol for Training and Health and on earlier work in Unified Health Chain, BloodChain and Don@te. [SOSChain videos](https://www.youtube.com/@soschain)

## How the card, index and summary work together

1. **The Unified Health Card identifies the person or animal.** It provides a common reference and can link identifiers already used by participating services. In an emergency, an available card or QR code can help the responder identify the right person or animal and reach authorized contacts through the applicable service.
2. **The Unified Health Index (UHI) works like the index of a book.** The person or authorized representative chooses the service that maintains it. The entries point to the providers or services that hold the relevant pages. For example, an allergy record may be held by one service and a vaccination record by another. Participating providers can update authorized references as new information becomes available. A person or representative can also link information held by a continuity or backup service.
3. **A clinical summary brings selected information together for care.** An authorized reader can see the relevant sections, such as allergies, medicines and vaccinations, and follow the references to their sources. Human summary exchange uses the International Patient Summary (IPS) where applicable. Veterinary records use the appropriate animal profile.

![SOSChain data-space design showing the health index, consent, and participating sources](images/SOSCHAIN-Shared-Data-Space-with-UHI-v1.5.png)

*Conceptual diagram of the index and the participating services. The arrows show how information can be exchanged under the applicable permissions.*

### How to read the diagram

- **Across the top are the participants and record sources.** An **electronic health record (EHR)** is the software a hospital or clinic uses to keep a patient's medical record. Laboratories, health networks, insurers and connected devices can hold or provide different kinds of information. The person or their representative can manage permissions and receive notifications.
- **The gateway is the middle bar.** It is the service that receives a request, checks who is asking and what they are allowed to do, and routes the request to the appropriate service.
- **The index is on the right.** **UHI** stands for **Unified Health Index**. Think of it as the contents page for a person's or animal's records. It points to the sources holding the information. An authorized application uses the retrieved records to assemble the relevant summary.
- **The lower row shows separate uses of the data space.** A public-health report contributes statistical information. A research digital twin is a research representation assembled from authorized records under the study's rules. The diagram's “notarization” boxes refer to registering verification evidence. The blockchain provides a shared audit record for the workflows that use it.

The **International Patient Summary (IPS)** is a document for care. Its FHIR `Composition` groups selected records into sections such as allergies, medicines and immunizations. A **SMART Health Card** carries a compact, signed set of facts, such as proof of vaccination. A **SMART Health Link** shares a selected set of information and can use an expiry or a passcode. The **UHI** helps authorized readers find records across sources over time. In a protected DIDComm exchange, the recipient uses their cryptographic keys to open a message. [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/) · [HL7 SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)

## Where SOSChain helps

| Situation | What SOSChain provides |
| --- | --- |
| A person cannot explain an allergy or medication during an emergency | The responder can use the available identifier to find the right index. An authorized clinician can request the emergency information covered by their access. The responder can also reach authorized emergency contacts through the applicable calling service. |
| An animal is found with a SOSChain QR code | The QR code helps identify the animal and reach authorized contacts. The private calling service can connect the parties while keeping their personal phone numbers hidden from one another. |
| A family is waiting for news | As the care team updates the journey, authorized family members or related people can follow the stages shared with them, such as arrival, tests and transfer to a ward. |
| A clinician sees a patient who receives care from more than one provider | The clinician can assemble the relevant information from authorized sources. A record can retain a standard clinical code and show a label in the reader's language when the terminology catalogue supplies it. |
| A hospital or insurer needs to understand coverage | Structured insurance information can identify the beneficiary, insurer, plan and coverage. A reference can locate the original agreement, which stays with its custodian. The applicable access grant determines what can be read. |
| A researcher or public-health organization needs health information | A public catalogue helps researchers discover studies and datasets. The service that holds the data applies the study's access rules. Public-health statistics have a separate reporting workflow from personal records and individually authorized research contributions. |

The same model gives pharmacies, device suppliers, civil protection services and other participating organizations a defined way to describe their services and take part under their own rules. [SOSChain public overview](https://connecthealth.info/soschain/) · [Public-health statistics](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/PUBLIC_HEALTH_STATISTICS.md)

## How SOSChain protects information

- **Identify who is asking.** A participating organization verifies its professionals and the roles they perform. The service checks the actor's identity and the authority needed for the requested action.
- **Limit what can be shared.** Activating the index establishes who will maintain it. Access to records requires separate authority. A grant can specify the recipient, professional role, purpose, territory or sections of the record. The gateway and the data provider apply the relevant rules when information is requested. Emergency access follows the applicable policy and the permissions for that request.
- **Protect records and communications.** Providers retain custody of their records. The gateway protects confidential stored data with encryption. In workflows that use signed and encrypted messages, the receiving service can verify the sender and protect the message for the intended recipient. Deployment operators manage the keys and trust configuration for their environment.
- **Keep discovery and access separate.** A public catalogue describes organizations, services and datasets. Retrieving the underlying data requires authorization at the service that provides it. An index entry helps a person find a record while the applicable grant controls whether it can be opened.

These controls let a care team use the information relevant to the task and give other participants access appropriate to their own roles. [Gateway security and deployment](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/security-and-deployment.md) · [Gateway API and interoperability](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/api-and-interoperability.md)

### Standards behind identity, messaging and discovery

- **Digital identity and DIDComm.** A decentralized identifier (DID) can link a person, organization or service to public verification keys. In supported DIDComm exchanges, the receiving system can verify who signed a message, and encrypted exchanges protect its contents for the intended recipient. The Gateway checks the permissions that apply to the request.
- **Post-quantum cryptography.** SOSChain uses ML-DSA signatures to verify selected messages and credentials. It uses ML-KEM in protected exchanges to establish the secret needed to encrypt a message. The Gateway guide describes where each is used and links to a printable vaccination credential that can be verified by scanning its two QR codes.
- **DCAT catalogues.** A public catalogue describes available datasets and services so people and software can find them. A DCAT entry can show how to request a dataset. The service holding the data applies the relevant permissions before releasing any records.

Read how SOSChain uses European catalogue and health-data profiles, how organizations publish through the professional portal, and how the Gateway secures requests and replies. [European data-space standards](DATA_SPACE_INTEROPERABILITY.md#european-data-space-standards) · [Gaia-X, X.509, DIDComm and financial-grade API security](DATA_SPACE_INTEROPERABILITY.md#trust-and-protected-exchange) · [Gateway integration](https://github.com/soschain/sos-gw-node-ts#how-soschain-protects-and-exchanges-information)

### Where documents are kept

The original document stays in the system that created it, under that
provider’s protection and outside the blockchain. The individual’s Unified
Health Index keeps a reference that helps an authorized user find it.

A provider can send a copy as an attachment to a message (called a
**Communication** in SOSChain) addressed to the individual’s index. When a
copy is saved to the backup service configured for that individual’s card,
the service keeps it encrypted outside the blockchain. The index can also
reference that copy so an authorized user can retrieve it.

### What goes on the blockchain

SOSChain uses a permissioned Hyperledger Fabric network for workflows that
need a shared record of permissions or verification evidence. A **digital
fingerprint**, also called a hash, is a code calculated from a digital
item. A participant who already holds the item can calculate the hash and
compare it with the registered one to check that it is the same version.
The fingerprint does not reveal the document's contents or give the
participant permission to open it.

The exact ledger entry depends on the workflow:

- **Permissions.** A ledger entry can contain a protected identifier for a
  consent rule, selected fields describing that rule and its status, such as
  active or revoked. The gateway and the data provider check the applicable
  permission before releasing records.
- **Identity and credentials.** A participating service can check registration
  evidence, such as a credential's status or the key used to verify a
  signature. The complete identity document and private signing keys stay
  with their authorized custodians.
- **Documents.** For a document-integrity workflow, the ledger can record a
  fingerprint of that exact version alongside audit metadata. The document
  itself stays in protected storage outside the blockchain.
- **Statistics.** This is a separate workflow. Human public-health events use
  an off-chain collection. The animal statistics profile can record coded
  events on a Fabric research channel without identifiers linking those
  events to an individual clinical history.

[Hyperledger Fabric ledger](https://hyperledger-fabric.readthedocs.io/en/latest/ledger/ledger.html) ·
[Gateway document fingerprint and permission checks](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/LOCAL_FIRST_RELEASE_CONTRACT.md#pdf-fingerprint-on-local-fabric) ·
[Public-health statistics](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/PUBLIC_HEALTH_STATISTICS.md)

## Presentations and reference guides

- **December 2026 · Visual presentation · 12 slides.** The health card in emergencies, continuity of care, rescue, monitoring and the international health booklet. [English (PDF)](https://github.com/soschain/soschain-info/blob/main/docs/SOSChain-visual-presentation-2026-12-EN.pdf) · [Español (PDF)](https://github.com/soschain/soschain-info/blob/main/docs/SOSChain-visual-presentation-2026-12-ES.pdf).
- **October 2026 · Three-page overview.** The Unified Health Card, permissions and three emergency situations. [English (PDF)](https://github.com/soschain/soschain-info/blob/main/docs/SOSChain-information-EN.pdf) · [Español (PDF)](https://github.com/soschain/soschain-info/blob/main/docs/SOSChain-information-ES.pdf).
- **Architecture and interoperability.** The [data-space architecture and standards guide](DATA_SPACE_INTEROPERABILITY.md) explains how participants, services, catalogues and access permissions fit together.
- **Connecting an application.** The [gateway integration guide](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/bff-integration.md) describes how applications connect to SOSChain Gateway.
- **Operating the gateway.** The [security and deployment guide](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/security-and-deployment.md) covers configuration, trust boundaries and key custody.
- **Original Gateway design.** The [technical guide](gateway/README.md) records the original wallet, identifier protection, confidential storage, re-encryption and protected request and response design. The current integration and deployment guides document the supported profiles.

[Original SOSChain project overview and diagrams](https://github.com/soschain/docs/blob/f6cc90a79d6c8cd0ed9a9a9f673909044b260fb6/README.md)
