# Daniel Ioni x MyZubster NFT — Pre-Mint Checklist

## Current state
The repository contains a candidate manifest and collection metadata. Nothing in this directory proves an NFT has been minted or sold on-chain.

## Required before mint

- [ ] Complete image census across MyZubster-Ecosystem and relevant Daniel Ioni repositories.
- [ ] Deduplicate identical files by GitHub blob SHA.
- [ ] Confirm creator/copyright/licensing rights for every candidate.
- [ ] Mark selected works `approved` in `NFT-MANIFEST.json`.
- [ ] Define title, description, edition/supply and attributes for each approved work.
- [ ] Choose blockchain/network and NFT token standard.
- [ ] Choose wallet that will control collection/contract.
- [ ] Choose permanent/decentralized media + metadata storage and pinning policy.
- [ ] Replace temporary GitHub image references with permanent content URIs where appropriate.
- [ ] Review smart-contract permissions, royalties, transfer behavior and upgrade/admin controls.
- [ ] Test on a test network or controlled low-value pilot where supported.
- [ ] Mint one pilot NFT and record network, contract address, token ID, transaction hash and content URI.
- [ ] Verify the token independently on a block explorer before marking it `minted`.

## Provenance record
For each work retain:

- source repository;
- source path;
- GitHub blob SHA;
- creator/rights approval;
- permanent content URI;
- metadata URI;
- network;
- contract address;
- token ID;
- mint transaction hash;
- mint timestamp.

## Safety rule
Never label an item `minted` solely because an image or metadata file exists on GitHub. `minted` requires a verifiable on-chain transaction and token identifier.
