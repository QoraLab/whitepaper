# Qora Whitepaper

**Self-custody BEP-20 vaults with two independent keys on BNB Smart Chain**

Version 1.0 · December 2026

---

## Abstract

Qora is a self-custody vault for BEP-20 tokens on BNB Smart Chain. A vault moves tokens out only when two independent keys agree: the owner wallet (ECDSA) and a one-time **WOTS+** signature verified on chain with keccak256 against a Merkle root. The second key is derived on the user's device from a separate 24-word mnemonic and never leaves the client. A stolen wallet key, a leaked wallet seed, or a future quantum attack on ECDSA is not enough to drain a vault.

The protocol is deployed on BNB Smart Chain mainnet. The factory, vault implementation, web app and Windows desktop app are publicly available. The contracts are not audited.

---

## 1. Motivation

A BEP-20 balance is controlled by one ECDSA private key. Whoever holds that key can move the tokens. Two developments make that model fragile:

1. **Key theft.** Phishing, malware, clipboard hijacks, malicious browser extensions and compromised devices all end with the same result: one signature and the balance is gone.
2. **Quantum risk.** A sufficiently large quantum computer running Shor's algorithm can recover an ECDSA private key from a public key. Funds in EOAs and in contracts that authorize transfers with ECDSA alone inherit that risk.

Hardware wallets reduce exposure but do not change the trust model: one key still moves everything. Multisig improves custody but every signer is still an ECDSA key, and the contracts that enforce the threshold are usually upgradeable or admin-controlled.

Qora asks a narrower question: can a token vault remain safe for its owner even if the owner's ECDSA key is stolen or broken? The answer is a second, independent authorization path built only from hash functions, bound to the exact action, and enforced by a contract with no admin over user funds.

---

## 2. Design goals and non-goals

### Goals

- **Two independent keys.** Moving tokens out requires the owner wallet and a one-time vault key. The vault key is never derived from the wallet, a wallet signature, or the sign-in provider.
- **Hash-only second factor.** The vault key scheme uses keccak256 only. No elliptic curves, no pairings, no trusted setup.
- **One signature, one action.** A signature names the chain, vault, key generation, leaf, action, token, recipient, amount and extra data. It cannot be replayed on another vault, chain, token or amount.
- **One-time leaves.** A leaf can sign once. The contract enforces the next leaf and the client never reuses one.
- **No admin over funds.** The factory deploys one clone per owner. It has no power over an existing vault, and no upgrade proxy sits over user funds.
- **Recovery without the vault key.** If the vault key is lost, the owner can still recover through an address fixed at creation, after a long inactivity period.
- **Client-side secrets.** Mnemonics and WOTS secrets never reach a server.
- **Offline payments.** A ColdNote can be signed without a network connection and claimed later by anyone, with the tokens going only to the named recipient.

### Non-goals

- Protecting tokens outside a vault, or the BNB used for gas. Those remain ECDSA.
- Making the BEP-20 token contracts quantum-safe.
- Hiding balances or transfers. Qora is not a privacy mixer; the chain remains public.
- An upgradeable vault with an admin key. Changes require a new deployment and a migration.
- Yield, price stability or any financial promise.

---

## 3. Threat model

| Adversary | Capability | Qora's answer |
| --- | --- | --- |
| Quantum attacker | Recovers the owner ECDSA key from a public key | Cannot forge a WOTS+ signature for the next leaf without the vault mnemonic |
| Key thief | Has the owner private key or a signing device | Can deposit, cannot withdraw or send without the vault key |
| Malicious relayer | Submits someone else's signed action | The digest binds the vault, chain, action, token, recipient and amount |
| Front-runner | Copies a pending signature | The signature is already bound to one action and one leaf; replay reverts |
| Vault-key thief | Has the 24 words | Still cannot move tokens without the owner wallet |
| Compromised server | Reads all traffic | Never sees the mnemonic or WOTS secrets |
| Malicious factory operator | Controls the factory | No function lets the factory move tokens out of an existing vault |
| Recovery abuser | Waits for inactivity | Can only send tokens to the recovery address fixed at creation |

