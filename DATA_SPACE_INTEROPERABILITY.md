# Data-space architecture and standards

SOSChain connects people, representatives, professionals, organizations and
research participants through governed discovery and exchange. Human and
veterinary services share gateway infrastructure and use separate policy
profiles for subject identity, permissions and records.

## Architecture

| Component | Responsibility |
| --- | --- |
| Personal and professional applications | Present records and authorized summaries, capture user input and show the result of a requested action. Backend-for-frontend services coordinate identity, wallet or device interactions and call the gateway through the SDK. |
| Unified Health Index | Associates a subject with references to records and sources. Providers retain custody of the referenced records and decide access under the applicable grant. |
| SOSChain Gateway | Validates the tenant and actor, applies the operation's authorization and data contract, and routes the request to the configured service or repository. |
| Provider and research services | Maintain their records, expose the data they are authorized to share and apply their own access policies. |
| Public catalogue | Describes participants, offerings, datasets and access services. Participants use this metadata to discover where and how to request access. |

[Gateway architecture](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/architecture.md) ·
[Gateway application integration](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/bff-integration.md)

## Workflows

### Clinical records, terminology and summaries

An authorized application uses the index to locate the records relevant to
the selected person or animal. A clinical summary presents the authorized
information in sections and retains references to the underlying records.
Human clinical summary exchange uses the International Patient Summary
profile where applicable. Veterinary workflows use their own subject and
record profiles. [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)

The terminology service supplies candidate concepts and display labels.
An entry can retain the original wording alongside the selected terminology
system and code. A local terminology catalogue can supply a label in the
reader's language while preserving the original coding. [FHIR Coding](https://hl7.org/fhir/R4/datatypes.html#Coding)

### Consent, notifications and continuity across providers

The person or authorized representative selects the index provider. The
Unified Health Card provides a reference to the individual and the index
identifies sources that the individual has authorized to participate. A
signed grant describes who may carry out a particular action, for what
purpose, and which records or sections it covers. Index activation and the
permissions to read clinical records, exchange messages or contribute to a
study are distinct decisions. A responder can use the index in an emergency
and request the information allowed by the applicable policy, such as an
allergy section or selected medication information.

