There are two options in sending and receiving TOC data:

* As a Document Bundle
* As a Transaction Bundle

### Document Bundle for a clinical handoff

A document preserves the clinical context, resource versions, and internal references as assembled. A digital signature, when present, pertains to the issued document. Preserve that document as an immutable snapshot. When issuing an amended document, assign a new `Bundle.identifier` and manage the relationship between the document versions. A large handoff can carry more data than a receiver needs for a particular task, and the receiver must maintain the links among any records it extracts. [FHIR R4 document identity, signatures, and amendments](https://hl7.org/fhir/R4/documents.html).

<figure class="text-center">
  <img class="img-responsive" style="width: 75%;" src="toc-document-bundle-structure.svg" alt="A separate TOC DocumentReference points to the Document Bundle. The Composition is the first entry and references resources within the Bundle." />
</figure>

1. **Assemble the document.** Set `Bundle.type` to `document`. Give the document a globally unique `Bundle.identifier` and set `Bundle.timestamp` to its assembly time. Place the [TOC Composition](StructureDefinition-TOC-Composition.html) first. Include the resources referenced by the Composition as required by FHIR R4, including its subject, authors, and section entries. Assign entry `fullUrl` values so the receiver can resolve the references inside the Bundle. Absolute references can match an entry's `fullUrl` directly. Relative references such as `Patient/123` can resolve against the RESTful base in the referring entry's `fullUrl`. [FHIR R4 Documents](https://hl7.org/fhir/R4/documents.html#content) and [Bundle reference resolution](https://hl7.org/fhir/R4/bundle.html#references).
2. **Publish the document and its index.** Make the complete Bundle available at a retrievable URL. Publish a separate [TOC DocumentReference](StructureDefinition-TOC-DocumentReference.html) with `DocumentReference.content.attachment.url` pointing to that Bundle.
3. **Retrieve and process the handoff.** Search for the TOC DocumentReference for the patient and follow its attachment URL. Use the Composition to navigate the sections and render the handoff. If the receiving EHR or data mart needs discrete records, extract and reconcile the relevant entries in its local store. [Comprehensive TOC document example](toc_comprehensive_example.html).


### Transaction Bundle for querying individual resources

<blockquote class="stu-note">
    <p>
    The TOC Transaction Bundle option is currently experimental. We welcome your feedback.
    </p>
</blockquote>

The [Transition of Care Bundle profile](StructureDefinition-TOC-Bundle.html) supports two FHIR R4 exchange patterns. Use a Document Bundle when the receiving care team needs the transition summary as it was issued. Use a Transaction Bundle when the receiving FHIR server needs to store individual resources for queries, analytics, or quality-measure calculation.

<figure class="text-center">
  <img class="img-responsive" style="width: 75%;" src="toc-transaction-bundle-structure.svg" alt="The Transaction Bundle includes the TOC DocumentReference, Composition, and supporting resources. The DocumentReference points to the Composition. Each illustrated entry includes a PUT request." />
</figure>

1. **Assemble the transaction.** Set `Bundle.type` to `transaction`. Include the clinical and supporting resources to be written, the TOC Composition that groups them, and the TOC DocumentReference for discovery. Set `DocumentReference.content.attachment.url` to the Composition's `Bundle.entry.fullUrl`. Use absolute resource URLs for Composition section entries when the identities are known. Match each link to the corresponding `Bundle.entry.fullUrl` for resources in the transaction. Make sure any references to resources outside the transaction will resolve for the receiver.
2. **Submit the transaction.** Set `Bundle.entry.request.method` and `Bundle.entry.request.url` for each entry. POST the Bundle to the receiving FHIR server's base URL (`[base]`). Confirm transaction support in its CapabilityStatement. The server processes the entry requests atomically and returns a `transaction-response` with per-entry outcomes on success or an `OperationOutcome` on failure. Use the response locations, when supplied, to track the resulting resource identities. [FHIR R4 batch and transaction interactions](https://hl7.org/fhir/R4/http.html#transaction).
3. **Discover the transition and retrieve the data.** Search for the patient's TOC DocumentReference, follow its attachment URL to the stored Composition, and read the section entries needed for the task. Analytics clients can also search supported resource endpoints directly. For example, a quality-measure service can retrieve the resources required by its [Clinical Quality Language (CQL)](https://cql.hl7.org/) logic.

Use `PUT` with a target such as `Condition/{id}` when sender and receiver agree on the target resource identity. The resource's logical `id` matches the ID in the request URL. Check `CapabilityStatement.rest.resource.updateCreate` before relying on `PUT` to create a resource at a new client-assigned ID. UUIDs are one option for assigning new IDs in a shared namespace. Reuse the agreed ID for subsequent updates and reconcile identities for records that already exist. [FHIR R4 update as create](https://hl7.org/fhir/R4/http.html#upsert).

With `POST` entries for server-assigned IDs, give referenced new entries unique `fullUrl` values, such as `urn:uuid:` URIs, and use those values in the corresponding links. FHIR transaction processing rewrites matching in-Bundle links to the assigned identities. It leaves references to resources outside the transaction unchanged. [FHIR R4 transaction processing rules](https://hl7.org/fhir/R4/http.html#trules).

The receiving FHIR server makes the written resources available individually according to its search and read capabilities. Resources may change independently after submission. If the workflow also needs the original clinical snapshot or the exact resource versions used in a calculation, retain the issued document or record the resource versions used. To retain the transaction payload itself as a Bundle resource, store it separately. On a server that supports Bundle creation, a POST to `[base]/Bundle` stores the payload without executing its entry requests. [FHIR R4 Bundle](https://hl7.org/fhir/R4/bundle.html).

Apply the guide's access, disclosure, and consent considerations to both exchange patterns. [Security, Privacy, and Consent](security_privacy_consent.html).

### Jane Fiction transaction example

Jane Fiction is a fictional patient in Grand Rapids, Michigan. In this scenario, Motown Home Health Grand Rapids uses her discharge information to plan follow-up and make selected transition data available to a quality reporting service. Jane's discharge information includes hyperlipidemia, an atorvastatin prescription, a wheelchair, and a care plan that calls for a primary care follow-up visit. [Patient](Patient-Example-Fiction.html), [discharge care plan](CarePlan-JF-DischargeCarePlan.html), and [follow-up request](ServiceRequest-JF-PCPFollowUp.html).

The [Jane Fiction Transaction Bundle](Bundle-Example-JF-TOCBundle2.html) demonstrates how to submit those resources and keep them discoverable as part of the same transition.

1. Each entry uses `PUT` with a relative request URL, such as `Composition/JF-TOCComposition2`, and an absolute `fullUrl`. The entry requests target the example's named logical IDs.
2. The receiving application finds Jane's [TOC DocumentReference](DocumentReference-JF-DocumentReference.html) and follows its `content.attachment.url` to [her TOC Composition](Composition-JF-TOCComposition2.html).
3. From the Composition's Medications section, the application can read the [atorvastatin request](MedicationRequest-JF-SMPMedReq1.html) by following the entry reference that matches its Bundle `fullUrl`. From Plan of Care, it can read the discharge `CarePlan` and follow `CarePlan.activity.reference` to the primary care follow-up `ServiceRequest`.