Out of scope: a compromised device that captures the decrypted mnemonic in memory, a compromised BEP-20 token contract, and coercion of the owner.

---

## 4. System overview

```mermaid
flowchart TB
  subgraph User
    W["Owner wallet<br/>ECDSA"]
    K["Vault key<br/>24 words, WOTS+"]
    D["Qora app or Desktop"]
  end
  subgraph Chain
    F["QoraFactory"]
    V["QoraVault clone"]
    R["QoraReceipt"]
    X["WotsVerifier"]
    T["BEP-20 token"]
  end
  W -->|"deposit, createVault"| V
  K -->|"one-time signature"| D
  D -->|"withdraw, send, fund, rekey"| V
  F -->|"EIP-1167 clone"| V
  V -->|"root check"| X
  V -->|"transfer"| T
  V -->|"mint / burn"| R
```

The protocol has four kinds of contract:

- **QoraFactory** deploys one vault per owner with CREATE2, using the owner address as salt. The vault implementation is deployed once in the factory constructor.
- **QoraVault** holds tokens, mints receipts per token, verifies one-time signatures, handles ColdNote budgets and claims, and exposes recovery and re-key.
- **QoraReceipt** is a non-transferable receipt per token. It is minted on deposit and burned on withdraw, send or ColdNote funding.
- **WotsVerifier** recomputes a WOTS+ public key from a signature, folds it through the Merkle authentication path, and compares the root.

---

## 5. Cryptographic design

### 5.1 Keys and generations

The vault key is a 24-word BIP-39 mnemonic generated on the device. A master secret is derived from it:

```text
master = keccak256("QORA/MASTER" || BIP39-seed(mnemonic))
```

A generation number separates independent trees derived from the same mnemonic:

```text
publicSeed(generation) = keccak256("QORA/PUBSEED" || master || uint32(generation))
```

Generation 0 is created with the vault. A re-key installs generation 1, then 2, and so on. The voucher tree uses a separate generation flag so voucher leaves never collide with action leaves.

### 5.2 WOTS+

Qora uses WOTS+ with the following parameters:

| Parameter | Value |
| --- | --- |
| Winternitz parameter `w` | 16 |
| Hash output `n` | 32 bytes |
| Chains for the message | 64 |
| Chains for the checksum | 3 |
| Total chains `len` | 67 |
| Hash function | keccak256 |

Each chain starts from a secret element:

```text
secret(master, generation, leaf, i) =
  keccak256("QORA/WOTS-SK" || master || uint32(generation) || uint32(leaf) || uint16(i))
```

The chain hashes forward up to 15 times. The digest is split into 64 base-16 digits; three checksum digits are appended. A signature reveals one chain value per digit. Verification hashes each revealed value forward `15 - digit` times and reconstructs the public key.

A signature is 67 × 32 bytes of chain values plus a 10 × 32 byte authentication path: **2,464 bytes**.

### 5.3 Merkle tree

Each generation is a binary Merkle tree of height 10 with 1,024 leaves. A leaf is the hash of the 67-chain public key:

```text
leaf = keccak256("QORA/LEAF" || publicKey)
node = keccak256("QORA/NODE" || left || right)
```

The vault stores only the root. A signature carries the 10 sibling hashes needed to recompute it. The verifier checks the recomputed root against the stored one, and the vault checks the leaf index against `nextLeaf`.

### 5.4 Action digest

Every outbound action signs the same 10-field digest:

```text
digest = keccak256(abi.encode(
  ACTION_TAG,
  chainId,
  vault,
  generation,
  leaf,
  action,
  token,
  to,
  amount,
  extra
))
```

`ACTION_TAG = keccak256("QORA/ACTION/V1")`. Action codes:

| Code | Action | `token` | `to` | `amount` | `extra` |
| --- | --- | --- | --- | --- | --- |
| 1 | Withdraw | token | zero | amount | zero |
| 2 | Send | token | recipient | amount | zero |
| 3 | Fund ColdNotes | token | zero | amount | expiry |
| 4 | Re-key | zero | zero | zero | hash of the four new roots/seeds |
| 5 | Set recovery | zero | new recovery | zero | zero |