Participating providers can send authorized updates as care changes. FHIR
Subscription describes notifications for matching events. FHIR Communication
carries a message and can reference attachments. The index can record where
to find a document, while its source retains the original and any copy saved
to the individual's configured backup remains encrypted off-chain.
[Gateway portal integration and communications](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/PORTAL_API_TO_GW_CORE.md) ·
[FHIR Subscription R5](https://hl7.org/fhir/R5/subscription.html)

### How participating sectors use the data space

| Sector | What the shared architecture supports |
| --- | --- |
| Health and social care | Discover records from other providers for emergency response and continuity of care, including when people travel. |
| Civil protection and rescue | Share trusted alerts and coordinate response. A supported emergency request can convey location and incident context under the applicable policy. |
| Pharmacies and manufacturers | Publish discoverable services and product information. Identifiers in clinical records can help an authorized reader trace the products associated with care. |
| Insurance | Exchange structured coverage information and link the agreement held by its custodian. |
| Research | Publish dataset descriptions and request study-specific access or consent. A study can define its own terms for a research representation assembled from authorized records. |
| Public health | Collect statistical events under a dedicated reporting policy. Individual research participation follows its own authorization. |
| Travel and transport | Help authorized responders locate relevant health information and reach emergency contacts when a person needs care away from home. |

[Emergency interoperability](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/NG911_EIDO_INTEROPERABILITY.md) ·
[Gateway public-health statistics](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/PUBLIC_HEALTH_STATISTICS.md)

### Catalogue discovery and research

In Connect Health Professional, an authorized organization controller can
review and publish products and services, edit published listings and withdraw
them. An operational service can be published as a separate Schema.org listing.
The organization and its services keep stable identities as listings change.
The Gateway exposes the public offering feed as a DCAT data service. A research
publication has its own lifecycle. It publishes a dataset description and links
a distribution to a matching access service. Archiving the catalogue record
withdraws the listing. The access service applies the relevant permissions
before releasing records.
[Gateway catalogue publication](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/CATALOGUE_PUBLICATION.md)

## European data-space standards

**DCAT 3 and DCAT-AP.** DCAT defines common terms for catalogues, datasets,
distributions and access services. DCAT-AP 3.0.1 is a European application
profile that specifies which DCAT metadata and controlled vocabularies to use.
ETSI EN 304 199 sets out the catalogue framework in support of Article 33 of
the EU Data Act, including alignment with DCAT-AP through a shared model or
mapping. SOS Gateway exposes host and tenant DCAT metadata as JSON and JSON-LD.
Model alignment and validation of an emitted RDF graph against a particular
application profile are separate checks. SHACL expresses the constraints for
that validation. ODRL can describe usage terms. The access service enforces
the authorization decision.
[DCAT 3](https://www.w3.org/TR/vocab-dcat-3/) ·
[DCAT-AP 3.0.1](https://semiceu.github.io/DCAT-AP/releases/3.0.1/) ·
[ETSI EN 304 199](https://www.etsi.org/deliver/etsi_en/304100_304199/304199/01.01.01_60/en_304199v010101p.pdf) ·
[SHACL](https://www.w3.org/TR/shacl/) · [ODRL](https://www.w3.org/TR/odrl-model/)

**Dataspace Protocol (DSP).** DSP defines exchanges for discovering data
offerings, negotiating agreements and coordinating transfers. SOS Gateway
exposes the catalogue-discovery part through the host and tenant
`/.well-known/dspace-version` and `/dsp/catalog/request` routes. The published
catalogue and linked access service tell a consumer where to request access.
[Eclipse Dataspace Protocol](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/) ·
[SOS Gateway catalogue discovery](https://github.com/soschain/sos-gw-node-ts#research-dataset-discovery) ·
[GW CORE discovery route reference](https://github.com/Global-DataCare/gwtemplate-node-ts/blob/main/docs-v1/02-API-AND-ENDPOINTS/02.C-DATASPACE-DID-SERVICES.md)

**HealthDCAT-AP and EHDS secondary use.** HealthDCAT-AP describes health
datasets so researchers and health data access bodies can understand what
exists and how it may be requested. Under the European Health Data Space
(EHDS), Implementing Regulation (EU) 2026/2098 defines minimum metadata for
secondary use and applies from 26 March 2029. SOS Gateway publishes health
research dataset metadata and related access services. The current SOS
catalogue-record contract declares HealthDCAT-AP Release 7. The Commission
publishes Release 8 separately. The Gateway's catalogue checks cover
publication, JSON-LD readback, matching distributions and withdrawal. A
conformance claim for an application profile requires validating the emitted
graph against the applicable version. Access under the EHDS follows the
applicable health data access body, permit and secure processing environment
rules.
[EHDS Regulation](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng) ·
[Implementing Regulation (EU) 2026/2098](https://eur-lex.europa.eu/eli/reg_impl/2026/2098/oj) ·
[HealthDCAT-AP Release 8](https://data.health.europa.eu/healthdcat-ap/releases/release-8/) ·
[Commission draft on secure processing environments](https://ec.europa.eu/info/law/better-regulation/api/download/090166e53752f4ab)

**EEHRxF and care exchange.** The European electronic health record exchange
format (EEHRxF) concerns exchanging health records for care. SOSChain uses HL7
FHIR R4 and R5 at defined exchange boundaries and the HL7 International
Patient Summary for applicable human summary exchange. EEHRxF alignment is
assessed against the applicable European exchange profile and its version.
Veterinary exchange follows its own subject and terminology policies.
[European Commission on EEHRxF](https://health.ec.europa.eu/ehealth-digital-health-and-care/certification-ehr-systems_en) ·
[Commission draft exchange-format specifications](https://ec.europa.eu/info/law/better-regulation/api/download/090166e5374c0181) ·
[HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)

## Trust and protected exchange

**Digital identity and key custody.** A public identifier helps a service
resolve the appropriate identity or index. A DID document describes public
verification and encryption keys where the profile uses them. The original
Gateway design explains the hybrid and confidential wallet flows, including
the division of key-derivation material between the user and the service in
the registry-code design. Current Gateway profiles specify the registered
keys and issuer evidence a verifier checks for each workflow.
[Original Gateway design](gateway/README.md#security-and-resilience-for-data-exchange-and-storage) ·
[Current Gateway security and deployment](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/security-and-deployment.md)

**Gaia-X and organization identity.** An organization credential identifies
the legal participant and can link to registration evidence. A Gaia-X Legal
Person declaration describes the participant. A signed service offering
describes a specific service. A Gaia-X Digital Clearing House issues its own
conformity credential after evaluating the applicable scope. The issuing
authority, subject and proof tell a reader which evidence they are relying on.
[Gateway organization and service credentials](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/ORGANIZATION_CREDENTIAL_AUDIT.md) ·
[Gaia-X Loire compliance workflow](https://wizard.gaia-x.eu/compliance)

**X.509 and post-quantum keys.** In an X.509 chain, each certificate is checked
against its issuer until the verifier reaches a trusted root. The Gateway's
Fabric certificate generator builds a root, intermediate authority and host
chain using ECDSA. SOSChain uses post-quantum ML-DSA signatures and ML-KEM key
establishment in its application-level messaging and credential profiles.
RFC 9881 separately defines how ML-DSA keys and signatures are identified in
X.509 certificates. An X.509 chain is evaluated using the certificates and
algorithms actually presented by the issuer.
[Gateway's X.509 chain generator](https://github.com/soschain/sos-gw-node-ts/blob/main/src/utils/pki-chain.ts) ·
[RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) ·
[Gateway post-quantum profiles](https://github.com/soschain/sos-gw-node-ts#post-quantum-signatures-and-encryption)

**Financial-grade API security, DIDComm and JOSE.** The Gateway's protected
profile combines patterns from the Financial-grade API (FAPI) family with
SOSChain's DIDComm message envelopes. In OAuth, PAR submits an authorization
request directly to the server ahead of browser redirection. JAR defines how to
package authorization request parameters in a signed JWT, with encryption
where the profile calls for it. JARM protects authorization response parameters
in a JWT. At SOSChain's protected application API boundary, the sender signs
the payload (JWS) and encrypts it (JWE). The Gateway checks the sender and their
authority, signs the result and encrypts it for the verified reply key. The
client opens the envelope and verifies the Gateway's signature. For an
asynchronous operation it retrieves the protected result using its correlation
reference. The applicable operation defines its envelope, keys and transport.
[FAPI Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html) ·
[PAR](https://www.rfc-editor.org/rfc/rfc9126) · [JAR](https://www.rfc-editor.org/rfc/rfc9101) ·
[JARM](https://openid.net/specs/oauth-v2-jarm.html) ·
[DIDComm](https://identity.foundation/didcomm-messaging/spec/v2.1/) ·
[Gateway protected API flow](https://github.com/soschain/sos-gw-node-ts#financial-grade-api-security-and-protected-replies)

## Other workflows

### Insurance and devices

Coverage exchange uses FHIR resources for the insurer, beneficiary, plan and
coverage, with search and projections for the applicable FHIR version. A
Contract can link to the original agreement through DocumentReference. The
original remains with its authorized custodian. [FHIR Data Utils](https://www.npmjs.com/package/fhir-data-utils-ts) ·
[SOS Data Utils](https://www.npmjs.com/package/sos-data-utils-ts)

Device workflows distinguish the equipment model, the assigned unit and
its observations. Equipment inventory access and access to a subject's
readings are governed by separate permissions.
[Gateway patient device integration](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/PATIENT_DEVICE_INTEGRATION.md)

## Clinical and API formats

| Standard or profile | Role in the architecture |
| --- | --- |
| HL7 FHIR R4 and R5 | Define clinical resources and search parameters at the applicable exchange boundary. SOSChain's internal flat claims are materialized into native resources when exchanged as FHIR. |
| SMART App Launch | Defines how a participating EHR launches an application with context and delegates scoped access. Authorization from the EHR and authorization to access the SOSChain index govern their respective systems. |
| JSON:API | Defines the request body structure for operations such as publishing an organization's reviewed product or service listings. |
| Schema.org | Provides the types and fields used to describe public organizations, products and services. |

[HL7 FHIR](https://hl7.org/fhir/) · [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) ·
[Gateway messaging, cryptography and catalogue profiles](https://github.com/soschain/sos-gw-node-ts#how-soschain-protects-and-exchanges-information) ·
[Gateway API and interoperability](https://github.com/soschain/sos-gw-node-ts/blob/main/docs/api-and-interoperability.md)
