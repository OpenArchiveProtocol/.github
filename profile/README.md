<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenArchiveProtocol/.github/main/profile/folio-dark.png">
  <img alt="Open Archive Protocol — A shared standard for signed digital catalogs." src="https://raw.githubusercontent.com/OpenArchiveProtocol/.github/main/profile/folio-light.png" width="100%">
</picture>

[Read the draft](https://github.com/OpenArchiveProtocol/spec/blob/main/drafts/v0.6/core.md) · [Try the Go CLI](https://github.com/OpenArchiveProtocol/oap-go#quick-start) · [Explore the documentation](https://github.com/OpenArchiveProtocol/website) · [Review open issues](https://github.com/OpenArchiveProtocol/spec/blob/main/drafts/v0.6/core.md#8-open-issues)

> Applications may disappear. Packers and relays may evolve. Classical cryptography may fall. **The protocol and its verifiable records are built to outlive them all.**

Imagine a research group publishes a model, a library mirrors it, and the original site disappears. With OAP, a reader can still check the publisher’s signature and verify the files from the library against the original record.

### What travels with a catalog?

- **Content identity** lets readers recognize the same release across independent mirrors.
- **Signed records** connect a release to a publisher and preserve its history.
- **Checkpoints** let a new indexer verify a snapshot and resume syncing.

Files can travel over HTTPS, BitTorrent, IPFS or Blossom. An archive can use HTTP alone. Nostr discovery and Bitcoin anchors are optional.

### Where the work stands

[**v0.6-draft.2**](https://github.com/OpenArchiveProtocol/spec/tree/v0.6-draft.2) is a working draft. The Go reference implementation reads v0.5 records and exercises catalog recovery against a local test ledger. [NostrFace](https://github.com/OpenArchiveProtocol/spec/blob/main/drafts/v0.6/nostrface.md) is the first planned migration. Independent anchor discovery through opreturn.xyz is planned.

The first interoperability question is simple. Can two independent implementations read the same signed record, fetch copies from different mirrors and compute exactly the same content ID?