A withdraw always pays the owner; `to` is zero in the digest. A send pays the named recipient. A re-key binds the digest to every new tree value through `extra`.

### 5.5 ColdNote digest

A ColdNote is a voucher signed by a separate tree:

```text
digest = keccak256(abi.encode(
  VOUCHER_TAG,
  chainId,
  vault,
  voucherGeneration,
  leaf,
  token,
  recipient,
  amount,
  expiry
))
```

`VOUCHER_TAG = keccak256("QORA/VOUCHER/V1")`. Voucher leaves are one-time, but they can be claimed in any order; the contract keeps a bitmap of claimed leaves. Anyone may submit a valid voucher, and the tokens always go to the named recipient.

### 5.6 Why this is hard to forge

To move tokens, an attacker needs a signature that recomputes to the stored Merkle root for a usable leaf. That requires the secret elements for that leaf. Recovering them from a signature is a preimage problem for keccak256. Reusing a leaf is rejected by `nextLeaf`; reusing a voucher is rejected by the claimed bitmap; moving a signature to another action fails the digest; moving it to another vault or chain fails the digest.

---

## 6. Contracts

### 6.1 QoraFactory

```solidity
constructor(uint64 inactivityPeriod)
function createVault(bytes32 opsRoot, bytes32 voucherRoot, bytes32 pubSeed, bytes32 voucherPubSeed, address recovery)
function vaultOf(address owner) view returns (address)
function isVault(address vault) view returns (bool)
```

- The implementation is deployed in the constructor.
- `createVault` clones it with EIP-1167 and CREATE2, using `bytes32(uint256(uint160(owner)))` as salt.
- One vault per owner. A second call reverts with `VaultExists`.
- The factory has no function to move tokens out of a vault and no upgrade path.

### 6.2 QoraVault

| Function | Who | What it does |
| --- | --- | --- |
| `initialize` | factory | Sets owner, roots, seeds and recovery once |
| `deposit(token, amount)` | owner | Pulls tokens, mints a receipt to the owner |
| `withdraw(token, amount, sig)` | owner | Burns the receipt, pays the owner, burns one leaf |
| `send(token, to, amount, sig)` | owner | Burns the receipt, pays `to`, burns one leaf |
| `fundVouchers(token, amount, expiry, sig)` | owner | Burns the receipt, adds to the voucher budget |
| `claimVoucher(voucher, sig)` | anyone | Pays the named recipient from the budget |
| `setRecovery(address, sig)` | owner | Changes the recovery address, burns one leaf |
| `rekey(roots, seeds, sig)` | owner | Installs a new generation, resets `nextLeaf` |
| `recover(tokens)` | anyone after inactivity | Sends the listed tokens to the recovery address |

Each signature action checks `leaf == nextLeaf`, verifies the digest and the Merkle root, then increments `nextLeaf`. A leaf that has signed is unusable forever. `NoKeysLeft` when the cursor reaches 1,024.

The vault uses `SafeERC20`, `ReentrancyGuard`, checks-effects-interactions and balance-delta accounting. A fee-on-transfer token is handled by crediting the amount actually received.

### 6.3 QoraReceipt

One receipt token per vault and token, deployed lazily. Mint and burn are restricted to the vault. Transfers, approvals and transferFrom revert with `NonTransferable`, so a receipt cannot be sold, used as collateral or moved to another wallet. It exists to make the accounting auditable and to block double spending of a deposit.

### 6.4 WotsVerifier

A library that recomputes a WOTS+ public key from a signature and digest, folds it through the authentication path, and returns the root. The vault compares that root with its stored `opsRoot` or `voucherRoot`.

### 6.5 Invariants

- For every token, `balanceOf(token) >= sum(voucherBudget[token]) + totalReceiptSupply(token)` at rest.
- `nextLeaf` never decreases inside a generation.
- A claimed voucher leaf is never claimable again.
- `generation` increases by exactly one on a successful re-key.
- The factory cannot change the owner of an existing vault.

