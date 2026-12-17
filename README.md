# Karvellan Manufacturing Protocol

Karvellan is an open, federated manufacturing protocol in development by RDF Industries, Inc. It gives consumers, businesses, design tools, and AI agents a common way to find manufacturers through peer-to-peer discovery, then contact them directly to discuss a part, request quotes, and place orders.

## Direct relationships between buyers and manufacturers

A buyer can work directly with the shop that will make the part. The shop can explain its process limits, suggest a design change, and quote its own price and lead time. The buyer can ask questions and compare offers before choosing a supplier.

Karvellan is designed to make a marketplace or broker optional. When buyers and shops choose to work directly, they can avoid intermediary fees that increase the buyer's price or reduce what the shop earns. A shop can describe its capabilities in a common format that multiple buyer tools can use.

## Federation and communication

- **Peer-to-peer discovery.** Independently operated peers can verify, cache, and share eligible manufacturer profiles. A buyer's tool can search by advertised capabilities such as process, material, or part size. Public profiles can be replicated across peers, and shops can restrict other profiles to authorized networks or keep them private.
- **Direct communication after discovery.** Once a buyer selects a shop, the buyer and shop exchange requests for quotes, drawings, feedback, and orders addressed to each other. Messages can travel directly between their systems or through an optional relay. The relay carries the exchange without becoming a party to the transaction.
- **Private transaction data.** Drawings and other protected transaction content are shared with authorized recipients. Publishing a capability profile does not publish the shop's private records or a buyer's drawings.

## Hybrid cryptography

Karvellan's draft security profile combines classical and post-quantum cryptography. For protected transaction content, it specifies hybrid key establishment using X25519 and ML-KEM-768, with AES-256-GCM for authenticated payload encryption. This is designed to let intermediaries relay protected payloads as ciphertext.

For resources and messages that require hybrid authentication, both an Ed25519 signature and an ML-DSA-65 signature must validate over the same protected content and signing context. A verified signature identifies a signer and protects message integrity. The protocol also checks whether that signer has authority for the action.

## Example workflow

1. A buyer's design tool discovers shops that can laser-cut a small batch of aluminum mounting plates.
2. The buyer sends a request for quote (RFQ) to selected shops, referencing a specific drawing revision and sharing the drawing with those shops.
3. One shop quotes the requested revision. Another suggests enlarging a slot to improve manufacturability. If the buyer revises the drawing, the original quote still refers to the earlier revision.
4. The buyer chooses a shop and places the order directly against the agreed quote and drawing revision. The shop can acknowledge receipt, accept the order, and authorize production as separate steps.

## Project status

**Draft 0.1 is in development.** The working specification describes how a buyer and a manufacturer can move from discovery to a quote, an order, production release, and transfer of the finished parts. It distinguishes acknowledging an order from accepting it and authorizing production.

Local simulations have exercised parts of that workflow using synthetic orders. Python and Node.js test programs have exchanged signed records and encrypted files. Other tests have checked what happens when a discovery service goes offline, an order response is lost, or a checkpoint update is interrupted.

Work remains on manufacturing requirements, scheduling, subcontracting, and recovery when too few checkpoint witnesses are available. The specification and conformance materials have not been released. Independent security review and interoperability testing with external implementations are still pending.

## Get involved

RDF Industries, Inc. is developing Karvellan with independent implementations in mind. Feedback from manufacturers, buyers, and developers of CAD, procurement, or agent tools is welcome. If you have a workflow the protocol should account for, [open an issue](https://github.com/rdfindustries/karvellan/issues) and describe what each party needs to know or do.
