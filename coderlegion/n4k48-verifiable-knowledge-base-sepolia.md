# We Turned a Real Knowledge Transfer Into Verifiable Evidence on Base Sepolia

![H4X0R × N4K48 in Neon Plaza](https://raw.githubusercontent.com/MyZubster-Ecosystem/MyZubster-Visual/main/visuals/knowledge-pilots/MyZubster-H4X0R-N4K48-Neon-Plaza-Cyberpunk.png)

A lot of blockchain experiments begin with the question: **what can we put on-chain?**

For the MyZubster N4K48 pilot, we started from a different engineering question:

> What evidence should remain off-chain, and what minimal commitment should be anchored on-chain so that the result can still be independently verified?

The experiment used a real technical collaboration between Daniel / H4X0R and Nicola / N4K48, a real GitHub repository, a deterministic manifest, SHA-256 and Base Sepolia.

The final anchor is confirmed and our independent verifier returns `MATCH`.

## 1. Treat Git as the evidence history

The public repository is:

https://github.com/nicolaususnicola-lgtm/myzubster-mvp

The collaboration snapshot is bounded by:

```text
base:
8da7435ddc1b9ae8b2f5c2eea5debd2df4bc5f47

head:
b9ac4e8801d65b84ef882baf78fa09ce5b6b5059
```

The interval contains 30 commits covering economic provenance, persistent ledger storage, revenue and asset APIs, derived balances, source-specific revenue breakdown, UTC audit timestamps, UI and public documentation.

The important part is that the human claim is connected to something another developer can inspect.

## 2. Freeze the scope into a deterministic manifest

We introduced:

```text
schema: myzubster.knowledge-transfer.v1
transfer_id: KNOWLEDGE-N4K48-2026-09-18-001
```

The manifest references the repository snapshot and describes the knowledge scope and evidence boundaries.

The source assertion and recipient acknowledgement are distinct fields. Nicola's recipient attestation remains a separate step until he explicitly confirms it from his own account.

That avoids a common evidence-design mistake: confusing one party's statement with bilateral agreement.

## 3. Canonicalize before hashing

A hash is useful only when different implementations can reproduce the same bytes.

Our v1 canonicalization rules are deliberately simple:

```text
recursive object-key sort
preserve array order
compact JSON
UTF-8
SHA-256
```

The resulting commitment is:

```text
39ab3a177734b5e3e254657cfe6015100644bcda2fb008cf2561d000669b9e14
```

and the protocol payload is:

```text
MZ-KNOWLEDGE-V1:39ab3a177734b5e3e254657cfe6015100644bcda2fb008cf2561d000669b9e14
```

Architecture:

```text
GitHub evidence
      ↓
canonical manifest
      ↓
SHA-256
      ↓
small on-chain commitment
```

The knowledge itself does not need to be stored on-chain.

## 4. Use blockchain as a timestamp/integrity layer

The pilot used Base Sepolia:

```text
chainId = 84532
value   = 0 ETH
```

Confirmed transaction:

```text
0xff3c108275625673ad22a886da2df7120ae81b8f0106ec833613513b03c7bc31
```

Block:

```text
47000958
```

Confirmed:

```text
2026-09-18T22:23:24.000Z
```

Explorer:

https://sepolia.basescan.org/tx/0xff3c108275625673ad22a886da2df7120ae81b8f0106ec833613513b03c7bc31

## 5. Expect wallet abstraction to break naive verifiers

The first transaction design sent zero ETH to the originating account with calldata. MetaMask rejected it:

```text
External transactions to internal accounts cannot include data
```

We changed the execution target to a fixed evidence sink:

```text
0x000000000000000000000000000000000000dEaD
```

with zero value.

Then a second issue appeared.

Our original verifier assumed:

```js
tx.to === evidenceSink
tx.data === expectedPayload
```

That model is fine for a simple EOA transaction, but MetaMask submitted the anchor through a delegated smart-account transaction.

The top-level transaction was type 4. The actual intended execution was wrapped inside:

```text
redeemDelegations(...)
```

A naive verifier therefore returned `MISMATCH` even though the requested anchor had executed successfully.

We fixed the verifier by decoding the nested operation instead of trusting the top-level shape.

## 6. Verify the execution semantics, not just the outer transaction

Inside the delegated execution, the verifier now checks:

```text
target      = 0x000000000000000000000000000000000000dEaD
value       = 0
calldata    = exact MZ-KNOWLEDGE-V1 payload
mode        = expected simple/default execution mode
receipt     = success
chainId     = 84532
```

The public verifier currently returns:

```json
{
  "success": true,
  "status": "MATCH"
}
```

Verifier:

https://www.myzubster.com/api/knowledge-anchor/n4k48/0xff3c108275625673ad22a886da2df7120ae81b8f0106ec833613513b03c7bc31

Human-readable result:

https://www.myzubster.com/knowledge-anchor-n4k48

This was the main engineering lesson of the pilot: **with smart accounts, verification has to follow execution semantics rather than assume the user's requested call will appear as the top-level transaction.**

## 7. Keep evidence domains separate

The anchor can support claims about:

```text
integrity
existence
timestamp
```

It does not independently establish:

```text
authorship of every idea
learning or mastery
scientific validity
legal ownership
commercial value
truth of every human claim
```

This separation matters because different systems answer different questions.

For MyZubster the layers look like:

```text
GitHub            → development evidence
canonical JSON    → deterministic representation
SHA-256           → integrity commitment
Base Sepolia      → public timestamp anchor
verifier          → reproducible technical check
human attestation → acknowledgement / consent
research review   → scientific validation
MYZ ledger        → internal accounting
```

No single layer should pretend to replace the others.

## 8. Do not confuse MYZ with the blockchain anchor

Another explicit boundary in MyZubster is:

```text
MYZ ≠ cryptocurrency
```

MYZ is designed as an internal accounting/reward unit.

The knowledge anchor is a separate evidence mechanism.

Even if both appear in the same ecosystem, a blockchain commitment does not turn MYZ into a token and an MYZ balance does not prove an on-chain asset.

That separation makes both systems easier to reason about.

## 9. The final human step

The original manifest records the source assertion and is already anchored.

We will not mutate it after the fact because that would change its hash.

The recipient can instead add a separate GitHub attestation acknowledging:

```text
KNOWLEDGE-N4K48-2026-09-18-001
```

and the anchored commitment.

The target evidence chain becomes:

```text
source assertion
      ↓
public Git history
      ↓
canonical manifest
      ↓
SHA-256
      ↓
Base Sepolia
      ↓
independent MATCH
      ↓
recipient acknowledgement
```

The last step remains pending until Nicola explicitly confirms it.

## Engineering takeaway

The interesting part of this experiment was not “blockchain for knowledge”.

It was building a system where every layer has a narrow responsibility and can be inspected independently.

The real lesson is:

> Anchor the commitment, not the entire world.

Keep source evidence in the systems that are good at preserving it. Use deterministic hashing for integrity. Use a blockchain when a public timestamp is useful. Decode smart-account execution correctly. Keep human consent separate. Keep scientific validation separate.

That architecture is much harder to misinterpret.

## Public references

- N4K48 repository: https://github.com/nicolaususnicola-lgtm/myzubster-mvp
- Live pilot: https://myzubster-mvp.onrender.com/
- BaseScan: https://sepolia.basescan.org/tx/0xff3c108275625673ad22a886da2df7120ae81b8f0106ec833613513b03c7bc31
- Verifier: https://www.myzubster.com/api/knowledge-anchor/n4k48/0xff3c108275625673ad22a886da2df7120ae81b8f0106ec833613513b03c7bc31
- MyZubster Core: https://github.com/MyZubster-Ecosystem/myzubster
- Visual source: https://github.com/MyZubster-Ecosystem/MyZubster-Visual/blob/main/visuals/knowledge-pilots/MyZubster-H4X0R-N4K48-Neon-Plaza-Cyberpunk.png