---

## 7. ColdNotes

ColdNotes are bearer payment instructions that can be signed offline and delivered as a QR code.

1. The owner funds a budget per token with a WOTS+ signature. Funding burns the corresponding receipt and increases `voucherBudget[token]`.
2. The owner signs a voucher from the separate voucher tree: token, recipient, amount and expiry.
3. Anyone can submit the voucher. The contract checks the expiry, the claimed bitmap, the Merkle root and the budget, then pays the recipient.

Because the voucher names the recipient, a stolen QR code can only be claimed by that recipient. Because each voucher leaf is one-time, a claimed note cannot be claimed again. Vouchers can be claimed in any order.

A budget is not refundable through the vault; the owner should fund what they intend to spend. Claims reduce the budget.

---

## 8. Recovery and re-key

### Recovery

At creation the owner fixes a recovery address and the factory fixes the inactivity period (180 days in the mainnet deployment). Any action updates `lastActivity`. After the period with no activity, anyone may call `recover(tokens)` and every listed token goes to the recovery address. The caller cannot redirect the funds.

The recovery address is ECDSA. Qora does not claim otherwise. Recovery is a liveness mechanism for a lost vault key, not a second hash-based key.

### Re-key

A re-key installs a new generation from the same 24 words:

- new operations root, voucher root and public seeds;
- the signature binds all four values through `extra`;
- `generation` increments and `nextLeaf` resets to 0;
- the previous generation can never sign again.

The client warns when the reserve is low and prompts the owner to re-key. Each re-key costs one leaf of the current generation.

---

## 9. Clients

### 9.1 SDK

`@qora/sdk` is the reference implementation of the hashing, WOTS+, Merkle tree, digests, voucher digests and the encrypted keystore. The contracts are tested against vectors generated by the SDK.

The SDK exposes pure functions and no network calls. A client supplies a viem public client and wallet client.

### 9.2 Web app

The web app is a Next.js application:

- **Sign-in.** Privy handles email, Google, passkey and external wallets for the owner wallet. Privy never sees the vault key.
- **Vault key.** Generated on the device, sealed with a passkey (WebAuthn PRF) or a passphrase, stored locally.
- **Tree building.** A web worker builds 1,024 leaves off the main thread.
- **Signing.** The action digest is built and signed locally, then verified before broadcast.
- **Wallet stack.** The auth and wallet SDK is loaded on first connect, not on the landing page.

### 9.3 Desktop app

The Windows desktop app is Tauri 2. It creates a local owner wallet and a vault mnemonic, seals both with PBKDF2-SHA256 (600,000 rounds) and AES-256-GCM, and stores the sealed keystore in the Windows Credential Manager through Rust commands. The app can reveal the 24 words for backup, remove the keystore, deposit from its own owner wallet, withdraw and send with one-time signatures, and re-key. ColdNote signing is not enabled in the desktop build yet.

### 9.4 Key sealing

| Mode | KDF | Cipher | Where the key lives |
| --- | --- | --- | --- |
| Passphrase | PBKDF2-SHA256, 600,000 rounds | AES-256-GCM | Derived from the passphrase |
| Passkey (web) | WebAuthn PRF + HKDF-SHA256 | AES-256-GCM | Passkey-bound secret |
| Desktop | PBKDF2-SHA256, 600,000 rounds | AES-256-GCM | Windows Credential Manager |

The plaintext mnemonic exists only in memory while the vault is unlocked.

---

## 10. User flows

### 10.1 First vault in the web app

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant A as Web app
  participant P as Privy
  participant V as QoraVault

  U->>A: Open app.qora.sh
  A->>P: Sign in (email, Google, passkey or wallet)
  P-->>A: Owner address
  U->>A: Choose passphrase or passkey
  A->>A: Generate 24 words, seal, build 1,024 keys
  U->>A: Set recovery address
  A->>V: createVault through QoraFactory
  A->>A: Store profile and tree locally
```

### 10.2 Deposit, withdraw, send

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant A as App
  participant W as Owner wallet
  participant V as QoraVault
  participant T as BEP-20

  U->>A: Deposit amount
  A->>W: approve(vault, amount)
  A->>V: deposit(token, amount)
  V->>T: transferFrom(user, vault, amount)
  V->>V: mint receipt

  U->>A: Withdraw or send
  A->>V: read nextLeaf and generation
  A->>A: build digest, sign with WOTS+, verify locally
  A->>W: send transaction
  V->>V: check leaf, root and digest
  V->>T: transfer
  V->>V: burn receipt, increment nextLeaf
```

### 10.3 ColdNote

```mermaid
sequenceDiagram
  autonumber
  actor O as Owner
  actor R as Recipient
  actor X as Relayer
  participant V as QoraVault

  O->>V: fundVouchers(token, amount, expiry, sig)
  O->>O: sign voucher offline (QR)
  O-->>R: hand over the QR
  X->>V: claimVoucher(voucher, sig)
  V->>V: check expiry, leaf, root, budget
  V->>R: transfer tokens
```

### 10.4 Desktop

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant D as Desktop
  participant K as OS keychain
  participant V as QoraVault

  U->>D: Create passphrase
  D->>D: owner key + 24 words
  D->>K: store sealed keystore
  U->>D: Fund the owner address with BNB
  D->>V: deploy vault
  U->>D: Deposit from the owner wallet
  U->>D: Withdraw or send
  D->>V: broadcast signed action
```

---

## 11. Deployment and verification

### BNB Smart Chain mainnet (chain 56)

| Contract | Address |
| --- | --- |
| `QoraFactory` | `0x7095cd9a5472596399194EE01e9F46c99E4C9e21` |
| `QoraVault` implementation | `0x7169D0E1a98b5406755ac409e45d6460E14eddA9` |

Deployment transaction: `0xeebffcb28f02540682d295b7d546deb8e878a3b989b0d4c80fb1b3e354c0a700`. Gas used: 4,031,485 at 0.05 gwei (0.0002016 BNB).

Source is verified on Sourcify for both contracts. BscScan source verification is pending.

### BNB Smart Chain testnet (chain 97)

| Contract | Address |
| --- | --- |
| `QoraFactory` | `0x31bB445e596605f2D65c4F7B4395967a2f1C9579` |
| `QoraVault` implementation | `0x2B6afef5ee9B71C9571E0aB6FAB622144022151D` |
| `tUSDT` | `0x294d9E2046cDFa033DB81EDf81DbF007d46Ffe99` |
| `tUSDC` | `0xEF475adff8B61c3E367172779717F1b1c4518AE1` |
| Fee-on-transfer token | `0xfde1caF84886E070BDdf7239e2AEB6221280e0fc` |

The test tokens have no value.

---

## 12. Test evidence

### Contract tests

- 25 Foundry tests, including verifier fuzz tests and a vault invariant that balance covers receipts.
- Coverage: vault 99.31%, verifier 100%, factory and receipt 100%.
- Slither: no high or medium findings.

### Cross-language vectors

The SDK generates JSON vectors for hashing, WOTS+ signatures, Merkle roots and digests. The Foundry tests read the same files, so a change on either side fails both suites.

### Mainnet smoke test

A disposable vault (`0x3f8de4c904d02EEEea5e3a4240039757FF445263`) was exercised with real USDT: create, approve, deposit 1, withdraw 0.2, send 0.15, fund 0.3 of ColdNotes, three claims of 0.1, set recovery, re-key to generation 1, withdraw the remainder, sweep. 16 transactions, 23 checks, no contract failures.

Failure cases were simulated and reverted as expected:

- second `createVault` for the same owner;
- `withdraw` signed with a used leaf;
- claim with an expired voucher;
- claim with a voucher signed for another recipient.

### UI end-to-end

- Web app: wallet-only build with an injected signer, create, deposit, withdraw, send, fund, sign, copy and claim a ColdNote, then clean up.
- Desktop: installed Windows build, onboarding, keychain, deploy, deposit, withdraw, send, re-key.

The full record and transaction links are in the repository's `docs/qa` notes and in the profile README.

---

## 13. Security analysis

### Properties

- **Two-key authorization.** Without both the owner wallet and a valid one-time signature, no outbound transfer succeeds.
- **Action binding.** A signature cannot be replayed across vaults, chains, actions, tokens, recipients or amounts.
- **One-time leaves.** Reuse is rejected on chain.
- **Bounded call surface.** The vault has no arbitrary call primitive.
- **No admin over funds.** The factory cannot move tokens out of a vault.
- **Client-side secrets.** The server never sees the mnemonic.

### Limitations

- The owner wallet and the recovery address remain ECDSA. A quantum attacker who can sign as the owner still needs a vault signature to move tokens, but can deposit and can race a recovery.
- Tokens outside the vault and native BNB are not protected.
- BEP-20 contracts themselves are not quantum-safe.
- The contracts are not audited. Bugs in the verifier, the vault or the client could break the model.
- ColdNote budgets are not refundable through the vault; the owner must fund what they intend to spend.
- A compromised device can capture the decrypted mnemonic from memory.
- The desktop build does not yet sign ColdNotes, and it cannot send native BNB.

---

## 14. Operations

- **No backend.** The web app and desktop read the chain directly. There is no database and no server that holds user secrets.
- **RPC.** Reads and writes use BNB Chain RPC endpoints with a fallback list.
- **Hosting.** The website and web app are static exports on Cloudflare Pages. The desktop installer is distributed through GitHub Releases.
- **No upgrade proxy.** A new version is a new deployment; users migrate by moving funds.
- **No admin keys over user funds.** The factory is immutable and has no owner functions that touch vault balances.

---

## 15. Roadmap

1. **Audit.** Independent review of the verifier, vault, factory and receipt, plus the client signing path.
2. **Deposit caps.** A per-vault cap to limit exposure during the first public period.
3. **ColdNotes on desktop.** Sign and export vouchers offline from the desktop app.
4. **Native BNB handling.** A safe path for gas funding and dust recovery.
5. **More networks.** Only after the BNB deployment is audited and stable.

---

## 16. References

- BIP-39: Mnemonic code for generating deterministic keys.
- WOTS+: Winternitz one-time signatures with pseudorandom key generation.
- Merkle trees and authentication paths.
- EIP-1167: Minimal proxy contract.
- OpenZeppelin Contracts v5: `SafeERC20`, `ReentrancyGuard`, `Clones`.
- BNB Smart Chain documentation.
- Solidity 0.8.28 documentation.
- viem and wagmi documentation.

---

## Appendix A: Digest layout

```text
Action:
  bytes32 ACTION_TAG
  uint256 chainId
  address vault
  uint32  generation
  uint32  leaf
  uint8   action
  address token
  address to
  uint256 amount
  bytes32 extra

Voucher:
  bytes32 VOUCHER_TAG
  uint256 chainId
  address vault
  uint32  generation
  uint32  leaf
  address token
  address recipient
  uint256 amount
  uint64  expiry
```

## Appendix B: Constants

```text
W = 16
LEN1 = 64
LEN2 = 3
LEN = 67
TREE_HEIGHT = 10
TREE_SIZE = 1024
SIGNATURE_BYTES = 67 * 32 + 10 * 32 = 2464
INACTIVITY = 180 days = 15,552,000 seconds
```

## Appendix C: Mainnet addresses

```text
QoraFactory            0x7095cd9a5472596399194EE01e9F46c99E4C9e21
QoraVault implementation 0x7169D0E1a98b5406755ac409e45d6460E14eddA9
USDT                   0x55d398326f99059fF775485246999027B3197955
USDC                   0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d
FDUSD                  0xc5f0f7b66764F6ec8C8Dff7BA683102295E16409
WBNB                   0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c
BTCB                   0x7130d2A12B9BCbFAe4f2634d864A1Ee1Ce3Ead9c
ETH                    0x2170Ed0880ac9A755fd29B2688956BD959F933F8
```

---

*Qora is draft software. The contracts are not audited. Use only what you can afford to lose. MIT licensed.*
